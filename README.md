
# Codex MCP Example

> Explore o poder do Model Context Protocol (MCP) integrando
> o OpenAI Codex às ferramentas oficiais da AWS e da HashiCorp.

Este laboratório demonstra como ampliar as capacidades do Codex
por meio de servidores MCP, permitindo consultar documentação,
descobrir recursos e interagir com serviços externos utilizando
linguagem natural.

![MCP](https://img.shields.io/badge/Protocol-MCP-blue)
![AWS](https://img.shields.io/badge/AWS-MCP-FF9900)
![Terraform](https://img.shields.io/badge/Terraform-MCP-844FBA)
![Docker](https://img.shields.io/badge/Docker-2496ED)
![Codex](https://img.shields.io/badge/OpenAI-Codex-black)

## O que é MCP?

O Model Context Protocol (MCP) é um protocolo aberto que permite
conectar agentes de inteligência artificial a ferramentas,
serviços e fontes de dados externas.

Com o MCP, o Codex deixa de depender exclusivamente do
conhecimento do modelo e passa a utilizar ferramentas externas
para obter informações e executar operações.

Neste laboratório, utilizaremos dois servidores:

- **AWS MCP Server:** consultas à documentação, serviços e recursos da AWS.
- **Terraform MCP Server:** consultas a providers, recursos e módulos do Terraform Registry.

## Arquitetura

```mermaid
flowchart LR
    USER["Usuário"] --> CODEX["OpenAI Codex"]

    CODEX <-->|MCP| AWS["AWS MCP Server"]
    CODEX <-->|MCP| TF["Terraform MCP Server"]

    AWS <--> CLOUD["AWS Cloud"]
    TF <--> REGISTRY["Terraform Registry"]
```

## Pré-requisitos

- [OpenAI Codex CLI](https://developers.openai.com/codex/cli)
- [AWS CLI](https://aws.amazon.com/cli/)
- [Docker](https://www.docker.com/)
- [UV / UVX](https://docs.astral.sh/uv/)
- [Git](https://git-scm.com/)
- Conta AWS com perfil configurado e permissões apropriadas.

Não é necessário instalar o Terraform CLI ou provisionar
qualquer infraestrutura.

## Estrutura do projeto

```text
codex-mcp-example/
├── .codex/
│   └── config.toml
├── .env.example
├── .gitignore
├── AGENTS.md
└── README.md
```

## Configuração dos MCPs

Os servidores MCP são definidos no arquivo `.codex/config.toml`.

```toml
# ==========================================
# Terraform MCP Server
# ==========================================

[mcp_servers.terraform]
command = "docker"

args = [
    "run",
    "-i",
    "--rm",
    "hashicorp/terraform-mcp-server:latest",
    "--toolsets=registry"
]

startup_timeout_sec = 120
tool_timeout_sec = 120

# ==========================================
# AWS MCP Server
# ==========================================

[mcp_servers.aws]
command = "uvx"

args = [
    "mcp-proxy-for-aws-cli@latest",
    "https://aws-mcp.us-east-1.api.aws/mcp"
]

env_vars = [
    "AWS_PROFILE",
    "AWS_REGION",
    "AWS_DEFAULT_REGION"
]

startup_timeout_sec = 120
tool_timeout_sec = 120
enabled = true
```

O Terraform MCP é executado localmente via Docker, enquanto
o AWS MCP utiliza um proxy local para acessar o servidor
remoto da AWS.

## Getting Started

### 1. Configure o ambiente

Após clonar o repositório, execute:

```bash
cd codex-mcp-example
cp .env.example .env
```

Configure o arquivo `.env` com seu perfil AWS:

```dotenv
AWS_PROFILE=default
AWS_REGION=us-east-1
AWS_DEFAULT_REGION="${AWS_REGION}"
```

### 2. Carregue as variáveis de ambiente

```bash
set -a
source .env
set +a
```

### 3. Valide a autenticação AWS

Caso utilize AWS IAM Identity Center (SSO):

```bash
aws sso login --profile "$AWS_PROFILE"
```

Verifique sua identidade:

```bash
aws sts get-caller-identity
```

### 4. Inicie o Codex

Certifique-se de que o Docker esteja em execução:

```bash
docker info
```

No mesmo terminal em que carregou as variáveis, execute:

```bash
codex
```

Marque o projeto como confiável, caso seja solicitado.

Dentro do Codex, execute:

```text
/mcp
```

Os servidores `aws` e `terraform` deverão estar disponíveis.

## Explore os MCPs na prática

Agora começa a parte mais interessante: interagir com os
servidores MCP utilizando linguagem natural.

Experimente os prompts abaixo diretamente no Codex.

### Teste 01 — Descobrindo os MCPs

```text
Quais servidores MCP estão disponíveis nesta sessão?

Identifique suas ferramentas, explique suas finalidades
e apresente exemplos de utilização.
```

### Teste 02 — Explorando sua conta AWS

```text
Utilize o AWS MCP Server para realizar um inventário
dos meus recursos AWS.

Identifique instâncias EC2, buckets S3 e funções Lambda
na região configurada.

Apresente os resultados em uma tabela, sem modificar
nenhum recurso.
```

### Teste 03 — Auditoria de segurança AWS

```text
Utilize o AWS MCP Server para analisar as configurações
de segurança dos meus buckets S3.

Verifique bloqueio de acesso público, criptografia
e versionamento.

Identifique possíveis riscos e apresente recomendações,
sem realizar alterações.
```

### Teste 04 — Explorando o Terraform Registry

```text
Utilize o Terraform MCP Server para pesquisar os providers
oficiais da AWS, Azure e Google Cloud.

Apresente suas versões estáveis mais recentes,
principais funcionalidades e links oficiais.
```

### Teste 05 — Descobrindo recursos Terraform

```text
Utilize o Terraform MCP Server para consultar os recursos
necessários para configurar uma rede VPC na AWS.

Explique a finalidade de cada recurso e como eles
se relacionam.
```

### Teste 06 — Pesquisando módulos Terraform

```text
Utilize o Terraform MCP Server para pesquisar módulos
públicos relacionados ao Amazon EKS.

Compare suas funcionalidades, versões disponíveis
e principais requisitos.
```

### Teste 07 — Combinando AWS e Terraform

```text
Utilize o AWS MCP Server para identificar os recursos
S3 existentes na minha conta AWS.

Em seguida, utilize o Terraform MCP Server para identificar
quais recursos Terraform poderiam representar essas
configurações.

Apresente uma tabela relacionando os recursos AWS
aos respectivos recursos Terraform.

Não crie arquivos ou modifique infraestrutura.
```

### Teste 08 — Planejando uma arquitetura

```text
Utilize os servidores MCP da AWS e do Terraform para
propor uma arquitetura de hospedagem de um site estático
utilizando Amazon S3 e CloudFront.

Consulte as recomendações oficiais da AWS e identifique
os recursos Terraform correspondentes.

Apresente um diagrama da arquitetura e explique
as decisões técnicas, sem provisionar recursos.
```

## Como validar os testes?

Durante a execução dos prompts, observe as chamadas
de ferramentas realizadas pelo Codex.

Verifique se:

- [ ] Os servidores MCP foram inicializados.
- [ ] As ferramentas MCP foram descobertas.
- [ ] O AWS MCP consegue consultar informações da AWS.
- [ ] O Terraform MCP consegue consultar o Terraform Registry.
- [ ] O Codex consegue utilizar ambos em uma mesma solicitação.
- [ ] Os resultados são provenientes de chamadas reais aos MCPs.

Uma resposta correta, por si só, não comprova que um MCP
foi utilizado. Observe as chamadas de ferramentas.

## AGENTS.md

O arquivo `AGENTS.md` contém instruções que orientam
o comportamento do Codex durante o laboratório.

Ele define diretrizes de comunicação, utilização dos MCPs,
segurança e validação das consultas.

## Troubleshooting

Caso algum servidor MCP apresente falha:

| Problema | O que verificar |
|----------|-----------------|
| MCP indisponível | Configuração TOML e confiança no projeto |
| Falha no Terraform MCP | Docker, imagem e conectividade |
| Falha no AWS MCP | UVX, autenticação e permissões IAM |
| Variáveis indisponíveis | Carregamento do arquivo `.env` |
| Timeout | Conectividade e inicialização do servidor |
| AccessDenied | Permissões da identidade AWS |

Para consultar os servidores MCP cadastrados:

```bash
codex mcp list
```

## Segurança

Este laboratório tem finalidade exclusivamente educacional.

- Utilize permissões IAM somente de leitura.
- Nunca versione o arquivo `.env`.
- Nunca exponha credenciais AWS.
- Não execute operações de criação, alteração ou exclusão de recursos.
- Revise as chamadas de ferramentas realizadas pelo agente.

O arquivo `AGENTS.md` orienta o agente, mas não substitui
os controles de segurança e permissões da AWS.

## Referências

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [OpenAI Codex MCP](https://developers.openai.com/codex/mcp)
- [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html)
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server)
- [Terraform Registry](https://registry.terraform.io/)

---

**Configure. Conecte. Explore.**

Experimente como o MCP transforma o Codex em um agente
capaz de interagir com ferramentas e serviços externos.
