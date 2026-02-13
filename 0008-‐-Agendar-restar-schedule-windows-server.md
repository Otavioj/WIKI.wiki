# Agendar reboot no schedule windows server

```cmd
# Remove tarefa antiga se existir
Unregister-ScheduledTask -TaskName "ReinicioSemanal" -Confirm:$false -ErrorAction SilentlyContinue

# Ação: Reinício forçado com delay de 60s e mensagem
$action = New-ScheduledTaskAction -Execute "shutdown.exe" -Argument "/r /f /t 60 /d p:0:0 /c 'Reinício programado toda segunda às 00:10. Cancelar: shutdown /a'"

# Trigger: Toda segunda-feira às 00:10
$trigger = New-ScheduledTaskTrigger -Weekly -DaysOfWeek Monday -At "00:10"

# Principal: Executa como SYSTEM com privilégios elevados
$principal = New-ScheduledTaskPrincipal -UserId "SYSTEM" -LogonType ServiceAccount -RunLevel Highest

# Registro da tarefa
Register-ScheduledTask -TaskName "ReinicioSemanal" -Action $action -Trigger $trigger -Principal $principal -Description "Reinicia o servidor toda segunda-feira às 00:10" -Force
```