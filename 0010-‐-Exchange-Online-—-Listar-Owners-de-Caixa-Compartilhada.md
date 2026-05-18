# Exchange Online — Listar Owners de Caixa Compartilhada

> **Objetivo:** Identificar todos os usuários com permissão (donos/owners) em caixas de correio compartilhadas no Exchange Online via PowerShell.

---

## Pré-requisitos

- Permissão de **Administrador do Exchange** ou **Administrador Global** no Microsoft 365
- Módulo **ExchangeOnlineManagement** instalado

### Instalar e conectar o módulo

```powershell
# Instalar o módulo (apenas na primeira vez)
Install-Module ExchangeOnlineManagement -Force

# Conectar ao Exchange Online
Connect-ExchangeOnline -UserPrincipalName admin@dominio.com
```

---

## Método 1 — Permissões de uma caixa específica

Lista todos os usuários com acesso a uma única caixa compartilhada.

```powershell
Get-MailboxPermission -Identity "caixa@dominio.com" |
  Where-Object { $_.User -like '*@*' } |
  Select-Object Identity, User, AccessRights
```

> **Nota:** O filtro `$_.User -like '*@*'` remove entradas de sistema como `NT AUTHORITY\SELF`.

---

## Método 2 — Permissão "Enviar Como" (Send As)

```powershell
Get-RecipientPermission -Identity "caixa@dominio.com" |
  Where-Object { $_.Trustee -like '*@*' } |
  Select-Object Identity, Trustee, AccessRights
```

---

## Método 3 — Todas as caixas compartilhadas do tenant

Lista as permissões de **todas** as caixas compartilhadas e exporta para CSV.

```powershell
Get-Mailbox -RecipientTypeDetails SharedMailbox -ResultSize Unlimited |
  Get-MailboxPermission |
  Select-Object Identity, User, AccessRights |
  Where-Object { $_.User -like '*@*' } |
  Export-Csv -Path C:\Temp\shared_mailboxes_owners.csv -NoTypeInformation
```

---

## Método 4 — Relatório completo (FullAccess + SendAs + SendOnBehalf)

Script consolidado que cobre os três tipos de permissão para todas as caixas compartilhadas.

```powershell
$caixas = Get-Mailbox -RecipientTypeDetails SharedMailbox -ResultSize Unlimited
$resultado = @()

foreach ($caixa in $caixas) {

    # Full Access
    $fullAccess = Get-MailboxPermission -Identity $caixa.Identity |
        Where-Object { $_.User -like '*@*' } |
        ForEach-Object {
            [PSCustomObject]@{
                Caixa       = $caixa.DisplayName
                Email       = $caixa.PrimarySmtpAddress
                Usuario     = $_.User
                Permissao   = 'FullAccess'
            }
        }

    # Send As
    $sendAs = Get-RecipientPermission -Identity $caixa.Identity |
        Where-Object { $_.Trustee -like '*@*' } |
        ForEach-Object {
            [PSCustomObject]@{
                Caixa       = $caixa.DisplayName
                Email       = $caixa.PrimarySmtpAddress
                Usuario     = $_.Trustee
                Permissao   = 'SendAs'
            }
        }

    # Send on Behalf
    $sendOnBehalf = (Get-Mailbox -Identity $caixa.Identity).GrantSendOnBehalfTo |
        ForEach-Object {
            [PSCustomObject]@{
                Caixa       = $caixa.DisplayName
                Email       = $caixa.PrimarySmtpAddress
                Usuario     = $_
                Permissao   = 'SendOnBehalf'
            }
        }

    $resultado += $fullAccess
    $resultado += $sendAs
    $resultado += $sendOnBehalf
}

# Exibir no console
$resultado | Format-Table -AutoSize

# Exportar para CSV
$resultado | Export-Csv -Path C:\Temp\relatorio_completo_caixas.csv -NoTypeInformation -Encoding UTF8

Write-Host "Relatório exportado para C:\Temp\relatorio_completo_caixas.csv" -ForegroundColor Green
```

---

## Tipos de permissão — Referência rápida

| Permissão | Cmdlet utilizado | O que permite |
|---|---|---|
| **FullAccess** | `Get-MailboxPermission` | Abrir, ler e gerenciar a caixa completa |
| **Send As** | `Get-RecipientPermission` | Enviar e-mail como se fosse a caixa compartilhada |
| **Send on Behalf** | `Get-Mailbox` → `GrantSendOnBehalfTo` | Enviar em nome da caixa (remetente visível) |

---

## Desconectar a sessão

```powershell
Disconnect-ExchangeOnline -Confirm:$false
```

---

## Referências

- [Caixas de correio compartilhadas no Exchange Online — Microsoft Learn](https://learn.microsoft.com/pt-br/exchange/collaboration-exo/shared-mailboxes)
- [Get-MailboxPermission — Microsoft Learn](https://learn.microsoft.com/pt-br/powershell/module/exchange/get-mailboxpermission)
- [Get-RecipientPermission — Microsoft Learn](https://learn.microsoft.com/pt-br/powershell/module/exchange/get-recipientpermission)
