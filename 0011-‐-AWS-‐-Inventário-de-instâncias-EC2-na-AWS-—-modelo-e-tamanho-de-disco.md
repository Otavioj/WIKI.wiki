# Inventário de instâncias EC2 na AWS — modelo e tamanho de disco

Procedimento para levantar as instâncias EC2 (tipo da instância e volumes EBS)
em uma conta ou em todas as contas da organização.

**Ambiente:** AWS Organizations + IAM Identity Center (SSO)
**Última atualização:** 27/08/2026

---

## Sumário

1. [Antes de começar](#1-antes-de-começar)
2. [Exportar uma conta pelo console](#2-exportar-uma-conta-pelo-console-rápido)
3. [Exportar uma conta pelo CloudShell](#3-exportar-uma-conta-pelo-cloudshell-com-disco)
4. [Todas as contas — AWS Config Aggregator](#4-todas-as-contas--aws-config-aggregator)
5. [Todas as contas — loop de perfis SSO](#5-todas-as-contas--loop-de-perfis-sso)
6. [Permissões necessárias](#6-permissões-necessárias)
7. [Armadilhas conhecidas](#7-armadilhas-conhecidas)

---

## 1. Antes de começar

### O que significa "tamanho do disco"

São duas coisas diferentes. Defina qual você precisa antes de escolher o caminho:

| Leitura | O que é | Como obter |
|---|---|---|
| **Volume EBS provisionado** | Ex.: 100 GiB gp3 — o que a AWS cobra | EC2 API / AWS Config *(coberto neste documento)* |
| **Ocupação real no SO** | Ex.: `/var` em 87% | SSM Inventory ou CloudWatch Agent *(fora do escopo)* |

### Instance store não aparece como EBS

Instâncias das famílias `d`, `i`, `is` (e similares) têm disco NVMe efêmero
embutido no tipo da instância. Esse disco **não** aparece em `describe-volumes`.
Se houver esse tipo de máquina no parque, complemente com a tabela de
especificações do tipo da instância.

---

## 2. Exportar uma conta pelo console (rápido)

Use quando precisar só de nome, ID e tipo da instância — **sem disco**.

1. Abra **EC2 → Instances**
2. Aplique o filtro desejado (ex.: `Instance state = running`)
3. Clique na **engrenagem de preferências** e marque as colunas que quer no arquivo
4. Clique no **ícone de download da lista em CSV**, no canto superior direito da tabela

### Limitações

- Exporta **apenas as colunas visíveis** — por isso o passo 3 vem antes
- Respeita o filtro ativo na tela
- **Não traz tamanho de disco**: a página de Instances não expõe EBS como coluna
- Cobre somente a conta e a região abertas no momento

---

## 3. Exportar uma conta pelo CloudShell (com disco)

Use quando precisar do tamanho dos volumes. Não exige instalar nem configurar
nada — o CloudShell herda a sessão do console.

1. No console da conta desejada, clique no ícone do **CloudShell** na barra superior
2. Cole o bloco abaixo

```bash
REGION=$(aws configure get region)
ACCT=$(aws sts get-caller-identity --query Account --output text)

# Volumes EBS anexados
aws ec2 describe-volumes \
  --filters Name=attachment.status,Values=attached \
  --query 'Volumes[].{i:Attachments[0].InstanceId,s:Size,t:VolumeType}' \
  --output json > vols.json

# Instâncias (ajuste ou remova o filtro de estado conforme a necessidade)
aws ec2 describe-instances \
  --filters Name=instance-state-name,Values=running \
  --output json > inst.json

# Cruza os dois e gera o CSV
jq -r --arg acct "$ACCT" --arg reg "$REGION" --slurpfile v vols.json '
  ($v[0] | group_by(.i)
     | map({key: .[0].i,
            value: {qtd: length, gib: (map(.s)|add), tipos: (map(.t)|unique|join("/"))}})
     | from_entries) as $vm
  | ["Conta","Regiao","Nome","InstanceId","Tipo","Estado","AZ","SO","QtdDiscos","TotalGiB","TipoDisco"],
    ( .Reservations[].Instances[]
      | [ $acct, $reg,
          ((.Tags // []) | map(select(.Key=="Name")) | .[0].Value // ""),
          .InstanceId, .InstanceType, .State.Name, .Placement.AvailabilityZone,
          (.PlatformDetails // ""),
          ($vm[.InstanceId].qtd // 0),
          ($vm[.InstanceId].gib // 0),
          ($vm[.InstanceId].tipos // "") ] )
  | @csv' inst.json > ec2-inventario.csv

wc -l ec2-inventario.csv
```

3. Confira a contagem de linhas (instâncias + 1 de cabeçalho)
4. Baixe pelo menu **Actions → Download file**, informando `ec2-inventario.csv`

### Abrindo no Excel em português

O arquivo usa vírgula como separador. Não abra com duplo clique — use
**Dados → De Texto/CSV** e selecione vírgula, senão tudo cai numa coluna só.

---

## 4. Todas as contas — AWS Config Aggregator

Caminho mais rápido para visão org-wide: uma query SQL cobre todas as contas e
regiões de uma vez, sem assumir role em nada.

**Pré-requisito:** AWS Config habilitado nas contas, com um *aggregator*
org-wide na conta de gestão ou numa conta delegada.

Verifique se já existe:

```bash
aws configservice describe-configuration-aggregators
```

### 4.1 Instâncias (modelo)

```bash
aws configservice select-aggregate-resource-config \
  --configuration-aggregator-name NOME_DO_AGGREGATOR \
  --expression "SELECT accountId, awsRegion, resourceId, resourceName, \
                configuration.instanceType, configuration.state.name, availabilityZone \
                WHERE resourceType = 'AWS::EC2::Instance'" \
  --max-results 100
```

### 4.2 Volumes (disco)

```bash
aws configservice select-aggregate-resource-config \
  --configuration-aggregator-name NOME_DO_AGGREGATOR \
  --expression "SELECT accountId, awsRegion, resourceId, configuration.size, \
                configuration.volumeType, configuration.iops, configuration.encrypted, \
                configuration.attachments \
                WHERE resourceType = 'AWS::EC2::Volume'" \
  --max-results 100
```

### 4.3 Cruzamento

O AWS Config **não faz JOIN**. Rode as duas queries, exporte em JSON e cruze por
`instanceId` — que fica dentro de `configuration.attachments` — no Excel, jq ou pandas.

Ambas paginam: guarde o `NextToken` do retorno e repita com `--next-token` até
vir vazio.

> As mesmas queries funcionam pelo console em **Config → Advanced queries**,
> se preferir a interface gráfica.

---

## 5. Todas as contas — loop de perfis SSO

Caminho universal, funciona mesmo sem AWS Config habilitado.

### 5.1 Listar as contas ativas

```bash
aws organizations list-accounts \
  --query 'Accounts[?Status==`ACTIVE`].[Id,Name]' --output text
```

### 5.2 Configurar um perfil por conta

No `~/.aws/config`, um bloco por conta:

```ini
[sso-session vibra]
sso_start_url = https://SUA-ORG.awsapps.com/start
sso_region = us-east-1

[profile conta-123456789012]
sso_session    = vibra
sso_account_id = 123456789012
sso_role_name  = ReadOnlyAccess
region         = sa-east-1
```

Autentique uma única vez para toda a sessão:

```bash
aws sso login --sso-session vibra
```

**Alternativa sem SSO por conta** (role padronizada da organização):

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::123456789012:role/OrganizationAccountAccessRole \
  --role-session-name inventario
```

### 5.3 Descobrir as regiões habilitadas

Não varra as 30+ regiões à toa — a chamada demora e a maioria está vazia.

```bash
aws ec2 describe-regions --query 'Regions[].RegionName' --output text
```

### 5.4 Rodar o bloco da seção 3 por conta × região

É o mesmo bloco, trocando `aws` por `aws --profile $P --region $R` e mandando a
saída para um arquivo por conta/região. Depois concatene os CSVs mantendo apenas
o primeiro cabeçalho:

```bash
head -1 $(ls parciais/*.csv | head -1) > ec2-inventario-consolidado.csv
tail -q -n +2 parciais/*.csv          >> ec2-inventario-consolidado.csv
```

### 5.5 Conferência cruzada (opcional)

O Resource Explorer dá a contagem org-wide em segundos — **não traz disco**, mas
serve para validar se o total do seu inventário bate:

```bash
aws resource-explorer-2 search --query-string "resourcetype:ec2:instance"
```

---

## 6. Permissões necessárias

Apenas leitura, em todos os casos.

| Caminho | Permissões |
|---|---|
| Config Aggregator (seção 4) | `config:SelectAggregateResourceConfig` na conta do aggregator |
| Loop de contas (seção 5) | `ec2:DescribeInstances`, `ec2:DescribeVolumes`, `ec2:DescribeRegions` em cada conta + `organizations:ListAccounts` na conta de gestão |

A policy gerenciada `ReadOnlyAccess` já cobre tudo isso, mas é bem mais ampla do
que o necessário. Para uso recorrente, prefira uma policy dedicada com apenas as
ações acima.

---

## 7. Armadilhas conhecidas

- **Filtro de estado** — `describe-instances` sem filtro retorna também instâncias
  `stopped`; com `Values=running` você replica o filtro do console. Para custo,
  lembre que instância parada continua pagando EBS.
- **Volumes desanexados** — o filtro `attachment.status=attached` esconde volumes
  órfãos. Se o objetivo for FinOps, rode uma segunda query sem esse filtro: volume
  sem anexo costuma ser desperdício puro.
- **Contas suspensas** — `list-accounts` retorna contas `SUSPENDED`; o filtro
  `Status==ACTIVE` evita erros de assume-role no meio do loop.
- **Paginação** — tanto o Config quanto a CLI paginam. A CLI pagina sozinha na
  maioria dos comandos, mas `select-aggregate-resource-config` exige tratar o
  `NextToken` manualmente.
- **Defasagem do Config** — o aggregator reflete o último snapshot registrado, não
  o estado ao vivo. Para conferência de faturamento use a API do EC2 direto.
