# AWS CloudFormation — Laboratorio Pratico

![AWS](https://img.shields.io/badge/AWS-CloudFormation-orange?logo=amazonaws&logoColor=orange)
![DIO](https://img.shields.io/badge/DIO-Bootcamp-blue?logo=dio&logoColor=blue)
![IaC](https://img.shields.io/badge/IaC-Infrastructure_as_Code-green)
![YAML](https://img.shields.io/badge/YAML-Templates-purple)

> **Repositorio de estudo:** Infraestrutura automatizada com AWS CloudFormation.
> Este laboratorio faz parte do programa de formacao da DIO e documenta
> conceitos, templates e boas praticas para modelagem de recursos AWS
> usando Infrastructure as Code (IaC).

---

## Indice

- [O que e CloudFormation?](#o-que-e-cloudformation)
- [Conceitos Fundamentais](#conceitos-fundamentais)
- [Anatomia de um Template](#anatomia-de-um-template)
- [Funcoes Intrinsecas (Intrinsic Functions)](#funcoes-intrinsecas-intrinsic-functions)
- [Estados de uma Stack](#estados-de-uma-stack)
- [Padroes de Projeto](#padroes-de-projeto)
- [Templates do Repositorio](#templates-do-repositorio)
- [Como Implantar](#como-implantar)
- [Boas Praticas](#boas-praticas)
- [Resolucao de Problemas Comuns](#resolucao-de-problemas-comuns)
- [Referencias](#referencias)
- [Autora](#autora)

---

## O que e CloudFormation?

O **AWS CloudFormation** e um servico de Infrastructure as Code (IaC) que permite
definir e provisionar recursos da AWS usando arquivos de template (YAML ou JSON).
Em vez de criar recursos manualmente no console, voce descreve toda a sua
infraestrutura em um arquivo de texto — e o CloudFormation cuida do
provisionamento, configuracao e gerenciamento do ciclo de vida.

### Por que usar CloudFormation?

| Beneficio | Descricao |
|-----------|-----------|
| **Reprodutibilidade** | Mesmo template = mesma infra, toda vez |
| **Controle de versao** | Templates sao arquivos de texto - use git |
| **Infra como codigo** | Code review, CI/CD, testes automatizados |
| **Gerenciamento declarativo** | Voce diz O QUE quer, nao COMO criar |
| **Operacoes atomicas** | Criar/atualizar/excluir uma stack inteira de uma vez |
| **Reutilizacao entre ambientes** | Mesmo template para dev, staging e prod |

---

## Conceitos Fundamentais

### Template

Arquivo YAML ou JSON que descreve os recursos AWS que voce quer criar.
E o "blueprint" da sua infraestrutura.

### Stack

Conjunto de recursos gerenciados como uma unidade. Voce cria, atualiza e
exclui recursos atraves de operacoes na stack.

### Change Set

Resumo das alteracoes propostas antes de aplica-las em uma stack.
Permite visualizar o impacto de uma mudanca (ex.: substituir um banco
de dados existente) antes de executa-la.

### Recurso (Resource)

Componente AWS modelado no template: bucket S3, instancia EC2, funcao
Lambda, banco RDS, etc. Cada recurso tem um tipo (ex.: `AWS::S3::Bucket`)
e propriedades especificas.

---

## Anatomia de um Template

```
AWSTemplateFormatVersion: "2010-09-09"   # (opcional) versao do formato
Description: "..."                        # (opcional) descricao do template

Parameters:        # (opcional) entrada de valores na criacao da stack
  - NomeDoParametro:
      Type: String
      Description: "..."
      Default: valor

Mappings:          # (opcional) tabelas de consulta chave-valor
  - NomeMapping:
      Chave:
        SubChave: valor

Conditions:        # (opcional) logica condicional para criar recursos
  - NomeCondicao: !Equals [param, valor]

Resources:         # (OBRIGATORIO) recursos AWS a serem criados
  NomeRecurso:
    Type: AWS:: Servico::Tipo
    Properties:
      Propriedade: valor

Outputs:           # (opcional) valores de retorno apos criar a stack
  - NomeSaida:
      Description: "..."
      Value: !Ref NomeRecurso
```

### Secoes detalhadas

| Secao | Obrigatoria? | Finalidade |
|-------|:---:|-----------|
| `AWSTemplateFormatVersion` | Nao | Versao do formato de template |
| `Description` | Nao | Descricao textual do template |
| `Parameters` | Nao | Variaveis de entrada para customizar o template |
| `Mappings` | Nao | Tabelas de consulta (ex.: regiao -> config) |
| `Conditions` | Nao | Logica booleana para criar recursos condicionalmente |
| `Transform` | Nao | Para uso com macros (AWS SAM, etc.) |
| `Resources` | **Sim** | Os recursos AWS que serao criados |
| `Outputs` | Nao | Valores exportados apos a criacao da stack |

---

## Funcoes Intrinsecas (Intrinsic Functions)

O CloudFormation oferece funcoes especiais que operam dentro do template:

| Funcao | Sintaxe | Uso |
|--------|---------|-----|
| `!Ref` | `!Ref NomeRecurso` | Referencia outro recurso ou parametro |
| `!Sub` | `!Sub "prefixo-${Var}"` | Interpolacao de strings |
| `!GetAtt` | `!GetAtt Recurso.Atributo` | Obtem atributo de retorno de um recurso |
| `!Join` | `!Join [delim, [valores]]` | Concatena lista com delimitador |
| `!Equals` | `!Equals [a, b]` | Compara dois valores |
| `!If` | `!If [cond, sim, nao]` | Condicional ternario |
| `!Not` | `!Not [cond]` | Negacao logica |
| `!And` | `!And [a, b]` | E logico |
| `!Or` | `!Or [a, b]` | Ou logico |
| `!FindInMap` | `!FindInMap [chave, mapping, subchave]` | Consulta em tabela Mapping |
| `!Condition` | `!Condition NomeCond` | Referencia uma condicao definida |
| `!Select` | `!Select [indice, lista]` | Seleciona item de uma lista |
| `!Split` | `!Split [delim, string]` | Divide string em lista |

---

## Estados de uma Stack

Uma stack passa por estes estados durante seu ciclo de vida:

| Estado | Significado |
|--------|-------------|
| `CREATE_IN_PROGRESS` | A stack esta sendo criada |
| `CREATE_COMPLETE` | Stack criada com sucesso |
| `CREATE_FAILED` | Falha na criacao (recursos nao provisionados) |
| `ROLLBACK_IN_PROGRESS` | Recursos sendo removidos apos falha |
| `ROLLBACK_COMPLETE` | Rollback concluido (sem recursos ativos) |
| `UPDATE_IN_PROGRESS` | Stack sendo atualizada |
| `UPDATE_COMPLETE` | Atualizacao concluida com sucesso |
| `UPDATE_FAILED` | Falha na atualizacao |
| `UPDATE_ROLLBACK_IN_PROGRESS` | Revertendo alteracoes |
| `UPDATE_ROLLBACK_COMPLETE` | Rollback concluido (recursos no estado anterior) |
| `DELETE_IN_PROGRESS` | Stack sendo excluida |
| `DELETE_COMPLETE` | Stack excluida |
| `DELETE_FAILED` | Falha ao excluir (recurso pode ter ficado orfao) |

---

## Padroes de Projeto

### 1. Template Unico com Parametros

Um template que recebe parametros para se adaptar a diferentes ambientes.
Ideal para: aplicacoes que sao implantadas em dev, staging e prod.

### 2. Stack Pai-Filho (Nested Stacks)

A stack principal (pai) chama templates menores (filhos) via recurso
`AWS::CloudFormation::Stack`. Cada filho e responsavel por uma camada
( rede, aplicacao, banco ).

### 3. Cross-Stack References

Uma stack exporta valores via secao `Outputs` com `Export`, e outra
stack importa via funcao `!ImportValue`. Ideal para separar responsabilidades
(rede vs aplicacao) mantendo o acoplamento via contrato.

### 4. StackSets (Multi-Conta / Multi-Regiao)

Implanta o mesmo template em varias contas ou regioes simultaneamente.
Garante consistencia em ambientes distribuidos geograficamente.

---

## Templates do Repositorio

| # | Template | O que demonstra | Complexidade |
|:--|:---------|:----------------|:------------:|
| [01](./templates/01-recurso-basico.yaml) | **S3 Bucket com Versionamento** | `Parameters`, `Mappings`, `Conditions`, `Resources`, `Outputs`, export cross-stack | ★☆☆☆☆ |
| [02](./templates/02-rede-infra.yaml) | **VPC, Sub-redes e Security Groups** | Infraestrutura de rede, `Conditions` compostas, NAT Gateway, Bastion Host | ★★☆☆☆ |
| [03](./templates/03-integracao.yaml) | **SQS + Lambda + S3 Eventos** | Integracao orientada a eventos, permissoes minimas (least privilege), `AWS::IAM::Role` | ★★★☆☆ |
| [04](./templates/04-resiliencia.yaml) | **EC2 com Auto-Recovery e Backup** | `AutoRecovery`, snapshots, alarmes CloudWatch, `StackPolicy` para protecao de recursos | ★★★★☆ |
| [05](./templates/05-multilayer.yaml) | **ALB + ECS Fargate + RDS + Redis + CDN** | Aplicacao multicamadas completa, secrets management, health checks, deploy policy | ★★★★★ |

---

## Como Implantar

### Pre-requisitos

- AWS CLI instalada e configurada (`aws configure`)
- Permissoes IAM para criar os recursos descritos no template
- (Opcional) Conhecimento basico de YAML

### Validar o Template

```bash
aws cloudformation validate-template \
  --template-body file://templates/01-recurso-basico.yaml
```

### Criar a Stack

```bash
aws cloudformation create-stack \
  --stack-name meu-bucket-lab \
  --template-body file://templates/01-recurso-basico.yaml \
  --parameters ParameterKey=BucketName,ParameterValue=meu-bucket-unico \
                 ParameterKey=Environment,ParameterValue=dev
```

### Atualizar a Stack

```bash
aws cloudformation update-stack \
  --stack-name meu-bucket-lab \
  --template-body file://templates/01-recurso-basico.yaml \
  --parameters ParameterKey=Environment,ParameterValue=staging
```

### Excluir a Stack

```bash
aws cloudformation delete-stack \
  --stack-name meu-bucket-lab
```

### Comandos uteis

```bash
# Listar stacks
aws cloudformation list-stacks

# Descrever recursos de uma stack
aws cloudformation describe-stack-resources \
  --stack-name meu-bucket-lab

# Visualizar mudancas antes de aplicar
aws cloudformation create-change-set \
  --stack-name meu-bucket-lab \
  --template-body file://templates/01-recurso-basico.yaml

# Obter saidas de uma stack
aws cloudformation get-stack-outputs \
  --stack-name meu-bucket-lab
```

### Nota sobre IAM e Capacidades

Se seu template cria recursos de IAM (papeis, politicas), use a flag:

```bash
aws cloudformation create-stack \
  --stack-name minha-stack \
  --template-body file://template.yaml \
  --capabilities CAPABILITY_NAMED_IAM
```

---

## Boas Praticas

### Estrutura e Organizacao

1. **Use YAML em vez de JSON** — suporta comentarios, e mais legivel e
   diferecas de indentacao sao visiveis rapidamente.

2. **Modularize seus templates** — separe rede, aplicacao e dados em
   templates diferentes e use referencias cruzadas.

3. **Use nomes descritivos** — `WebServerInstance` e mais claro que
   `Instance01`.

4. **Taggei seus recursos** — adicione metadados (ambiente, custo,
   responsavel) para facilitar rastreamento e relatorios.

### Parametros e Valores

5. **Sempre use tipos AWS-specific** para parametros (`AWS::EC2::Image::Id`,
   `AWS::Region`) — eles ativam validacao automatica.

6. **Defina constraints** em parametros: `AllowedValues`, `MinLength`,
   `MaxLength`, `MinValue`, `MaxValue`.

7. **Nao coloque credenciais no template** — use AWS Secrets Manager
   ou AWS Systems Manager Parameter Store com referencias dinamicas.

### Recursos

8. **Gerencie TODOS os recursos via CloudFormation** — nunca faca
   alteracoes manuais em recursos gerenciados por uma stack.

9. **Use Stack Policies** para proteger recursos criticos contra
   exclusao ou substituicao acidental.

10. **Gere Change Sets antes de atualizar** stacks em producao para
    visualizar o impacto das mudancas.

11. **Use pseudo-parameters** (`AWS::Region`, `AWS::StackName`,
    `AWS::AccountId`) para tornar templates portateis entre regioes.

### Validacao e CI

12. **Valide o template antes de implantar**:
    ```bash
    aws cloudformation validate-template --template-body file://template.yaml
    ```

13. **Considere usar cfn-guard** para politicas de compliance:
    ```bash
    cfn-guard validate --template template.yaml --rules regras.yaml
    ```

14. **Integre a validacao no CI/CD** — fail fast antes de chegar ao
    ambiente produtivo.

---

## Resolucao de Problemas Comuns

### "X doesnt support updates"

Alguns recursos (ex.: `AWS::S3::Bucket` com alteracao de nome) precisam
ser recriados. O Change Set mostra isso antes.

### CREATE_FAILED sem mensagem clara

- Verifique permissoes IAM da conta.
- Verifique cotas da regiao (maximo de buckets, instancias, etc.).
- Use `aws cloudformation describe-stack-events --stack-name NOME`

### Rollback nao limpa recursos completamente

Recursos que falham ao excluir durante o rollback podem ficar orfaos.
Exclua-os manualmente e depois exclua a stack com `--force`.

### Erro "No reports of progress received"

O tempo limite padrao (timeout) foi atingido. Aumente o timeout com
o parametro `--timeout-minutes` no comando create-stack.

---

## Recursos Utilizados

- **AWS CloudFormation** — motor de IaC da AWS
- **YAML** — formato de serializacao legivel
- **AWS CLI** — interface de linha de comando
- **Git / GitHub** — controle de versao e publicacao
- **Markdown** — documentacao do repositorio

---

## Referencias

- [Documentacao Oficial AWS CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)
- [Melhores Praticas CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/best-practices.html)
- [Guia do Usuario CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/)
- [Referencia de Tipos e Propriedades](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-template-resource-type-ref.html)
- [AWS CLI Command Reference - CloudFormation](https://docs.aws.amazon.com/cli/latest/reference/cloudformation)
- [Guia de Markdown no GitHub](https://docs.github.com/pt/get-started/writing-on-github)
- [GitHub: Utkarshlearner/learn-cloudformation](https://github.com/Utkarshlearner/learn-cloudformation)

---

## Autora

### Ever Ferreira

[![GitHub](https://img.shields.io/badge/GitHub-everferreira-333?logo=github)](https://github.com/everferreira)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-evermaria-0077B5?logo=linkedin)](https://linkedin.com/in/evermaria)

Instrutora Senior de Tecnologia na Ctrl+Play, especialista em Cloud Computing,
Inteligencia Artificial Generativa e Automacao de Infraestrutura. Apaixonada
por transformar conceitos complexos em aprendizado pratico e acessivel.

**Skills:** Python, AWS, Azure, IaC, Linux, Docker, Git, IA Generativa,
Automacao de Processos.

---

[![DIO](https://img.shields.io/badge/DIO-Digital_Innovation_One-0cf)](https://web.dio.me)

> Este repositorio foi criado como parte do laboratorio pratico de
> **Infraestrutura Automatica com AWS CloudFormation** da Digital Innovation One.
> Os templates sao exemplos educacionais e podem exigir adaptacoes para
> uso em producao.

---

⌨️ com 💜 por Ever Ferreira
