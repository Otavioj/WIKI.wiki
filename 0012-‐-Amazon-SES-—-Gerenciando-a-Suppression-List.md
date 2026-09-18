# Amazon SES — Gerenciando a Suppression List

Guia prático para listar, consultar e remover endereços da *suppression list* do Amazon SES via AWS CLI.

> A suppression list é gerenciada pela API **SESv2** (`aws sesv2`). Os comandos da API v1 (`aws ses`) **não** funcionam para isso.

---

## Pré-requisitos

- AWS CLI v2 instalada e configurada (`aws configure`)
- Permissões IAM para as ações:
  - `ses:ListSuppressedDestinations`
  - `ses:GetSuppressedDestination`
  - `ses:DeleteSuppressedDestination`
  - `ses:PutSuppressedDestination` (opcional, para inclusão manual)
- Região correta (`--region`), já que a lista é **por conta e por região**

Exemplo de policy mínima:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "ses:ListSuppressedDestinations",
        "ses:GetSuppressedDestination",
        "ses:DeleteSuppressedDestination",
        "ses:PutSuppressedDestination"
      ],
      "Resource": "*"
    }
  ]
}
```

---

## Listar endereços suprimidos

### Listagem simples

```bash
aws sesv2 list-suppressed-destinations --region us-east-1
```

### Saída em tabela (apenas campos úteis)

```bash
aws sesv2 list-suppressed-destinations \
  --region us-east-1 \
  --query 'SuppressedDestinationSummaries[].[EmailAddress,Reason,LastUpdateTime]' \
  --output table
```

### Filtrando por motivo e período

```bash
aws sesv2 list-suppressed-destinations \
  --reasons BOUNCE \
  --start-date 2026-01-01 \
  --end-date 2026-09-18 \
  --page-size 100
```

Valores aceitos em `--reasons`: `BOUNCE`, `COMPLAINT` (pode informar os dois).

### Paginação

A resposta é paginada. Se vier o campo `NextToken`, repita a chamada:

```bash
aws sesv2 list-suppressed-destinations --next-token "<TOKEN>"
```

Ou deixe a CLI paginar automaticamente e exportar tudo para CSV:

```bash
aws sesv2 list-suppressed-destinations \
  --no-paginate false \
  --query 'SuppressedDestinationSummaries[].[EmailAddress,Reason,LastUpdateTime]' \
  --output text | tr '\t' ',' > suppression-list.csv
```

---

## Consultar um endereço específico

```bash
aws sesv2 get-suppressed-destination \
  --email-address fulano@dominio.com
```

Retorna detalhes do registro (motivo, data, e o feedback original quando disponível).
Se o endereço **não** estiver suprimido, a CLI retorna `NotFoundException` — o que é o resultado esperado.

Verificação em script:

```bash
if aws sesv2 get-suppressed-destination --email-address "$EMAIL" >/dev/null 2>&1; then
  echo "SUPRIMIDO: $EMAIL"
else
  echo "OK: $EMAIL"
fi
```

---

## Remover da suppression list

### Um endereço

```bash
aws sesv2 delete-suppressed-destination \
  --email-address fulano@dominio.com
```

O comando não retorna saída em caso de sucesso.

### Vários endereços (a partir de um arquivo)

`emails.txt` com um endereço por linha:

```bash
while read -r EMAIL; do
  [ -z "$EMAIL" ] && continue
  echo "Removendo $EMAIL"
  aws sesv2 delete-suppressed-destination --email-address "$EMAIL"
done < emails.txt
```

### Limpar toda a lista (⚠️ use com cuidado)

```bash
aws sesv2 list-suppressed-destinations \
  --query 'SuppressedDestinationSummaries[].EmailAddress' \
  --output text \
  | tr '\t' '\n' \
  | while read -r EMAIL; do
      aws sesv2 delete-suppressed-destination --email-address "$EMAIL"
    done
```

Antes de rodar em produção, gere primeiro o CSV de backup mostrado acima.

---

## Adicionar manualmente

```bash
aws sesv2 put-suppressed-destination \
  --email-address fulano@dominio.com \
  --reason COMPLAINT
```

`--reason` aceita `BOUNCE` ou `COMPLAINT`.

---

## Configuração de supressão automática (nível de conta)

Consultar o comportamento atual:

```bash
aws sesv2 get-account --query 'SuppressionAttributes'
```

Alterar quais motivos geram supressão automática:

```bash
# suprimir apenas por reclamação
aws sesv2 put-account-suppression-attributes --suppressed-reasons COMPLAINT

# suprimir por ambos (padrão recomendado)
aws sesv2 put-account-suppression-attributes --suppressed-reasons BOUNCE COMPLAINT

# desativar a supressão automática
aws sesv2 put-account-suppression-attributes --suppressed-reasons
```

Também é possível sobrescrever esse comportamento por *configuration set*:

```bash
aws sesv2 put-configuration-set-suppression-options \
  --configuration-set-name meu-config-set \
  --suppressed-reasons COMPLAINT
```

---

## Pelo console

**Amazon SES → Configuration → Suppression list**

Permite buscar, adicionar e remover endereços individualmente, além de exportar a lista.

---

## Observações importantes

| Ponto | Detalhe |
|---|---|
| **Escopo** | A lista é por **conta AWS + região**. Remover em `us-east-1` não afeta `sa-east-1`. |
| **Suppression list global da AWS** | Existe uma lista global mantida pela AWS, invisível e não editável pelo cliente. Se o endereço já foi removido da sua lista e o envio continua bloqueado, provavelmente é a global — a saída é abrir ticket no AWS Support. |
| **Reincidência** | Se o endereço volta para a lista logo após a remoção, o destino continua gerando hard bounce ou reclamação. Investigue a causa antes de reenviar — reenviar para endereços inválidos degrada a reputação da conta e pode levar à suspensão do envio. |
| **Desligar BOUNCE** | Tecnicamente possível, mas não recomendado: a supressão por hard bounce é o principal mecanismo de proteção da reputação. |
| **Auditoria** | Vale versionar o CSV exportado antes de qualquer limpeza em massa. |

---

## Referências

- [Amazon SES account-level suppression list](https://docs.aws.amazon.com/ses/latest/dg/sending-email-suppression-list.html)
- [AWS CLI — `aws sesv2`](https://docs.aws.amazon.com/cli/latest/reference/sesv2/)
