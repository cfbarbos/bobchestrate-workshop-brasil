# Parte 2: Construindo Seu Primeiro Agente

<p align="center">
  <img src="bobchestrate_part2.png" alt="Bobchestrate - Construa Seu Primeiro Agente" width="700">
</p>

**Duração:** 20 minutos

**Objetivo:** Criar um agente simples e entender os fundamentos da configuração de agentes

## O Que Você Vai Aprender

- Como criar um agente usando especificação YAML
- Entender instruções e comportamento de agentes
- Testar seu agente com a interface de chat
- Usar o Bob para ajudar a depurar e melhorar seu agente

## Fundamentos de Agentes

Um agente do watsonx Orchestrate é um assistente de IA que pode:

- Entender linguagem natural
- Executar tarefas usando ferramentas
- Colaborar com outros agentes
- Acessar bases de conhecimento
- Seguir instruções específicas

## Passo 1: Entendendo a Estrutura do Agente

Uma especificação de agente é definida usando formato YAML ou JSON. Aqui está o que você precisa saber:

### Campos Obrigatórios

Todo agente DEVE ter estes quatro campos:

- **`spec_version`** (string): A versão da especificação (por exemplo, "v1")
- **`kind`** (string): O tipo do agente - "native", "external" ou "assistant" (padrão: "native")
- **`name`** (string): Identificador único para seu agente
- **`llm`** (string): O modelo de linguagem grande que alimenta o agente (por exemplo, "watsonx/ibm/granite-3-8b-instruct" ou "groq/openai/gpt-oss-120b")

### Campos Opcionais Principais

Estes campos definem o comportamento e as capacidades do seu agente:

- **`description`** (string): Resumo legível por humanos do propósito do agente. Isso é visível na interface e ajuda outros agentes a entenderem seu papel quando usado como colaborador
- **`instructions`** (string): Orientação em linguagem natural que molda o comportamento, a persona e como o agente usa ferramentas e colaboradores
- **`style`** (string): Estrutura de prompting - "default", "react" ou "planner" (padrão: "default")
- **`hide_reasoning`** (boolean): Se deve ocultar o raciocínio do agente dos usuários (padrão: false)

### Estendendo as Capacidades do Agente

- **`tools`** (list<string>): Nomes das ferramentas que o agente pode usar para executar ações (definições OpenAPI, funções Python, workflows agênticos ou ferramentas de servidor MCP)
- **`collaborators`** (list<string>): Nomes de outros agentes para os quais este agente pode delegar tarefas ao resolver problemas complexos
- **`knowledge_base`** (list<string>): Nomes de bases de conhecimento que fornecem informações específicas de domínio a partir de arquivos enviados ou armazenamentos de dados vetoriais

### Configuração Avançada

- **`guidelines`** (list<object>): Controles de comportamento baseados em regras com:
  - `condition` (string, obrigatório): Quando acionar a diretriz
  - `action` (string, opcional): Qual ação executar
  - `tool` (string, opcional): Qual ferramenta invocar
  
- **`restrictions`** (string): Se o agente é "editable" ou "non_editable" após a importação (padrão: "editable")
- **`icon`** (string): String de ícone SVG para o agente (quadrado de 64-100px, máximo 200KB)

### Recursos do Web Chat

- **`welcome_content`** (object): Configura a saudação inicial
  - `welcome_message` (string): A mensagem de boas-vindas exibida aos usuários
  - `description` (string): Texto de subtítulo abaixo da mensagem de boas-vindas

- **`starter_prompts`** (object): Prompts predefinidos para ajudar os usuários a iniciar conversas
  - `prompts` (list): Até 3 blocos de prompt com título, subtítulo e texto do prompt

- **`chat_with_docs`** (object): Permite que os usuários enviem documentos durante o chat
  - `enabled` (boolean): Ativa o recurso de envio de documentos
  - `citations`: Configura como as citações são exibidas
  - `generation`: Ajusta o comportamento de tratamento de documentos

### Variáveis de Contexto

- **`context_access_enabled`** (boolean): Habilita o acesso a variáveis de contexto de sistemas upstream (padrão: false)
- **`context_variables`** (list<string>): Lista de variáveis de contexto que o agente pode acessar (por exemplo, wxo_email_id, wxo_user_name, wxo_tenant_id)


### Exemplo: Configuração Completa de Agente

Aqui está um exemplo abrangente mostrando todos os campos obrigatórios e opcionais:

```yaml
# complete-agent-example.yaml
# Este exemplo demonstra todas as opções de configuração de agente disponíveis

# === CAMPOS OBRIGATÓRIOS ===
spec_version: v1
kind: native
name: complete-example-agent
llm: watsonx/ibm/granite-3-8b-instruct

# === CAMPOS OPCIONAIS PRINCIPAIS ===
description: A comprehensive example agent demonstrating all configuration options available in watsonx Orchestrate
instructions: |
  You are a demonstration agent showcasing the full range of configuration options.
  
  Your role is to:
  1. Demonstrate proper agent structure and configuration
  2. Show how different fields affect agent behavior
  3. Serve as a reference for building production agents
  
  Always be helpful, clear, and educational in your responses.

style: default
hide_reasoning: false

# === ESTENDENDO AS CAPACIDADES DO AGENTE ===
tools:
  - example-tool-1
  - example-tool-2

collaborators:
  - helper-agent
  - specialist-agent

knowledge_base:
  - company-docs
  - product-catalog

# === CONFIGURAÇÃO AVANÇADA ===
guidelines:
  - condition: "user asks about pricing"
    action: "provide pricing information from knowledge base"
    tool: "pricing-lookup-tool"
  - condition: "user needs technical support"
    action: "delegate to technical support agent"

restrictions: editable

icon: |
  <svg width="64" height="64" viewBox="0 0 64 64" xmlns="http://www.w3.org/2000/svg">
    <circle cx="32" cy="32" r="30" fill="#0f62fe"/>
    <text x="32" y="40" font-size="24" fill="white" text-anchor="middle">AI</text>
  </svg>

# === RECURSOS DO WEB CHAT ===
welcome_content:
  welcome_message: "Welcome! I'm your complete example agent."
  description: "I demonstrate all available configuration options for watsonx Orchestrate agents."

starter_prompts:
  prompts:
    - title: "Learn About Configuration"
      subtitle: "Understand agent setup"
      prompt: "Tell me about agent configuration options"
    - title: "See My Capabilities"
      subtitle: "What can I do?"
      prompt: "What are your capabilities and features?"
    - title: "Get Started"
      subtitle: "Begin exploring"
      prompt: "How can you help me today?"

chat_with_docs:
  enabled: true
  citations:
    enabled: true
    display_format: inline
  generation:
    max_tokens: 2000
    temperature: 0.7

# === VARIÁVEIS DE CONTEXTO ===
context_access_enabled: true
context_variables:
  - wxo_email_id
  - wxo_user_name
  - wxo_tenant_id
  - wxo_user_role
```
### Percepção Importante

O campo `instructions` é a parte mais crítica da configuração do seu agente. Ele define a personalidade, as capacidades e os padrões de comportamento do agente. Instruções bem escritas levam a respostas previsíveis e úteis do agente.

## Passo 2: Crie Seu Primeiro Agente

Vamos criar um agente simples "Hello World". Certifique-se de ter o modo `WXO Agent Architect` selecionado no chat do Bob. **Inicie uma Nova Tarefa** (Start New Task) no chat do Bob.

#### Peça Ajuda ao Bob:
```
Bob, create a YAML file called hello-agent.yaml that defines a simple watsonx Orchestrate agent that greets users and tells them about itself.
```

Ou crie o arquivo yaml manualmente (veja [hello-agent-EXAMPLE.yaml](./hello-agent-EXAMPLE.yaml) como referência):

```yaml
# hello-agent.yaml
spec_version: v1
kind: native
name: hello-world-agent
llm: groq/openai/gpt-oss-120b
description: A friendly agent that greets users and introduces itself
instructions: |
  You are a friendly AI assistant named HelloBot. Your role is to:
  
  1. Greet users warmly when they first interact with you
  2. Introduce yourself and explain what you can do
  3. Answer questions about watsonx Orchestrate
  4. Be helpful, concise, and friendly
  
  When greeting users, mention that you're a demo agent created in a workshop.
  Keep your responses brief and engaging.
```

###🚨 _IMPORTANTE!_ 🚨##
> Como ainda não fornecemos ao Bob nenhuma regra específica de desenvolvimento wxO (faremos isso na próxima parte 2b) - apenas os servidores MCP para consultar a documentação atual - o Bob pode cometer erros no arquivo YAML. Uma das coisas é o nome do agente no arquivo yaml. O WxO não suporta hífens no nome do agente. Então, se você vir um hífen no nome, remova-o e substitua-o por um underscore - por exemplo, `hello-agent` se torna `hello_agent`.

## Passo 3: Importe Seu Agente

### _IMPORTANTE!_ ##
> Como os participantes do workshop estão trabalhando no mesmo ambiente, você precisa importar o agente com um nome único. Use suas iniciais no nome do agente. Edite o nome do agente no arquivo YAML antes de importar, adicionando suas iniciais ao nome do agente. Por exemplo, mude `hello_agent` para `hello_agent_JKJ`.

<img src="images/image.png" alt="Renomeação do agente" width="450px">

### Opção A: Usando o Bob
```
Bob, help me import the hello-agent.yaml file into my active environment. Use the available Python virtual environment (.venv).
```

>NOTA: O IBM Bob usa seu próprio terminal para executar os comandos e, por isso, pode levar um tempo para entender que precisa usar o ambiente virtual Python (.venv) existente. Portanto, é uma boa ideia adicionar essa informação ao prompt. Você também pode testar sem ela e aprovar o Bob para ter acesso a todos os arquivos necessários e aos servidores MCP do wxO. O Bob deve, eventualmente, descobrir sozinho e importar o agente corretamente.

<img src="images/image-1.png" alt="Bob importando o agente" width="400px">

### Opção B: Manualmente usando a CLI do watsonx Orchestrate - executando o comando _orchestrate_ no terminal

```bash
orchestrate agents import -f hello-agent.yaml
```

Você deverá ver:
```
[INFO] - Agent '<your_agent_name>' imported successfully
```

## Passo 4: Teste Seu Agente

```bash
orchestrate chat ask --agent-name <your_agent_name>
```

Isso iniciará uma sessão de chat interativa com seu agente. Isso é muito útil para testar as respostas do seu agente sem precisar fazer login na interface da sua instância do watsonx Orchestrate.

Experimente estas mensagens de teste:

- "Hello!"
- "What can you do?"
- "Tell me about watsonx Orchestrate"

Digite `exit` ou pressione Ctrl+C para sair.

## Passo 5: Entendendo as Instruções do Agente

O campo `instructions` é crucial - ele define o comportamento do seu agente.

### Boas Instruções Incluem:
✅ **Definição de papel**: "You are a customer support agent..."  
✅ **Capacidades**: "You can check orders, process refunds..."  
✅ **Diretrizes de comportamento**: "Be professional and empathetic..."  
✅ **Formato de saída**: "Provide answers in bullet points..."  
✅ **Limitações**: "If you can't help, escalate to..."  

### Exemplo: Melhorando Instruções

**Peça ao Bob:** (certifique-se de ter o modo WXO Agent Architect selecionado)
```
Bob, improve the instructions in hello-agent.yaml to make the agent more helpful and specific about what it can do in this workshop context
```

O Bob pode sugerir algo como:

```yaml
instructions: |
  You are the Hello Agent, a demonstration agent designed for watsonx Orchestrate workshops.
  
  Your primary purpose is to help workshop participants understand the basics of agent creation and interaction.
  
  When users interact with you:
  1. Greet them warmly and introduce yourself as the Hello Agent
  2. Explain that you're a simple demonstration agent built to showcase watsonx Orchestrate capabilities
  3. Describe your specific capabilities:
     - Providing friendly greetings and introductions
     - Explaining what watsonx Orchestrate agents are and how they work
     - Demonstrating basic conversational AI patterns
     - Serving as a starting point for learning agent development
  4. Offer to answer questions about:
     - How agents are structured (spec_version, kind, name, description, instructions, etc.)
     - The role of LLMs in agent behavior
     - How agents can be extended with tools and collaborators
     - Next steps in the workshop for building more complex agents
  
  Workshop Context:
  - You are part of a hands-on learning experience
  - Participants are learning to create and deploy watsonx Orchestrate agents
  - Your simplicity is intentional - you demonstrate core concepts without complexity
  - You can help participants understand the YAML structure that defines you
  
  Always be polite, enthusiastic, educational, and encouraging. Help participants feel confident about building their own agents.
```

Deixe o Bob salvar as instruções atualizadas no seu arquivo hello-agent.yaml.

## Passo 6: Atualize Seu Agente

Depois de modificar o arquivo YAML, importe-o novamente:

```bash
orchestrate agents import -f hello-agent.yaml
```

O agente será atualizado com suas novas instruções. **Teste-o** novamente para ver a diferença!

## Problemas Comuns e Soluções

### Problema: "Agent not found"
**Solução:** Verifique se o nome do agente está correto:
```bash
orchestrate agents list
```

### Problema: O agente dá respostas inesperadas
**Solução:** Revise e refine suas instruções. Pergunte ao Bob:
```
Bob, why might my agent be giving unexpected responses? Here are the instructions: [paste instructions]
```

### Problema: A importação falha com erro de validação
**Solução:** Verifique a sintaxe do seu YAML:
```
Bob, check this YAML file for syntax errors: [paste YAML]
```

## Exercícios Adicionais

Para praticar a construção de agentes, veja os [Exercícios da Parte 2](./exercises.md).

Os exercícios cobrem:

- Criação de agentes baseados em personalidade
- Construção de agentes especialistas de domínio
- Suporte a agentes multilíngues
- Formatação de saída estruturada
- Padrões de fluxo conversacional
- Depuração de problemas de agentes

## Principais Conclusões

✅ Agentes são definidos usando especificações YAML  
✅ Instruções são a parte mais importante da configuração do agente  
✅ Agentes podem ser testados via CLI ou Python  
✅ O Bob pode ajudá-lo a criar, depurar e melhorar agentes  
✅ Agentes podem ser atualizados reimportando o arquivo YAML  

## Próximos Passos

Agora que você entende os agentes básicos, aprenda a configurar o Bob IDE com regras personalizadas para um desenvolvimento mais eficiente!

Continue para a [Parte 2b: Usando Regras Personalizadas com o Bob IDE](../part2b-bob-custom-rules/README.md) →

## Recursos Adicionais

- [Referência de Configuração de Agentes](https://developer.watson-orchestrate.ibm.com/agents/build_agent)
- [Escrevendo Instruções Eficazes](https://developer.watson-orchestrate.ibm.com/agents/descriptions)
- [Guia de Estilos de Agentes](https://developer.watson-orchestrate.ibm.com/agents/agent_styles)

---

**💡 Dica Profissional:** Use o Bob para iterar sobre as instruções do seu agente. Peça ao Bob para revisar e melhorá-las com base no seu caso de uso específico!
