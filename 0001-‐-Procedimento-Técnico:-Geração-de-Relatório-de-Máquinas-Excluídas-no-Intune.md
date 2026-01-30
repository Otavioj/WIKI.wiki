# Procedimento Técnico: Geração de Relatório de Máquinas Excluídas no Intune

## Objetivo
Gerar relatório de dispositivos excluídos ("Delete ManagedDevice") usando Audit Logs e Log Analytics para auditoria e conformidade.[web:23]

**Responsável:** OjayS

**Versão:** 1.0

**Data:** 30/01/2026

## Pré-requisitos
- Acesso ao Microsoft Intune Admin Center com permissões de leitura em Audit Logs.
- Log Analytics Workspace configurado com dados do Intune (Diagnostic Settings ativados).
- PowerShell com Microsoft.Graph.Intune module (opcional para automação).

## Passos Detalhados

1. **Acessar Audit Logs no Portal Intune**
   - Vá para **Tenant administration > Audit logs**.
   - Filtre: **Category: Device**, **Activity: Delete** ou "Delete ManagedDevice".
   - Selecione período (ex: últimos 30 dias).
   - Exporte para CSV.

2. **Criar Workbook no Log Analytics**
   - No Azure Portal > Log Analytics > **Workbooks > New**.
   - Cole a query KQL:
     ```
     IntuneAuditLogs
     | where OperationName has "Delete ManagedDevice"
     | extend User = tostring(todynamic(Properties).Actor.UPN)
     | extend DeviceId = tostring(todynamic(Properties).TargetObjectIds[0])
     | join kind=leftouter IntuneDevices on DeviceId
     | project TimeGenerated, User, DeviceName, DeviceId, Result
     | sort by TimeGenerated desc
     ```
   - Salve como template e compartilhe.

3. **Automação via PowerShell (Opcional)**
   ```powershell
   Connect-MgGraph -Scopes "DeviceManagementManagedDevices.Read.All"
   $devices = Get-MgDeviceManagementManagedDevice -Filter "deletedDateTime ne null"
   $devices | Export-Csv -Path "Relatorio_Excluidos.csv" -NoTypeInformation
