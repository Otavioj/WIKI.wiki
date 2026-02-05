# Script para Teste de Envio de E-mail via CDO

#### Objetivo
Este procedimento documenta o uso do script VBScript fornecido para testar envio de e-mails usando CDO.Message em ambientes Windows, como automações empresariais. Ele é útil para validação rápida de conectividade SMTP em infraestruturas IT.

Responsável: OjayS

Versão: 1.0

Data: 05/02/2026

## Pré-requisitos
- Execute em máquina Windows com CDOSYS instalado (padrão desde Windows 2000).
- Permissões para acessar o servidor SMTP (porta 25 aberta no exemplo).
- Substitua credenciais fictícias por reais: "endereço do servidor SMTP", porta 25, from/to emails.
​
## Tenha PowerShell ou cscript disponível para execução.
```powershell
# Script para envio de e-mail (Teste CDO)

Set objEmail = CreateObject("CDO.Message")
objEmail.From = "Email para receber o teste"
objEmail.To = "otavio.j@outlook.com"
objEmail.Subject = "teste"
objEmail.TextBody = "teste"

objEmail.Configuration.Fields.Item _
("http://schemas.microsoft.com/cdo/configuration/sendusing") = 2

objEmail.Configuration.Fields.Item _
("http://schemas.microsoft.com/cdo/configuration/smtpserver") = "endereço do servidor SMTP"

objEmail.Configuration.Fields.Item _
("http://schemas.microsoft.com/cdo/configuration/smtpserverport") = 25

objEmail.Configuration.Fields.Update
objEmail.Send
```
#### Salve como teste_email.vbs

## Passos de Execução
- Abra prompt como administrador.
- Execute: cscript //nologo teste_email.vbs.
- Verifique inbox do destinatário ou logs de erro (ex: echo %errorlevel%).
- Para depuração, adicione On Error Resume Next e WScript.Echo Err.Description após .Send.