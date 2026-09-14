# Procedimento de Teste de Envio SMTP via Telnet

## Objetivo

Validar a conectividade e o envio de mensagens através de um servidor SMTP utilizando o protocolo SMTP via Telnet.

---

## Pré-requisitos

- Cliente Telnet instalado e habilitado.
- Conectividade de rede com o servidor SMTP.
- Porta TCP 25 liberada entre a estação de origem e o servidor SMTP.

### Validar Conectividade

```powershell
Test-NetConnection <SERVIDOR_SMTP> -Port 25
```

Resultado esperado:

```text
TcpTestSucceeded : True
```

---

## Conectar ao Servidor SMTP

Abra um prompt de comando e execute:

```cmd
telnet <SERVIDOR_SMTP> 25
```

Resposta esperada:

```text
220 <SERVIDOR_SMTP> ESMTP Service Ready
```

---

## Identificar o Cliente SMTP

Digite:

```text
EHLO <DOMINIO>
```

Exemplo:

```text
EHLO empresa.com.br
```

Resposta esperada:

```text
250-PIPELINING
250-SIZE
250-STARTTLS
250 HELP
```

---

## Informar o Remetente

```text
MAIL FROM:<remetente@dominio.com>
```

Resposta esperada:

```text
250 2.1.0 Sender OK
```

---

## Informar o Destinatário

```text
RCPT TO:<destinatario@dominio.com>
```

Resposta esperada:

```text
250 2.1.5 Recipient OK
```

---

## Iniciar a Mensagem

```text
DATA
```

Resposta esperada:

```text
354 Start mail input; end with <CRLF>.<CRLF>
```

---

## Escrever a Mensagem

```text
Subject: Teste SMTP via Telnet

Teste de envio SMTP para validação.

Servidor: <SERVIDOR_SMTP>
Origem: Telnet

.
```

> O caractere `.` (ponto), sozinho em uma linha, finaliza a mensagem.

Resposta esperada:

```text
250 2.0.0 Queued for delivery
```

---

## Encerrar a Sessão

```text
QUIT
```

Resposta esperada:

```text
221 2.0.0 Service closing transmission channel
```

---

## Exemplo Completo

```text
telnet <SERVIDOR_SMTP> 25

EHLO <DOMINIO>

MAIL FROM:<remetente@dominio.com>

RCPT TO:<destinatario@dominio.com>

DATA

Subject: Teste SMTP via Telnet

Teste de envio SMTP para validação.

.

QUIT
```

---

## Principais Erros

### Relay Negado

```text
550 5.7.1 Unable to relay
```

O servidor SMTP não permite o envio para o destinatário informado ou exige autenticação.

### Destinatário Não Encontrado

```text
550 5.1.1 User unknown
```

O endereço de e-mail não existe ou não foi encontrado.

### Serviço Indisponível

```text
421 Service not available
```

O serviço SMTP está indisponível ou em manutenção.

### Falha de Conectividade

```text
Connecting To <SERVIDOR_SMTP>...Could not open connection
```

Verificar DNS, firewall, rota de rede e disponibilidade da porta 25.

---

## Checklist de Validação

- [ ] Porta TCP 25 acessível
- [ ] Comando EHLO aceito
- [ ] Remetente aceito
- [ ] Destinatário aceito
- [ ] Mensagem enfileirada com sucesso
- [ ] E-mail recebido na caixa de destino
- [ ] Cabeçalho da mensagem validado (opcional)

---

**Data da execução:** ____/____/______  
**Executado por:** ____________________  
**Servidor testado:** ____________________
``