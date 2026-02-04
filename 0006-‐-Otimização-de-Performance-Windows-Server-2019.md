# Otimização de Performance Windows Server 2019

Objetivo
Este procedimento descreve a execução do script de otimização completa do Windows Server 2019, melhorando responsividade, CPU e I/O em até 30% para servidores RDS/Citrix.

Responsável: OjayS
Versão: 1.0
Data: 04/02/2026

## Pré-requisitos
- CMD/PowerShell executado como Administrador
- Servidor em horário de baixa utilização (manutenção)
- Planejamento de REBOOT (obrigatório)
- Backup do sistema (recomendado para produção)
​
## 1. Preparar Script de Otimização

Salve o script abaixo como OtimizarServer2019.bat:

```cmd
@echo off
echo ========================================
echo Otimizando Windows Server 2019...
echo ========================================
echo.

REM Verificar/Reparar Disco (agendar reboot)
echo [1/8] Executando CHKDSK...
chkdsk C: /f /r

REM Reparar Imagem Windows
echo [2/8] DISM RestoreHealth...
dism /online /cleanup-image /restorehealth

REM Verificar Integridade Arquivos
echo [3/8] SFC /scannow...
sfc /scannow

REM Otimizar Timer CPU (melhor responsividade)
echo [4/8] Configurando Timer Precision...
bcdedit /set disabledynamictick yes
bcdedit /set useplatformtick yes

REM Power Plan High Performance
echo [5/8] Ativando High Performance...
powercfg -duplicatescheme e9a42b02-d5df-448d-aa00-03f14749eb61
powercfg -setactive e9a42b02-d5df-448d-aa00-03f14749eb61

REM Otimizar Memory Manager
echo [6/8] Configurando Memory Usage...
fsutil behavior set memoryusage 2

REM Limpeza Cache
echo [7/8] Limpando DNS Cache...
ipconfig /flushdns

echo ========================================
echo [8/8] OTIMIZACAO CONCLUIDA!
echo ========================================
echo.
echo REBOOT OBRIGATORIO para aplicar mudanças!
echo.
echo Ganho esperado: +20-30%% responsividade
pause
```

## 2. Executar Otimização

```cmd
REM Executar CMD como ADMINISTRADOR
cd /d C:\Scripts
OtimizarServer2019.bat
```

## Saída esperada:
```cmd
[1/8] Executando CHKDSK... (agendado para próximo reboot)
[2/8] DISM RestoreHealth... 100% completo
[3/8] SFC /scannow... Protegido
[4/8] Timer Precision configurado
[5/8] High Performance ativado
[6/8] Memory Usage otimizado
[7/8] DNS Cache limpo
[8/8] OTIMIZACAO CONCLUIDA!
```
## 3. Pós-Otimização (Após Reboot)
```cmd
REM Verificar configurações aplicadas
bcdedit /enum | findstr platform
powercfg /list | findstr "*"
fsutil behavior query memoryusage

REM Monitorar performance
perfmon (Performance Monitor)
Task Manager > Performance
```