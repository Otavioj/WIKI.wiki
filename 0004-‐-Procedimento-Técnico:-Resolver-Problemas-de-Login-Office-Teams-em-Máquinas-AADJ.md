# Procedimento Técnico: Resolver Problemas de Login Office/Teams em Máquinas AADJ

## Objetivo
Resolver falhas de autenticação Office/Teams em dispositivos Azure AD Joined (AADJ), priorizando soluções **lado usuário** sem intervenção admin.

**Responsável:** OjayS  
**Versão:** 1.0  
**Data:** 30/01/2026

## Pré-requisitos
- Usuário final com acesso **local** à máquina AADJ
- Verificar: `Win+R > cmd > dsregcmd /status` (`AzureAdJoined: YES`)

**⚠️ Avisos**  
- **Teste #1 primeiro** – resolve **90% dos casos**  
- Backup credenciais (opcional)  
- Escalar para admin se todas falharem

## Solução Rápida (Lado Usuário)

### 1. Desconectar Work/School (90% eficaz)
### 2. Limpar Cache AAD (Registry)
### 3. Limpar Credenciais

## Solução Definitiva (Admin)
### 4. Verificar Entra ID
### 5. Re-registrar AADJ
```cmd
REM CMD normal (NÃO admin)
dsregcmd /leave
dsregcmd /join
dsregcmd /status

dsregcmd /status | findstr "AzureAdJoined"
whoami /upn


