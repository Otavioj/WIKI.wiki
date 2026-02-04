# Procedimento Técnico: Inclusão de administrador local em maquina AADJ

## Objetivo
Adicionar usuários ao grupo "Administradores" local em dispositivos AADJ

**Responsável:** OjayS

**Versão:** 1.0

**Data:** 30/01/2026

## Pré-requisitos
- Global Admin ou Administrador de maquinas no Intune

## Passos Detalhados via Powershell
```powershell
Add-LocalGroupMember -Group "Administradores do Hyper-V" -Member "AzureAD\otavio.j@outlook.com"
```
