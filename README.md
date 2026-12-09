
# Codex MCP Example

> Configure, conecte e explore servidores MCP no OpenAI Codex.

![MCP](https://img.shields.io/badge/Protocol-MCP-blue)
![Codex](https://img.shields.io/badge/OpenAI-Codex-black)
![AWS](https://img.shields.io/badge/AWS-MCP-FF9900)
![Terraform](https://img.shields.io/badge/Terraform-MCP-844FBA)
![License](https://img.shields.io/badge/License-MIT-green)

Laboratório prático que demonstra como integrar o OpenAI Codex
aos servidores MCP oficiais da AWS e da HashiCorp.

## O que é MCP?

O Model Context Protocol (MCP) é um protocolo aberto que permite
conectar agentes de inteligência artificial a ferramentas,
serviços e fontes de dados externas.

Neste laboratório, utilizaremos dois servidores:

- **AWS MCP Server:** consulta de serviços, recursos e documentação da AWS.
- **Terraform MCP Server:** consulta de providers, recursos e módulos do Terraform Registry.

## Arquitetura

```mermaid
flowchart TD
    USER["Desenvolvedor"] --> CODEX["OpenAI Codex"]
    CODEX <-->|MCP| AWS["AWS MCP Proxy - UVX"]
    CODEX <-->|MCP| TF["Terraform MCP Server - Docker"]
    AWS <--> SERVER["AWS MCP Server"]
    TF <--> REGISTRY["Terraform Registry"]

    style CODEX fill:#059669,color:#fff
    style AWS fill:#FF9900,color:#fff
    style SERVER fill:#FF9900,color:#fff
    style TF fill:#844FBA,color:#fff
    style REGISTRY fill:#844FBA,color:#fff
```

## Pré-requisitos

- [OpenAI Codex CLI](https://developers.openai.com/codex/cli)
- [AWS CLI](https://aws.amazon.com/cli/)
- [Docker](https://www.docker.com/)
- [UV / UVX](https://docs.astral.sh/uv/)
- [Git](https://git-scm.com/)
- Conta AWS com perfil configurado e permissões de leitura e acesso ao MCP.

Não é necessário instalar o Terraform CLI ou provisionar infraestrutura.

## Getting Started

### 1. Clone o repositório

```bash
git clone https://github.com/jsclibar/codex-mcp-example.git
cd codex-mcp-example
```

### 2. Configure os servidores MCP

Os servidores já estão configurados no arquivo `.codex/config.toml`.

```toml
# Terraform MCP Server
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

# AWS MCP Server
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
o AWS MCP utiliza um proxy local executado pelo UVX para acessar
o servidor remoto da AWS.

A configuração é específica do projeto. Para configurações globais,
utilize `~/.codex/config.toml`.

### 3. Configure as variáveis de ambiente

```bash
cp .env.example .env
```

Edite o arquivo `.env` com seu perfil e região AWS:

```dotenv
AWS_PROFILE=default
AWS_REGION=us-east-1
AWS_DEFAULT_REGION="${AWS_REGION}"
```

Carregue e exporte as variáveis:

```bash
set -a
source .env
set +a
```

Esses comandos permitem que o Codex e os processos MCP recebam
as variáveis de ambiente do terminal.

O Terraform MCP não necessita de autenticação para consultar
o Terraform Registry público.

### 4. Valide a autenticação AWS

Caso utilize AWS IAM Identity Center (SSO):

```bash
aws sso login --profile "$AWS_PROFILE"
```

Verifique sua identidade:

```bash
aws sts get-caller-identity
```

### 5. Inicie o Codex

Com o Docker em execução, inicie o Codex no mesmo terminal:

```bash
codex
```

Marque o projeto como confiável, caso seja solicitado.

Dentro do Codex, execute:

```text
/mcp
```

Verifique se os servidores `aws` e `terraform` estão disponíveis.

## Orientando o Codex com AGENTS.md

O arquivo `AGENTS.md` contém instruções que o Codex utiliza
automaticamente no contexto do projeto.

Neste laboratório, ele orienta o agente a utilizar os MCPs,
identificar as ferramentas acionadas, apresentar resultados reais
e realizar exclusivamente operações de leitura na AWS.

- `.codex/config.toml`: configura os servidores MCP.
- `AGENTS.md`: orienta o comportamento do agente.
- `.env`: fornece as configurações locais do ambiente.

## Testando os MCPs

Execute os prompts abaixo diretamente no Codex e observe
as chamadas de ferramentas realizadas pelo agente.

### Teste 01 — Descoberta de ferramentas

```text
Identifique os servidores MCP disponíveis nesta sessão,
liste suas ferramentas e explique suas principais finalidades.
```

### Teste 02 — Inventário AWS

```text
Utilize o AWS MCP Server para identificar minhas instâncias EC2,
buckets S3 e funções Lambda.

Apresente um inventário organizado por serviço,
sem modificar nenhum recurso.
```

### Teste 03 — Segurança AWS

```text
Utilize o AWS MCP Server para analisar a segurança
dos meus buckets S3.

Verifique acesso público, criptografia e versionamento.
Apresente os riscos identificados e possíveis recomendações,
sem realizar alterações.
```

### Teste 04 — Explorando providers Terraform

```text
Utilize o Terraform MCP Server para consultar os providers
oficiais da AWS, Azure e Google Cloud.

Apresente suas versões estáveis mais recentes
e os respectivos links para a documentação.
```

### Teste 05 — Explorando módulos Terraform

```text
Utilize o Terraform MCP Server para pesquisar módulos
relacionados ao Amazon EKS no Terraform Registry.

Compare suas funcionalidades, versões e requisitos.
```

### Teste 06 — AWS + Terraform: infraestrutura existente

```text
Utilize o AWS MCP Server para identificar os buckets S3
existentes na minha conta AWS.

Utilize o Terraform MCP Server para identificar quais
recursos Terraform representam essas configurações.

Apresente uma tabela relacionando os recursos AWS
aos respectivos recursos Terraform.
```

### Teste 07 — AWS + Terraform: arquitetura de soluções

```text
Utilize os MCPs da AWS e do Terraform para propor
uma arquitetura de hospedagem de um site estático
com Amazon S3 e CloudFront.

Consulte as boas práticas da AWS e os recursos
disponíveis no Terraform Registry.

Apresente um diagrama e explique as decisões técnicas,
sem criar arquivos ou provisionar infraestrutura.
```

## Validando os resultados

Uma resposta correta não comprova, por si só, que um MCP
foi utilizado. Observe as chamadas de ferramentas no Codex.

- [ ] Servidores MCP conectados.
- [ ] Ferramentas MCP descobertas.
- [ ] Consultas AWS realizadas.
- [ ] Consultas ao Terraform Registry realizadas.
- [ ] Utilização dos dois MCPs em uma mesma solicitação.

## Troubleshooting

| Problema | Verifique |
|----------|-----------|
| MCP indisponível | Configuração TOML e confiança no projeto. |
| Terraform MCP falhou | Docker e imagem do servidor. |
| AWS MCP falhou | UVX, autenticação e permissões IAM. |
| Variáveis indisponíveis | Exportação das variáveis do `.env`. |
| Timeout | Conectividade e inicialização dos servidores. |

Após alterar as configurações, reinicie o Codex.

## Segurança

Utilize permissões IAM restritas, nunca versione o arquivo `.env`
e não realize operações de criação, alteração ou exclusão de recursos.

O `AGENTS.md` orienta o agente, mas não substitui os controles
de segurança da AWS.

## Referências

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [OpenAI Codex MCP](https://developers.openai.com/codex/mcp)
- [AWS MCP Server](https://docs.aws.amazon.com/agent-toolkit/latest/userguide/getting-started-aws-mcp-server.html)
- [Terraform MCP Server](https://github.com/hashicorp/terraform-mcp-server)
- [Terraform Registry](https://registry.terraform.io/)

## Licença

Distribuído sob a licença [MIT](LICENSE).

---

**Configure. Conecte. Explore.**
