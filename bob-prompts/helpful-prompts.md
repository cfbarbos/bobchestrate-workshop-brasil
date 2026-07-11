# Prompts Úteis do Bob para o Desenvolvimento com watsonx Orchestrate

<p align="center">
  <img src="../bobchestrate_helpful_prompts.png" alt="Bobchestrate - Prompts Úteis" width="700">
</p>

Este guia contém prompts úteis para ajudá-lo a trabalhar com o Bob ao longo do workshop e além dele.

## Desenvolvimento Geral de Agentes

### Entendendo Conceitos
```
Bob, explain what watsonx Orchestrate agents are and how they differ from regular chatbots
```

```
Bob, what are the key components of a watsonx Orchestrate agent?
```

```
Bob, explain the difference between native, external, and assistant agents
```

### Primeiros Passos
```
Bob, help me set up my watsonx Orchestrate development environment
```

```
Bob, show me how to verify my watsonx Orchestrate connection is working
```

```
Bob, what's the basic structure of an agent YAML file?
```

## Criando Agentes

### Criação Básica de Agentes
```
Bob, create a YAML file for a customer service agent that can help with orders and refunds
```

```
Bob, create an agent that acts as a Python programming tutor
```

```
Bob, build an agent specification for a travel booking assistant
```

### Melhorando Instruções de Agentes
```
Bob, review these agent instructions and suggest improvements: [paste instructions]
```

```
Bob, make these agent instructions more specific and actionable: [paste instructions]
```

```
Bob, add error handling guidance to these agent instructions: [paste instructions]
```

### Configuração de Agentes
```
Bob, explain what the 'hide_reasoning' configuration option does
```

```
Bob, help me choose the right LLM model for my agent
```

```
Bob, what's the difference between agent styles (default, react, planner)?
```

## Construindo Ferramentas

### Criação de Ferramentas
```
Bob, create a Python tool that checks order status given an order ID
```

```
Bob, build a tool that validates email addresses and returns detailed feedback
```

```
Bob, create a tool that calls the OpenWeather API to get current weather
```

### Melhoria de Ferramentas
```
Bob, add input validation to this tool: [paste tool code]
```

```
Bob, improve the error handling in this tool: [paste tool code]
```

```
Bob, add type hints and better documentation to this tool: [paste tool code]
```

### Depuração de Ferramentas
```
Bob, why isn't my agent calling this tool? Here's the agent YAML and tool code: [paste both]
```

```
Bob, this tool is returning an error. Can you help debug it? [paste error and code]
```

```
Bob, review this tool for potential issues: [paste tool code]
```

## Trabalhando com Bases de Conhecimento

### Configuração da Base de Conhecimento
```
Bob, create a knowledge base YAML file for FAQ documents
```

```
Bob, help me structure my knowledge base for best retrieval performance
```

```
Bob, explain how to connect a knowledge base to my agent
```

### Otimização da Base de Conhecimento
```
Bob, how should I format my documents for optimal knowledge base performance?
```

```
Bob, what's the best way to organize multiple knowledge bases?
```

## Colaboração entre Agentes

### Criando Agentes Colaboradores
```
Bob, create a specialized escalation agent that handles complex customer issues
```

```
Bob, build a technical support agent that can collaborate with a billing agent
```

```
Bob, design an agent hierarchy for a customer service system
```

### Roteamento e Delegação
```
Bob, improve the routing logic in these agent instructions: [paste instructions]
```

```
Bob, help me decide when my agent should delegate to a collaborator
```

## Testes e Depuração

### Geração de Casos de Teste
```
Bob, generate test cases for this customer support agent
```

```
Bob, create a test script that validates my order status tool
```

```
Bob, write test scenarios that cover edge cases for my refund tool
```

### Depuração
```
Bob, my agent isn't responding correctly. Here's the conversation: [paste conversation]
```

```
Bob, analyze this error message and suggest a fix: [paste error]
```

```
Bob, why is my agent calling the wrong tool? [paste agent YAML and conversation]
```

### Otimização de Desempenho
```
Bob, how can I make my agent respond faster?
```

```
Bob, review my agent's instructions for efficiency: [paste instructions]
```

```
Bob, suggest ways to reduce token usage in my agent
```

## Integração e Deploy

### Integração de API
```
Bob, create a tool that calls this REST API: [paste API documentation]
```

```
Bob, add authentication to this API tool: [paste tool code]
```

```
Bob, help me handle rate limiting in this API tool: [paste tool code]
```

### Deploy
```
Bob, create a deployment checklist for my agent
```

```
Bob, help me test my agent before deploying to production
```

```
Bob, generate webchat embed code for my agent
```

## Revisão de Código e Refatoração

### Revisão de Código
```
Bob, review this agent YAML for best practices: [paste YAML]
```

```
Bob, check this tool for security issues: [paste tool code]
```

```
Bob, review my entire agent setup and suggest improvements: [paste all files]
```

### Refatoração
```
Bob, refactor this tool to be more modular: [paste tool code]
```

```
Bob, split this complex agent into multiple specialized agents: [paste agent YAML]
```

```
Bob, improve the code organization in my tool: [paste tool code]
```

## Documentação

### Gerando Documentação
```
Bob, create documentation for this tool: [paste tool code]
```

```
Bob, write a README for my agent project
```

```
Bob, generate API documentation for my custom tools
```

### Guias do Usuário
```
Bob, create a user guide for interacting with my customer service agent
```

```
Bob, write instructions for deploying this agent
```

## Tópicos Avançados

### Workflows Personalizados
```
Bob, design a multi-step workflow using agent collaborators
```

```
Bob, create a planner-style agent with structured output
```

```
Bob, build an agent that uses chain-of-thought reasoning
```

### Servidores MCP
```
Bob, help me create an MCP server for my custom tools
```

```
Bob, explain how to connect an MCP server to watsonx Orchestrate
```

### Configuração de Modelos
```
Bob, create a custom model configuration for Azure OpenAI
```

```
Bob, set up a model policy with fallback models
```

## Solução de Problemas Comuns

### Problemas de Conexão
```
Bob, I'm getting a connection refused error. How do I fix it?
```

```
Bob, my API key isn't working. What should I check?
```

### Agente Não Responde
```
Bob, my agent isn't responding to user messages. Help me debug this.
```

```
Bob, the agent is giving generic responses instead of using tools. Why?
```

### Problemas de Ferramentas
```
Bob, my tool isn't being imported. What could be wrong?
```

```
Bob, the agent sees my tool but never calls it. How do I fix this?
```

### Problemas de Desempenho
```
Bob, my agent is slow. How can I improve response time?
```

```
Bob, I'm hitting rate limits. What's the best approach?
```

## Boas Práticas

### Peça ao Bob Boas Práticas
```
Bob, what are the best practices for writing agent instructions?
```

```
Bob, how should I structure my tools for maintainability?
```

```
Bob, what's the recommended way to handle errors in agents?
```

```
Bob, how do I make my agents more reliable in production?
```

## Aprendizado e Exploração

### Explorando Recursos
```
Bob, what are some advanced features of watsonx Orchestrate I should know about?
```

```
Bob, show me examples of creative ways to use agent collaborators
```

```
Bob, what are some real-world use cases for watsonx Orchestrate agents?
```

### Mantendo-se Atualizado
```
Bob, what's new in the latest version of watsonx Orchestrate?
```

```
Bob, are there any deprecated features I should be aware of?
```

## Dicas para Prompts Eficazes com o Bob

### ✅ FAÇA:
- **Seja específico**: Inclua código relevante, mensagens de erro ou contexto
- **Declare seu objetivo**: Explique o que você está tentando alcançar
- **Forneça exemplos**: Mostre o que você já tentou ou o que deseja
- **Faça perguntas de acompanhamento**: Construa sobre as respostas do Bob com perguntas de esclarecimento
- **Peça explicações**: Peça ao Bob para explicar o raciocínio por trás das sugestões

### ❌ NÃO FAÇA:
- **Seja vago**: "Bob, corrija isto" sem contexto
- **Pule o contexto**: Não fornecer código ou configuração relevantes
- **Espere adivinhação**: O Bob precisa de informações sobre sua situação específica
- **Ignore sugestões**: As recomendações do Bob são baseadas em boas práticas
- **Faça várias perguntas não relacionadas**: Foque em um tópico de cada vez

## Exemplo de Fluxo de Conversa

Aqui está um exemplo de uma conversa eficaz com o Bob:

```
You: Bob, I need to create a customer support agent that can check order status and process refunds.

Bob: [Provides initial agent structure]

You: Thanks! Can you also add a tool that checks order status? It should take an order ID and return the status, items, and delivery date.

Bob: [Creates order status tool]

You: Great! Now I'm getting an error when I import the tool. Here's the error: [paste error]

Bob: [Analyzes error and provides fix]

You: Perfect! Can you now update the agent YAML to use this tool?

Bob: [Updates agent configuration]

You: Excellent! Can you generate some test cases for this agent?

Bob: [Provides test scenarios]
```

## Referência Rápida

### Prompts Mais Comuns

1. **Criar**: "Bob, create a [type] that does [function]"
2. **Depurar**: "Bob, why is [thing] not working? Here's the [code/error]"
3. **Melhorar**: "Bob, improve [code/config] by [specific improvement]"
4. **Explicar**: "Bob, explain [concept] in the context of [use case]"
5. **Revisar**: "Bob, review [code/config] for [issues/best practices]"

---

**💡 Dica Profissional:** Quanto mais contexto você fornecer ao Bob, melhores serão as respostas. Inclua código relevante, mensagens de erro e explique o que você está tentando alcançar!

**🎯 Lembre-se:** O Bob é seu par de programação com IA. Use o Bob para aprender, não apenas para obter respostas. Peça ao Bob para explicar o raciocínio por trás das sugestões!
