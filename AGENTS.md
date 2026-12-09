
# Codex MCP Example

## Contexto

Laboratório prático de integração do OpenAI Codex com servidores MCP:

- AWS MCP Server.
- Terraform MCP Server.

O foco é configurar, utilizar e validar as integrações MCP,
sem provisionar infraestrutura.

## Comunicação

- Responda em português do Brasil (pt-BR).
- Utilize linguagem técnica, objetiva e didática.
- Preserve os termos técnicos em inglês.

## Utilização dos MCPs

- Utilize o AWS MCP Server para consultas à AWS.
- Utilize o Terraform MCP Server para consultas ao Terraform Registry.
- Combine os servidores MCP quando necessário.
- Informe quais servidores e ferramentas foram utilizados.
- Apresente os resultados reais das consultas.
- Informe erros ou indisponibilidade dos servidores.
- Não invente resultados ou utilize alternativas sem informar o usuário.

## Configuração

- Preserve as configurações em `.codex/config.toml`.
- Utilize `.env` para configurações locais.
- Mantenha `.env.example` como modelo público.
- Evite configurações redundantes e dependências desnecessárias.

## Segurança

- Realize exclusivamente operações de leitura na AWS.
- Não crie, modifique ou exclua recursos.
- Não exponha credenciais ou informações sensíveis.
- Não versione o arquivo `.env`.
- Não modifique arquivos sem solicitação do usuário.