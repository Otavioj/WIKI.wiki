# **Procedimento: Aplicar Logon Hours no Active Directory usando Usuário Modelo (Template User)**  
**Método:** *Use a Template User (Recommended)*  
**Objetivo:** Replicar configurações de *logonHours* para múltiplos usuários no AD de forma padronizada.

---

## **1. Visão Geral**
O atributo **logonHours** do Active Directory define os horários permitidos de logon para cada usuário.  
Como sua estrutura é um array de 168 bytes (7 dias × 24 horas), configurá-lo manualmente é complexo.  
A forma mais eficiente é configurar um **usuário modelo** via ADUC e copiar essa configuração para outros usuários usando PowerShell.

---

## **2. Pré‑requisitos**
- Permissões administrativas no AD.  
- Módulo **ActiveDirectory** instalado.  
- Acesso ao **Active Directory Users and Computers (ADUC)**.  
- Ambiente **AD DS (on‑premises)** — *não funciona em Azure AD/Entra ID*.

---

## **3. Criar e Configurar o Usuário Modelo**
1. Abra o **Active Directory Users and Computers (ADUC)**.  
2. Crie ou selecione um usuário que servirá como modelo (ex.: `TemplateUser`).  
3. Abra as propriedades do usuário.  
4. Acesse: **Account → Logon Hours…**  
5. Configure os horários desejados.  
6. Salve as alterações.

---

## **4. Capturar os Logon Hours do Usuário Modelo**
```powershell
$hours = (Get-ADUser -Identity "TemplateUser" -Properties logonHours).logonHours
```

---

## **5. Aplicar Logon Hours a um Usuário Específico**
```powershell
Set-ADUser -Identity "TargetUser" -Replace @{logonHours = $hours}
```

---

## **6. Aplicar Logon Hours a Todos os Usuários de uma OU**
```powershell
Get-ADUser -Filter * -SearchBase "OU=Finance,DC=domain,DC=com" |
Set-ADUser -Replace @{logonHours = $hours}
```

---

## **7. Validar a Configuração**
```powershell
(Get-ADUser -Identity "TargetUser" -Properties logonHours).logonHours
```

Se retornar um array de 168 bytes, a configuração foi aplicada corretamente.

---

## **8. Observações Importantes**
- O atributo **logonHours** é armazenado em **UTC**.  
- O ADUC converte automaticamente para o fuso horário local.  
- Usuários sincronizados com Azure AD só terão logonHours aplicados se existirem no **AD local**.  
- Caso o usuário não exista no domínio consultado, o PowerShell retornará erro.

---

## **9. Referência Técnica**
Baseado no guia técnico do site *Active Directory Pro* (conteúdo interpretado e reescrito).

https://activedirectorypro.com/how-to-set-logon-hours-for-active-directory-users/