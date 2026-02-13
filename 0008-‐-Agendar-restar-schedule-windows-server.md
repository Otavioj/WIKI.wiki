# Agendar reboot no schedule windows server

### Crie 2 arquivos: um .bat com o comando de reboot e um .cmd para agendar sua execução toda segunda às 00:10 no Windows Server 2019. Salve em C:\Scripts\ (crie a pasta) e execute o CMD como Admin.

1. Arquivo de Reboot (salve como Reboot.bat)

```cmd
@echo off
REM Mensagem e reinício forçado em 60s (cancelar: shutdown /a)
shutdown /r /f /t 60 /d p:0:0 /c "Reinicio programado toda segunda 00:10. Cancelar: shutdown /a"

```

2. Arquivo para Agendar (salve como AgendarReboot.cmd)
```cmd
@echo off
REM Remove tarefa antiga
schtasks /delete /tn "ReinicioSemanal" /f >nul 2>&1

REM Agenda execucao do Reboot.bat toda segunda 00:10 como SYSTEM
schtasks /create /tn "ReinicioSemanal" /tr "C:\Scripts\Reboot.bat" /sc weekly /d MON /st 00:10 /ru SYSTEM /rl HIGHEST /f

echo Tarefa criada! Executara Reboot.bat toda segunda 00:10.
echo Verifique: taskschd.msc
pause
```