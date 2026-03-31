# 🔧 Fix: Restaurar Sincronização de Usuário — Entra ID x Active Directory

> **Categoria:** Identity & Access Management  
> **Autor:** Otavio J.
> **Produto:** Microsoft Entra ID (Azure AD) + Azure AD Connect  
> **Severidade:** Média  
> **Última atualização:** 2026-03-31

---

## 📋 Descrição do Problema

Usuário existe no Active Directory (AD) local e no Entra ID, porém a sincronização está interrompida. O campo `On-premises sync enabled` aparece como `No` e a data do último sync está desatualizada.

**Sintomas:**

- `On-premises sync enabled: No`
- `On-premises last sync date time` com data antiga
- Todos os outros usuários sincronizam normalmente
- Sem erros visíveis em **Entra ID → Azure AD Connect → Sync Errors**
- No **Synchronization Service Manager**, o objeto aparece como `Synchronized`

**Causa raiz:**

O `sourceAnchor` (ImmutableID) do objeto no AD local é **diferente** do `OnPremisesImmutableId` registrado no objeto cloud do Entra ID, impedindo o vínculo entre os dois objetos.

---

## 🔍 Diagnóstico

### 1. Verificar o ImmutableID nos dois lados

```powershell
# Conectar ao Entra ID
Connect-MgGraph -Scopes "User.ReadWrite.All"

# Obter ImmutableID do AD Local
$adUser = Get-ADUser -Identity "<SAMAccountName>" -Properties ObjectGUID
$immutableIdLocal = [System.Convert]::ToBase64String($adUser.ObjectGUID.ToByteArray())

# Obter ImmutableID do Entra ID
$immutableIdCloud = (Get-MgUser -UserId "<UPN>@<dominio>.com.br" `
  -Property OnPremisesImmutableId).OnPremisesImmutableId

# Comparar
Write-Host "AD Local : $immutableIdLocal" -ForegroundColor Cyan
Write-Host "Entra ID : $immutableIdCloud" -ForegroundColor Yellow

if ($immutableIdLocal -eq $immutableIdCloud) {
    Write-Host "✅ ImmutableIDs IGUAIS" -ForegroundColor Green
} else {
    Write-Host "❌ ImmutableIDs DIFERENTES - Causa confirmada!" -ForegroundColor Red
}
```

### 2. Verificar no Synchronization Service Manager

1. Abrir o **Synchronization Service Manager** no servidor do AD Connect
2. Aba **Connectors** → duplo clique no conector do AD local
3. **Search Connector Space** → buscar pelo `Distinguished Name` do usuário
4. Verificar o status do objeto (esperado: `Synchronized`)
5. Aba **Metaverse Search** → buscar por `accountName`
6. Verificar se o objeto possui **dois conectores** vinculados (AD local + Entra ID)

---

## 🛠️ Solução

### Pré-requisitos

- [ ] Acesso de administrador ao servidor do Azure AD Connect
- [ ] Permissão `User.ReadWrite.All` no Entra ID
- [ ] Licenças do usuário documentadas antes da alteração

---

### Etapa 1 — Backup

```powershell
Connect-MgGraph -Scopes "User.ReadWrite.All"

# Exportar dados do objeto cloud
Get-MgUser -UserId "<UPN>@<dominio>.com.br" `
  -Property DisplayName,UserPrincipalName,OnPremisesImmutableId,`
  AssignedLicenses,AccountEnabled,Mail | `
  Export-Csv C:\backup_usuario_cloud.csv -NoTypeInformation

# Exportar dados do objeto AD local
Get-ADUser -Identity "<SAMAccountName>" -Properties * | `
  Export-Csv C:\backup_usuario_adlocal.csv -NoTypeInformation
```

> ⚠️ **Guarde os arquivos CSV antes de continuar.**

---

### Etapa 2 — Corrigir o ImmutableID no Entra ID

```powershell
# Substituir o ImmutableID no Entra ID pelo valor correto do AD local
Set-MgUser -UserId "<UPN>@<dominio>.com.br" `
  -OnPremisesImmutableId "<ImmutableID_do_AD_Local>"
```

> 💡 O valor do `ImmutableID_do_AD_Local` é o `sourceAnchor` obtido no diagnóstico (Etapa 1).

---

### Etapa 3 — Forçar Sincronização

No servidor do Azure AD Connect:

```powershell
Start-ADSyncSyncCycle -PolicyType Delta
```

Aguardar **5 a 10 minutos**.

---

### Etapa 4 — Validar

```powershell
Get-MgUser -UserId "<UPN>@<dominio>.com.br" `
  -Property OnPremisesSyncEnabled, OnPremisesLastSyncDateTime, OnPremisesImmutableId
```

**Resultado esperado:**

| Campo | Valor Esperado |
|---|---|
| `OnPremisesSyncEnabled` | `True` |
| `OnPremisesLastSyncDateTime` | Data atual |
| `OnPremisesImmutableId` | Igual ao `sourceAnchor` do AD local |

---

### Etapa 5 — Verificar Licenças

Confirmar no portal do Entra ID que as licenças do usuário permanecem atribuídas após o vínculo.

---

## ✅ Critério de Sucesso

- `On-premises sync enabled: Yes` no portal do Entra ID
- `On-premises last sync date time` atualizado com a data atual
- Usuário consegue autenticar normalmente
- Licenças preservadas

---

## ⚠️ Pontos de Atenção

- Executar preferencialmente em **horário de baixo impacto**
- Se após o sync o conflito persistir, pode ser necessário deletar o objeto cloud antigo antes de re-sincronizar — avaliar caso a caso
- Não alterar o `ImmutableID` do AD local, apenas o do Entra ID

---

## 🔗 Referências

- [Microsoft Docs — Azure AD Connect sync](https://learn.microsoft.com/en-us/azure/active-directory/hybrid/how-to-connect-sync-whatis)
- [Microsoft Docs — OnPremisesImmutableId](https://learn.microsoft.com/en-us/graph/api/user-update)
- [Troubleshoot object synchronization](https://learn.microsoft.com/en-us/azure/active-directory/hybrid/tshoot-connect-object-not-syncing)
