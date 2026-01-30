Query KQL para Delete ManagedDevice
Use esta query base em um workbook simples para listar exclusões:

IntuneAuditLogs
| where OperationName has "Delete ManagedDevice"
| extend User = tostring(todynamic(Properties).Actor.UPN)
| extend DeviceId = tostring(todynamic(Properties).TargetObjectIds[0])
| join kind=leftouter IntuneDevices on DeviceId
| project TimeGenerated, User, DeviceName, DeviceId, Result
| sort by TimeGenerated desc

<img width="1402" height="273" alt="image" src="https://github.com/user-attachments/assets/ab749019-2644-4fc4-a7ad-fba7d638007a" />
