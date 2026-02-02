# Restaurar OneDrive de utilizador já removido do Microsoft 365

Este procedimento descreve como restaurar o OneDrive de um utilizador quando ele já não aparece no centro de administração do Microsoft 365, utilizando o SharePoint Online Management Shell.[web:5][web:10][web:16]

---

## Pré‑requisitos

- Ser **Global Administrator** ou SharePoint Administrator no tenant.[web:5]
- SharePoint Online Management Shell instalado na estação de trabalho.[web:5]
- Credenciais de administrador do tenant (UPN, por exemplo, `nome@dominio.com`)

---

## 1. Conectar ao SharePoint Online Admin

Abra o SharePoint Online Management Shell e execute:

```powershell

Connect-SPOService -Url https://dominio-admin.sharepoint.com -Credential nome@dominio.com

Get-SPODeletedSite -Identity https://dominio-my.sharepoint.com/personal/nome_dominio_com_br

Get-SPODeletedSite -Identity https://dominio-my.sharepoint.com/personal/nome_dominio_com_br



Get-SPODeletedSite -IncludeOnlyPersonalSite | FT Url
