# Restaurar OneDrive de utilizador já removido do Microsoft 365

## Objetivo
Este procedimento descreve como restaurar o OneDrive de um utilizador quando ele já não aparece no centro de administração do Microsoft 365, utilizando o SharePoint Online Management Shell.

**Responsável:** OjayS  
**Versão:** 1.0  
**Data:** 02/02/2026

## Pré-requisitos
- Ser **Global Administrator** ou SharePoint Administrator no tenant
- SharePoint Online Management Shell instalado na estação de trabalho
- Credenciais de administrador do tenant (UPN, por exemplo, `nome@dominio.com.br`)

---

## 1. Conectar ao SharePoint Online Admin

Abra o SharePoint Online Management Shell e execute:

```powershell
Connect-SPOService -Url https://dominio-admin.sharepoint.com -Credential nome@dominio.com.br


---

## 2. Localizar o OneDrive eliminado

```powershell

Get-SPODeletedSite -Identity https://dominio.my.sharepoint.com/personal/nome_dominio_com_br