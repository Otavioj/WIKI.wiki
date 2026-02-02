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

```powershell
#Abra o SharePoint Online Management Shell e execute:
Connect-SPOService -Url https://dominio-admin.sharepoint.com -Credential nome@dominio.com.br

#Localizar o OneDrive eliminado
Get-SPODeletedSite -Identity https://dominio.my.sharepoint.com/personal/nome_dominio_com_br

#Se não souber o URL do OneDrive eliminado, execute o seguinte comando:
Get-SPODeletedSite -IncludeOnlyPersonalSite | FT url

#Restaure o OneDrive para um estado ativo:
Restore-SPODeletedSite -Identity https://dominio-my.sharepoint.com/personal/nome_dominio_com_br

#Atribua um administrador ao OneDrive para aceder aos dados necessários:
Set-SPOUser -Site https://dominio-my.sharepoint.com/personal/nome_dominio_com_br -LoginName nome@dominio.com.br -IsSiteCollectionAdmin $True
