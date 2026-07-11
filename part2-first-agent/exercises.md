# Exercícios da Parte 2: Praticando a Construção de Agentes

<p align="center">
  <img src="../bobchestrate_part2_exercises.png" alt="Bobchestrate - Exercícios da Parte 2" width="700">
</p>

Complete estes exercícios para reforçar sua compreensão sobre a criação de agentes. **Lembre-se de usar o modo `WXO Agent Architect` para criar seus agentes.**

## Exercício 1: Agente com Personalidade (Fácil)

**Objetivo:** Criar um agente com uma personalidade única

**Tarefa:** Crie um agente de atendimento ao cliente com tema pirata, que ajuda os usuários mas fala como um pirata.

**Passos Necessários:**<br>
1. Criar o arquivo yaml do agente<br>
2. Definir o agente com instruções apropriadas<br>
3. Importar e testar o agente

**Peça ajuda ao Bob:**
```
Bob, create a YAML file for a pirate-themed customer service agent that speaks like a pirate but is still helpful
```

**Prompts de teste:**<br>
- "Hello, I need help with my order"<br>
- "What can you do?"<br>
- "Thank you for your help"

>Lembrete: Use `orchestrate agents import -f <your_agent_name>.yaml` para importar seu agente e `orchestrate chat ask --agent-name <your_agent_name>` para testá-lo.

**Critérios de sucesso:**<br>
- O agente responde em fala de pirata<br>
- O agente continua útil e profissional<br>
- O agente mantém o personagem

---

## Exercício 2: Agente Especialista de Domínio (Médio)

**Objetivo:** Criar um agente que é especialista em um domínio específico

**Tarefa:** Crie um agente especialista em programação Python que possa responder perguntas de codificação.

**Requisitos:**<br>
- O agente deve se apresentar como um especialista em Python<br>
- Deve fornecer exemplos de código quando relevante<br>
- Deve explicar conceitos claramente<br>
- Deve admitir quando as perguntas estão fora do escopo de Python

**Peça ajuda ao Bob:**
```
Bob, create an agent that's a Python programming expert. It should provide code examples and explain concepts clearly.
```

**Prompts de teste:**<br>
- "What's the difference between a list and a tuple?"<br>
- "Show me how to read a CSV file"<br>
- "Explain decorators in Python"<br>
- "How do I deploy a Java application?" (fora do escopo)

**Critérios de sucesso:**<br>
- Fornece informações precisas sobre Python<br>
- Inclui exemplos de código<br>
- Trata perguntas fora do escopo com elegância

---

## Exercício 3: Agente Multilíngue (Médio)

**Objetivo:** Criar um agente que possa responder em vários idiomas

**Tarefa:** Modifique o hello-agent para suportar inglês, espanhol e francês.

**Requisitos:**<br>
- O agente deve detectar o idioma do usuário<br>
- Deve responder no mesmo idioma<br>
- Deve conseguir trocar de idioma no meio da conversa

**Peça ajuda ao Bob:**
```
Bob, modify hello-agent.yaml to support English, Spanish, and French. The agent should detect and respond in the user's language.
```

**Prompts de teste:**<br>
- "Hello, how are you?"<br>
- "Hola, ¿cómo estás?"<br>
- "Bonjour, comment allez-vous?"<br>
- "Can you switch to Spanish?" (depois continue em espanhol)

**Critérios de sucesso:**<br>
- Responde corretamente nos três idiomas<br>
- Mantém o contexto ao trocar de idioma<br>
- Fornece traduções naturais

---

## Exercício 4: Agente de Saída Estruturada (Avançado)

**Objetivo:** Criar um agente que retorna respostas em um formato específico

**Tarefa:** Crie um agente "Recomendador de Produtos" que sempre retorna recomendações em um formato estruturado.

**Requisitos:**<br>
- O agente deve fazer perguntas de esclarecimento sobre as preferências do usuário<br>
- Deve retornar recomendações neste formato:
  ```
  Product: [name]
  Price: [price]
  Rating: [rating]
  Why: [reason]
  ```
- Deve recomendar de 2 a 3 produtos

**Peça ajuda ao Bob:**
```
Bob, create an agent that recommends products and always formats responses with Product, Price, Rating, and Why fields
```

**Prompts de teste:**<br>
- "I need a laptop for programming"<br>
- "Recommend a good book for learning Python"<br>
- "What's a good gift for a tech enthusiast?"

**Critérios de sucesso:**<br>
- Sempre usa o formato especificado<br>
- Fornece recomendações relevantes<br>
- Explica o raciocínio claramente

---

## Exercício 5: Agente de Fluxo Conversacional (Avançado)

**Objetivo:** Criar um agente que guia os usuários por um processo de várias etapas

**Tarefa:** Crie um "Agente de Pesquisa" que coleta feedback do usuário por meio de uma série de perguntas.

**Requisitos:**<br>
- O agente deve se apresentar e explicar a pesquisa<br>
- Deve fazer as perguntas uma de cada vez<br>
- Deve lembrar as respostas anteriores<br>
- Deve agradecer ao usuário no final

**Perguntas a fazer:**<br>
1. "How would you rate your experience? (1-5)"<br>
2. "What did you like most?"<br>
3. "What could be improved?"<br>
4. "Would you recommend us to others? (Yes/No)"

**Peça ajuda ao Bob:**
```
Bob, create a survey agent that asks users 4 questions one at a time and remembers their answers
```

**Prompts de teste:**<br>
- Inicie a conversa e passe por todas as perguntas<br>
- Tente pular perguntas<br>
- Tente voltar e alterar uma resposta

**Critérios de sucesso:**<br>
- Faz as perguntas em ordem<br>
- Lembra todas as respostas<br>
- Trata casos extremos (pular, alterar respostas)<br>
- Fornece um resumo no final

---

## Desafio Bônus: Depure Este Agente

**Objetivo:** Praticar a depuração de problemas de agentes

**Tarefa:** Este agente tem vários problemas. Encontre-os e corrija-os!

```yaml
kind: native
name: broken-agent
description: An agent that doesn't work properly
instructions: |
  You are a helpful assistant.
  
llm: invalid-model-name
config:
  hidden: true
```

**Problemas a encontrar:**<br>
1. As instruções são vagas demais<br>
2. Nome de modelo inválido<br>
3. O agente está oculto (não aparecerá na interface)<br>
4. Faltam detalhes na descrição

**Peça ajuda ao Bob:**
```
Bob, review this agent YAML and identify all the problems: [paste YAML]
```

**Corrija o agente e teste-o!**

---

## Perguntas de Reflexão

Após concluir os exercícios, considere:

1. **O que torna boas instruções de agente?**<br>
   - Definição de papel específica<br>
   - Capacidades e limitações claras<br>
   - Diretrizes de comportamento<br>
   - Requisitos de formato de saída

2. **Como você testa agentes de forma eficaz?**<br>
   - Use prompts de teste diversos<br>
   - Teste casos extremos<br>
   - Verifique a consistência<br>
   - Verifique o tratamento de erros

3. **Quando você deve criar um novo agente em vez de modificar os existentes?**<br>
   - Novo domínio/propósito → novo agente<br>
   - Refinamento/melhoria → modificar o existente<br>
   - Personalidade diferente → pode ser qualquer um dos casos<br>

4. **Como o Bob pode ajudá-lo a construir agentes melhores?**<br>
   - Gerar YAML inicial<br>
   - Revisar e melhorar instruções<br>
   - Depurar problemas<br>
   - Sugerir casos de teste

---

## Próximos Passos

Depois de concluir estes exercícios, você está pronto para aprender a personalizar o comportamento do Bob com regras personalizadas!

Continue para a [Parte 2b: Regras Personalizadas do Bob](../part2b-bob-custom-rules/README.md) →
