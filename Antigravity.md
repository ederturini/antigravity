# Antigravity n8n Workflow Architect 🚀

Este projeto tem como objetivo a criação e otimização de fluxos de trabalho (workflows) de alta qualidade no **n8n**, utilizando ferramentas avançadas de IA e automação.

## 🛠️ Ferramentas e Recursos

Para este projeto, utilizaremos as seguintes ferramentas (acesso será configurado em breve):

- **n8n MCP Server**: [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp)
  - Fornece ferramentas para buscar nós, templates, validar configurações e gerenciar workflows diretamente pela interface do Antigravity/Claude.
- **n8n Skills**: [czlonkowski/n8n-skills](https://github.com/czlonkowski/n8n-skills)
  - Um conjunto de instruções e conhecimentos especializados para garantir que os fluxos sigam as melhores práticas e padrões de arquitetura.

## 🧠 Instruções de Diretrizes (AGENTS.md)

Para obter os melhores resultados, eu (Antigravity) seguirei estes princípios fundamentais ao construir seus workflows:

### 1. Descoberta por Templates Primeiro
Sempre verificarei os mais de 2.700 templates disponíveis antes de construir algo do zero. Isso economiza tempo e garante o uso de padrões testados.

### 2. Execução Paralela e Eficiente
Executarei ferramentas de busca e validação em paralelo sempre que possível para acelerar o processo de design.

### 3. Validação em Múltiplos Níveis
Seguirei o padrão: `validate_node(minimal)` → `validate_node(full)` → `validate_workflow`. Todos os erros serão corrigidos antes da proposta final.

### 4. Nunca Confiar em Padrões (Defaults)
Valores padrão são a causa #1 de falhas em tempo de execução. Configurarei explicitamente todos os parâmetros que controlam o comportamento dos nós.

### 5. Atribuição de Créditos
Sempre que usar um template, incluirei a atribuição ao autor original: "Baseado no template de **[nome]**. Veja em: [url]".

## 📚 Especialidades (Skills)

Estou preparado para aplicar conhecimentos específicos em:
1. **Sintaxe de Expressões n8n**: Uso correto de `{{ $json.body }}` e variáveis de ambiente.
2. **Padrões de Workflow**: Webhooks, processamento de API HTTP, bancos de dados, fluxos de IA e agendamentos.
3. **Configuração de Nós**: Regras de dependência de propriedades e conexões de IA (LangChain/Agentes).
4. **Código JavaScript/Python**: Escrita de scripts eficientes dentro de nós de código, respeitando as limitações do n8n.

## 🚀 Próximos Passos

1. **Configuração do MCP**: Assim que o acesso for concedido, configuraremos o `mcp_config.json`.
2. **Definição de Fluxo**: Você pode me descrever o que deseja automatizar e eu começarei a fase de descoberta de templates e nós.
3. **Validação e Implementação**: Construiremos o workflow passo a passo, validando cada nó.

---
*Este arquivo serve como guia mestre para a colaboração entre o Usuário e o Antigravity no ecossistema n8n.*
