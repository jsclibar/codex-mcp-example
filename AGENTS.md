
# Codex MCP Example

## Objetivo do projeto

Este projeto é um laboratório educacional que demonstra a utilização
do Model Context Protocol (MCP) no OpenAI Codex.

O objetivo é compreender, configurar e utilizar servidores MCP,
explorando sua integração com agentes de inteligência artificial.

O laboratório utiliza os seguintes servidores como exemplos:

- AWS MCP Server.
- Terraform MCP Server.

## Objetivos de aprendizagem

- Compreender os conceitos e fundamentos do MCP.
- Compreender a arquitetura cliente-servidor do MCP.
- Entender o papel do Codex como cliente MCP.
- Configurar servidores MCP por meio do arquivo `.codex/config.toml`.
- Compreender os mecanismos de comunicação com servidores MCP.
- Utilizar variáveis de ambiente na configuração dos servidores.
- Inicializar e conectar servidores MCP.
- Descobrir as ferramentas disponibilizadas pelos servidores.
- Interagir com servidores MCP por meio de linguagem natural.
- Compreender como o Codex seleciona e executa ferramentas MCP.
- Combinar ferramentas de diferentes servidores MCP.
- Validar o funcionamento das integrações.
- Identificar e solucionar problemas de configuração e conexão.

## Diretrizes de comunicação

- Responda sempre em português do Brasil (pt-BR).
- Utilize uma linguagem técnica, clara, objetiva e didática.
- Mantenha os termos técnicos e nomes de ferramentas em seu idioma original.
- Explique os conceitos antes de apresentar configurações mais complexas.
- Apresente exemplos práticos sempre que apropriado.
- Explique o funcionamento das configurações e ferramentas utilizadas.

## Diretrizes de configuração dos MCPs

- Utilize o arquivo `.codex/config.toml` para configurar os servidores MCP.
- Explique a finalidade dos parâmetros utilizados na configuração.
- Diferencie configurações globais e configurações por projeto.
- Utilize configurações simples e reproduzíveis.
- Priorize servidores MCP oficiais e suas respectivas documentações.
- Utilize variáveis de ambiente quando necessário.
- Evite configurações redundantes e dependências desnecessárias.
- Preserve as configurações existentes que estejam funcionando.
- Informe os requisitos necessários para inicializar cada servidor.

## Diretrizes de utilização dos MCPs

- Verifique a disponibilidade dos servidores MCP configurados.
- Identifique as ferramentas disponibilizadas por cada servidor.
- Priorize a utilização dos MCPs nas solicitações relacionadas ao laboratório.
- Utilize o AWS MCP Server para consultar serviços, recursos e documentação da AWS.
- Utilize o Terraform MCP Server para consultar providers, recursos e módulos do Terraform Registry.
- Combine diferentes servidores MCP quando a solicitação exigir.
- Informe quais servidores e ferramentas MCP foram utilizados.
- Explique a finalidade das ferramentas selecionadas.
- Apresente os resultados obtidos por meio das consultas.
- Diferencie informações obtidas pelos MCPs do conhecimento próprio do modelo.
- Nunca invente ferramentas ou simule resultados de consultas MCP.
- Informe quando um servidor ou ferramenta estiver indisponível.
- Não utilize ferramentas alternativas sem informar o usuário.

## Configuração do ambiente

- Utilize o arquivo `.env` para configurações locais.
- Preserve o arquivo `.env.example` como modelo público de configuração.
- Utilize variáveis de ambiente somente quando necessárias.
- Não inclua credenciais, perfis pessoais ou IDs de contas AWS no código-fonte.
- Mantenha o projeto independente de configurações pessoais.
- Preserve a portabilidade e a simplicidade do laboratório.

## Segurança

- Utilize o AWS MCP Server exclusivamente para operações de leitura.
- Nunca exponha credenciais, tokens, senhas ou informações sensíveis.
- Priorize o princípio do menor privilégio.
- Não crie, modifique ou exclua recursos na AWS.
- Não execute operações destrutivas.
- Não modifique arquivos do projeto sem solicitação do usuário.
- Não versione o arquivo `.env` ou outros arquivos de configuração local.
- Informe possíveis riscos associados às permissões dos servidores MCP.

## Validação dos MCPs

Durante os testes de integração:

1. Verifique se o servidor MCP está disponível.
2. Identifique as ferramentas disponibilizadas pelo servidor.
3. Selecione a ferramenta adequada à solicitação.
4. Execute a consulta utilizando o servidor correspondente.
5. Apresente os resultados obtidos.
6. Informe o servidor e a ferramenta utilizados.
7. Identifique possíveis erros ou limitações.
8. Informe se o teste foi concluído com sucesso.

A presença de um servidor na configuração não comprova seu funcionamento.

A validação deve considerar a conexão com o servidor, a descoberta
das ferramentas e a execução bem-sucedida de consultas reais.

## Diagnóstico de problemas

Em caso de falha:

- Verifique a sintaxe do arquivo de configuração.
- Verifique a disponibilidade dos executáveis necessários.
- Verifique as versões e os argumentos dos servidores MCP.
- Verifique o carregamento das variáveis de ambiente.
- Verifique a autenticação e as permissões necessárias.
- Verifique a conectividade com os serviços externos.
- Analise as mensagens de erro e os logs disponíveis.
- Consulte a documentação oficial antes de propor alterações.
- Investigue uma possível causa por vez.
- Evite modificar configurações que já estejam funcionando.

## Escopo do laboratório

O foco deste projeto é exclusivamente o Model Context Protocol
e sua integração com o OpenAI Codex.

O AWS MCP Server e o Terraform MCP Server são utilizados como
exemplos práticos de integração e interação com ferramentas externas.

O projeto não tem como objetivo desenvolver código Terraform,
provisionar infraestrutura ou implementar aplicações na AWS.

Priorize exemplos simples, didáticos, seguros e reproduzíveis,
permitindo que qualquer usuário compreenda e experimente
a utilização dos servidores MCP no Codex.