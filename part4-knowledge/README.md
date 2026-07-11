# Parte 4: Bases de Conhecimento & Colaboradores

<p align="center">
  <img src="bobchestrate_part4.png" alt="Bobchestrate - Setup" width="700">
</p>

**Duração:** 25 minutos

**Objetivo:** Adicionar bases de conhecimento para tratamento de FAQ e criar agentes colaboradores especializados

> **Nota:** Esta parte é uma continuação dos agentes que você criou na [Parte 3: Ferramentas Customizadas](../part3-custom-tools/README.md).

## O Que Você Vai Aprender

- Como criar e configurar bases de conhecimento
- Conectar bases de conhecimento a agentes
- Criar agentes colaboradores especializados
- Construir hierarquias de agentes para workflows complexos

## Visão Geral das Bases de Conhecimento

Bases de conhecimento permitem que os agentes:

- 📚 Acessem grandes quantidades de informação sem incluí-las nas instructions
- 🔍 Recuperem informações relevantes com base nas perguntas do usuário
- 📝 Respondam perguntas a partir de documentos, FAQs e artigos de conhecimento
- 🎯 Forneçam respostas precisas e com fontes

Nesta parte vamos criar uma base de conhecimento simples de FAQ para o nosso agente de suporte ao cliente, mas primeiro, vamos dar uma olhada nas informações necessárias para criar uma base de conhecimento.

Para definir sua base de conhecimento você precisa criar um arquivo de configuração que referencia os arquivos de documento que você quer usar como conhecimento. Aqui está um exemplo completo:

```yaml
# customer-support-faq.yaml
spec_version: v1
kind: knowledge_base
name: customer-support-faq
description: Frequently asked questions for customer support including shipping, returns, payments, account management, and order management

# List of document files to ingest (relative to this YAML file)
documents:
  - FAQ.pdf

# Vector index configuration for built-in Milvus
vector_index:
  embeddings_model_name: ibm/slate-125m-english-rtrvr-v2
  chunk_size: 500
  chunk_overlap: 50
  limit: 10
  extraction_strategy: standard
```

#### 📋 Referência de Campos do YAML da Base de Conhecimento

##### **Campos Obrigatórios**

| Campo | Descrição | Exemplo |
|-------|-------------|---------|
| `spec_version` | Versão da API (sempre use `v1`) | `v1` |
| `kind` | Tipo de recurso (deve ser `knowledge_base`) | `knowledge_base` |
| `name` | Identificador único (minúsculas, apenas hífens) | `customer-support-faq` |
| `description` | Descrição clara do conteúdo da base de conhecimento | `Frequently asked questions...` |
| `documents` | Lista de caminhos de arquivos de documento (relativos ao YAML) | `- FAQ.pdf` |

##### **Campos Opcionais (seção vector_index)**

| Campo | Descrição | Padrão | Opções/Faixa |
|-------|-------------|---------|---------------|
| `embeddings_model_name` | Modelo de embedding para busca vetorial | `ibm/slate-125m-english-rtrvr-v2` | Veja os modelos de embedding abaixo |
| `chunk_size` | Caracteres por chunk de texto | `400` | `100-1000` |
| `chunk_overlap` | Sobreposição entre chunks (para contexto) | `50` | `0-200` |
| `limit` | Máximo de documentos a recuperar por consulta | `10` | `1-100` |
| `extraction_strategy` | Qualidade do processamento de documentos | `standard` | `express`, `standard`, `high_quality` |

##### **Opções de Estratégia de Extração**

- **`express`** - Processamento mais rápido, extração de texto básica (bom para documentos simples)
- **`standard`** - Equilíbrio entre velocidade e qualidade (recomendado para a maioria dos casos de uso)
- **`high_quality`** - Mais lento, porém mais preciso (melhor para documentos complexos com tabelas, imagens)

#### 🤖 Modelos de Embedding Disponíveis

##### **Modelos IBM watsonx.ai (Recomendado)**

| Modelo | Descrição | Melhor Para |
|-------|-------------|----------|
| `ibm/slate-125m-english-rtrvr-v2` | **Padrão** - Otimizado para recuperação em inglês | FAQ geral, documentação |
| `ibm/slate-125m-english-rtrvr` | Versão anterior | Compatibilidade legada |
| `ibm/slate-30m-english-rtrvr` | Modelo menor e mais rápido | Consultas simples, recuperação mais rápida |

##### **Modelos OpenAI (via Virtual Models)**

| Modelo | Descrição | Melhor Para |
|-------|-------------|----------|
| `openai/text-embedding-3-small` | Custo-benefício, bom desempenho | Uso geral |
| `openai/text-embedding-3-large` | Maior precisão, dimensões maiores | Busca semântica complexa |
| `openai/text-embedding-ada-002` | Geração anterior | Compatibilidade legada |

**Nota:** Modelos OpenAI exigem a configuração prévia de uma conexão de virtual model.

##### **Modelos Customizados**

Você também pode registrar modelos de embedding customizados de outros provedores usando o AI Gateway como virtual models.

**Para ver todos os modelos disponíveis no seu ambiente:**
```bash
orchestrate models list
```

**Nota:** O modelo de embedding padrão `ibm/slate-125m-english-rtrvr-v2` está disponível em todos os ambientes do watsonx Orchestrate. Para modelos de embedding customizados, consulte o administrador da sua plataforma ou veja a [documentação de Gerenciamento de Modelos](https://developer.watson-orchestrate.ibm.com/llm/managing_llm).

#### 📄 Formatos de Documento Suportados

| Formato | Tamanho Máximo do Arquivo | Notas |
|--------|--------------|-------|
| PDF | 25 MB | Formato mais comum |
| DOCX | 25 MB | Documentos do Microsoft Word |
| PPTX | 25 MB | Apresentações do PowerPoint |
| XLSX | 1 MB | Planilhas do Excel |
| TXT | 5 MB | Arquivos de texto simples |
| CSV | 5 MB | Valores separados por vírgula |
| HTML | 5 MB | Páginas web |

**Limites:**

- Máximo de 100 arquivos por base de conhecimento
- Cada arquivo deve ter um nome único

#### 💡 Exemplos de Configuração

**Configuração Mínima (usa todos os padrões):**
```yaml
spec_version: v1
kind: knowledge_base
name: simple-faq
description: Simple FAQ knowledge base
documents:
  - faq.pdf
```

**Otimizada para Documentos Grandes:**
```yaml
spec_version: v1
kind: knowledge_base
name: technical-docs
description: Technical documentation
documents:
  - manual.pdf
  - guide.pdf
vector_index:
  embeddings_model_name: ibm/slate-125m-english-rtrvr-v2
  chunk_size: 800           # Larger chunks for technical content
  chunk_overlap: 100        # More overlap for context
  limit: 15                 # Retrieve more documents
  extraction_strategy: high_quality  # Better for complex layouts
```

**Configuração de Recuperação Rápida:**
```yaml
spec_version: v1
kind: knowledge_base
name: quick-faq
description: Quick FAQ responses
documents:
  - faq.txt
vector_index:
  embeddings_model_name: ibm/slate-30m-english-rtrvr  # Faster model
  chunk_size: 300           # Smaller chunks
  chunk_overlap: 30         # Less overlap
  limit: 5                  # Fewer results
  extraction_strategy: express  # Fastest processing
```

## Passo 1: Criar uma Base de Conhecimento

Agora, vamos criar uma base de conhecimento simples de FAQ para o nosso agente de suporte ao cliente. O Bob pode te ajudar com isso.

### Criar configuração de base de conhecimento baseada em PDF com a ajuda do Bob

Use o Bob para criar um arquivo YAML de base de conhecimento para importar o FAQ PDF.

1. **Baixe o FAQ PDF**:
   - **Download direto**: [FAQ.pdf](./FAQ.pdf)
   
   O FAQ.pdf contém FAQs abrangentes sobre:

   - Informações de Envio
   - Devoluções e Reembolsos
   - Métodos de Pagamento e Faturamento
   - Gerenciamento de Conta
   - Gerenciamento de Pedidos
   - Suporte ao Cliente

2. **Coloque o PDF no diretório `knowledge_bases` no seu workspace.**

3. **Peça ao Bob para criar a base de conhecimento**:
   ```
   Bob, create a knowledge base yaml-file to import the FAQ.pdf in the knowledge_bases directory as a knowledge to watsonx Orchestrate. The yaml-file should be called "customer-support-faq.yaml".
   ```

4. **O que o Bob vai fazer**:
   - Verificar se o arquivo FAQ.pdf existe no diretório knowledge_bases
   - Criar um arquivo YAML de base de conhecimento devidamente formatado para importar o PDF como uma base de conhecimento
   - Estruturá-lo para recuperação ideal no watsonx Orchestrate

5. **Resultado esperado**: O Bob vai criar um arquivo `customer-support-faq.yaml` com o conteúdo do PDF pronto para importação no watsonx Orchestrate.

#### Diretrizes de Nomeação da Base de Conhecimento

Ao nomear sua base de conhecimento, siga estas boas práticas:

- Use letras minúsculas, números e hífens (ex.: `customer-support-faq`)
- Mantenha os nomes descritivos e significativos
- Evite espaços (use hífens em vez disso)
- Use convenções de nomenclatura consistentes em todo o seu projeto
- Exemplos de bons nomes: `product-catalog`, `technical-docs`, `company-policies`

## Passo 2: Importar a Base de Conhecimento

### IMPORTANTE: Como os participantes do workshop vão usar o mesmo ambiente do watsonx Orchestrate, RENOMEIE sua _base de conhecimento_ no arquivo yaml adicionando suas iniciais como sufixo. ###

Por exemplo, `name: customer-support-faq` se torna `name: customer-support-faq-JKJ`.

<img src="images/image-2.png" alt="" width="350px">

⬇︎

<img src="images/image-1.png" alt="" width="350px">

Importe sua base de conhecimento:

```bash
orchestrate knowledge-bases import -f knowledge_bases/customer-support-faq.yaml
```

Verifique o status:
```bash
orchestrate knowledge-bases list
orchestrate knowledge-bases status -n customer-support-faq-<your_initials_here>
```

<img src="images/image.png" alt="KB status" width="600px">

Aguarde a indexação da base de conhecimento (status: "ready").

## Passo 3: Conectar a Base de Conhecimento ao Agente

Atualize seu _**agente de suporte ao cliente**_ para usar a base de conhecimento. **Adicione o campo "knowledge_base" à configuração do seu agente.**

>**NOTA**: O exemplo abaixo pode ser um pouco diferente do que você tem no seu agente de suporte ao cliente, mas o mais importante é adicionar o campo "knowledge_base" à configuração do seu agente.

```yaml
# customer-support-agent.yaml
spec_version: v1
kind: native
name: customer_support_agent_<your_initials_here>
style: default
hide_reasoning: true
description: A customer support agent that can check orders, process refunds, and answer FAQs

instructions: |
  You are a helpful customer support agent for an e-commerce company.
  
  Your capabilities:
  - Check order status using the check_order_status tool
  - Process refund requests using the process_refund tool
  - Answer questions using the customer-support-faq knowledge base
  
  When answering questions:
  1. First check if the information is in your knowledge base
  2. Provide accurate, helpful answers based on the knowledge base
  3. If the information isn't available, politely say so and offer to escalate
  
  When handling orders and refunds:
  1. Use the appropriate tools
  2. Present information clearly
  3. Be empathetic and professional
  
  Always prioritize customer satisfaction while following company policies.

llm: groq/openai/gpt-oss-120b

# Tools this agent can use
tools:
  - check_order_status_<your_initials_here>
  - process_refund_<your_initials_here>

# Knowledge bases this agent can access
knowledge_base:
  - customer-support-faq-<your_initials_here>

```

Reimporte o agente:
```bash
orchestrate agents import -f agents/customer-support-agent.yaml
```

<img src="images/image-3.png" alt="Agent reimported successfully" width="850px">

## Passo 4: Testar a Integração da Base de Conhecimento

Teste o agente com perguntas de FAQ:

```bash
orchestrate chat ask -n customer_support_agent_<your_initials_here>
```

Experimente estas perguntas:

- "What's your shipping policy?"
- "What payment methods do you accept?"
- "How long does standard shipping take?"
- "Do you accept returns?"

O agente deve recuperar e apresentar informações da base de conhecimento!

## Passo 5: Criar um Agente de Escalonamento Especializado

Agora vamos criar um agente especializado para lidar com problemas complexos. Use o exemplo abaixo como modelo e armazene-o em `agents/escalation-agent.yaml`.

**NOVAMENTE**, lembre-se de substituir `<your_initials_here>` pelas suas iniciais reais em todos os nomes de arquivo e referências!

```yaml
# escalation-agent.yaml
spec_version: v1
kind: native
name: escalation_agent_<your_initials_here>
style: default
hide_reasoning: true
description: Handles complex customer issues that require manager approval or special handling

instructions: |
  You are a senior customer support specialist who handles escalated issues.
  
  Your role:
  - Handle complex refund requests over $10,000
  - Resolve customer complaints
  - Make exceptions to standard policies when appropriate
  - Provide detailed investigation of issues
  
  When handling escalations:
  1. Acknowledge the customer's frustration
  2. Gather all relevant details
  3. Explain what you can do to help
  4. Provide clear next steps and timelines
  5. Follow up to ensure resolution
  
  You have authority to:
  - Approve refunds up to $25,000
  - Offer compensation (discounts, credits)
  - Override standard policies in exceptional cases
  - Expedite shipping at no charge
  
  Always document your decisions and reasoning. Be empathetic but maintain
  professional boundaries.

llm: groq/openai/gpt-oss-120b

# This agent can use the same tools
tools:
  - check_order_status_<your_initials_here>
  - process_refund_<your_initials_here>

# And access the same knowledge base
knowledge_base:
  - customer-support-faq-<your_initials_here>

```

Importe o agente de escalonamento:
```bash
orchestrate agents import -f agents/escalation-agent.yaml
```

## Passo 6: Criar a Colaboração entre Agentes

Atualize o agente principal de suporte ao cliente para colaborar com o agente de escalonamento:

```yaml
# customer-support-agent.yaml (updated)
spec_version: v1
kind: native
name: customer_support_agent_<your_initials_here>
style: default
hide_reasoning: true
description: A customer support agent that can check orders, process refunds, and answer FAQs

instructions: |
  You are a helpful customer support agent for an e-commerce company.
  
  Your capabilities:
  - Check order status using the check_order_status tool
  - Process refund requests using the process_refund tool (up to $10,000)
  - Answer questions using the customer-support-faq knowledge base
  - Escalate complex issues to the escalation-agent
  
  When to escalate to escalation-agent:
  - Refund requests over $10,000
  - Customer is very upset or threatening legal action
  - Request requires policy exception
  - Issue is beyond your authority
  - Customer specifically requests a manager
  
  When escalating:
  1. Explain to the customer that you're connecting them with a specialist
  2. Summarize the issue for the escalation agent
  3. Let the escalation agent take over
  
  For routine matters, handle them yourself efficiently and professionally.

llm: groq/openai/gpt-oss-120b

tools:
  - check_order_status_<your_initials_here>
  - process_refund_<your_initials_here>

knowledge_base:
  - customer-support-faq-<your_initials_here>

# Add the escalation agent as a collaborator
collaborators:
  - escalation_agent_<your_initials_here>

```

***As partes importantes:***

- Adicione escalation_agent_<your_initials_here> aos collaborators
- Adicione instruções sobre quando escalonar nas instructions do seu agente de suporte ao cliente

```
When to escalate to escalation_agent_<your_initials_here>:
  - Refund requests over $10,000
  - Customer is very upset or threatening legal action
  - Request requires policy exception
  - Issue is beyond your authority
  - Customer specifically requests a manager
  
  When escalating:
  1. Explain to the customer that you're connecting them with a specialist
  2. Summarize the issue for the escalation agent
  3. Let the escalation agent take over
  
  For routine matters, handle them yourself efficiently and professionally.
```

Reimporte:
```bash
orchestrate agents import -f agents/customer-support-agent.yaml
```

## Passo 7: Testar a Colaboração entre Agentes

Teste a colaboração:

```bash
orchestrate chat ask -n customer_support_agent_<your_initials_here>
```

Experimente estes cenários:

**Cenário 1: Pergunta rotineira (tratada pelo agente principal)**
```
User: What's your return policy?
```

**Cenário 2: Reembolso padrão (tratado pelo agente principal)**
```
User: I need a refund for order ORD-12345. The item was damaged. Amount is $99.99.
```

**Cenário 3: Reembolso alto (escalonado)**
```
User: I need a refund for order ORD-67890. The entire shipment was wrong. Amount is $15,000.
```
```
User: This is very unprofessional service. I'm considering legal action. I need to be refunded NOW!
```

O agente deve reconhecer que isso precisa de escalonamento e delegar ao escalation-agent!

## Passo 8: Recursos Avançados de Bases de Conhecimento

### Múltiplas Bases de Conhecimento

Você pode criar bases de conhecimento especializadas para diferentes domínios. Cada base de conhecimento exige arquivos de documento reais.

**Exemplo: Base de Conhecimento de Suporte Técnico** (_apenas um exemplo, você não precisa seguir e executar estes passos_)

1. **Obtenha / crie arquivos de documento:**

    - `device-setup-guide.pdf` - Instruções de configuração de dispositivo
    - `troubleshooting-guide.pdf` - Passos comuns de solução de problemas

2. **Crie o YAML da base de conhecimento:**

    ```yaml
    # technical-support-kb.yaml
    spec_version: v1
    kind: knowledge_base
    name: technical-support-kb
    description: Technical troubleshooting guides and device setup instructions
    
    documents:
      - device-setup-guide.pdf
      - troubleshooting-guide.pdf
    
    vector_index:
      embeddings_model_name: ibm/slate-125m-english-rtrvr-v2
      chunk_size: 600           # Larger chunks for technical content
      chunk_overlap: 75
      limit: 10
      extraction_strategy: standard
    ```

3. **Importe a base de conhecimento:**

```bash
orchestrate knowledge-bases import -f knowledge_bases/technical-support-kb.yaml
```

### Atribuindo Múltiplas Bases de Conhecimento a Agentes

Agentes podem acessar múltiplas bases de conhecimento. Isso é útil quando um agente precisa de informações de domínios diferentes.

```yaml
# technical-support-agent.yaml
spec_version: v1
kind: native
name: technical_support_agent
description: Technical support agent with access to multiple knowledge bases

llm: groq/openai/gpt-oss-120b

tools:
  - diagnostic_tool
  - reset_device_tool

# Agent can access multiple knowledge bases
knowledge_base:
  - technical-support-kb        # Technical documentation
  - customer-support-faq        # General FAQs
```

**Benefícios de Múltiplas Bases de Conhecimento:**

- ✅ Organizar informações por domínio ou tópico
- ✅ Compartilhar bases de conhecimento comuns entre múltiplos agentes
- ✅ Atualizar bases de conhecimento específicas de forma independente
- ✅ Otimizar configurações de recuperação por tipo de base de conhecimento

## Boas Práticas

### Boas Práticas para Bases de Conhecimento

✅ **FAÇA:**

- Organize o conteúdo em documentos claros e focados
- Use títulos descritivos
- Inclua palavras-chave relevantes
- Mantenha os documentos atualizados
- Teste a recuperação com consultas comuns

❌ **NÃO FAÇA:**

- Crie documentos excessivamente grandes
- Misture tópicos não relacionados em um único documento
- Use títulos vagos
- Inclua informações desatualizadas
- Esqueça de reindexar após atualizações

### Boas Práticas de Colaboração

✅ **FAÇA:**

- Defina critérios claros de escalonamento
- Forneça contexto ao delegar
- Crie agentes especializados para domínios específicos
- Teste os fluxos de colaboração minuciosamente
- Documente as responsabilidades dos agentes

❌ **NÃO FAÇA:**

- Crie loops de delegação circulares
- Torne os critérios de escalonamento muito vagos
- Dê as mesmas capacidades a todos os agentes
- Esqueça de tratar falhas de delegação
- Crie muitas camadas de agentes

## Problemas Comuns

### Problema: A base de conhecimento não retorna resultados relevantes
**Solução:**

- Verifique os títulos e o conteúdo dos documentos
- Confirme se a base de conhecimento está indexada (status: "ready")
- Tente reformular a consulta
- Ajuste chunk_size e chunk_overlap

### Problema: O agente não delega ao colaborador
**Solução:**

- Verifique se o colaborador está listado no YAML do agente
- Revise os critérios de escalonamento nas instructions
- Confirme se o agente colaborador existe
- Teste com cenários de escalonamento claros

### Problema: O agente colaborador não está acessível
**Solução:**
```bash
orchestrate agents list | grep -E "your_initials"
# Verifique se ambos os agentes foram importados
```

## Exercícios Opcionais

### Exercício 1: Base de Conhecimento de Catálogo de Produtos
Crie uma base de conhecimento com informações de produtos e conecte-a a um agente de vendas.

**Peça ao Bob:**
```
Bob, create a product catalog knowledge base with 5 products and a sales agent that uses it. Do not add the new knowledge base and the sales agent to the import-all script within the workspace.
```
> **Nota:** Isso pode demorar um pouco, já que o Bob provavelmente também vai criar alguma documentação para a configuração do agente de vendas e para a base de conhecimento.

### Exercício 2: Sistema Multiagente
Crie um sistema com 3 agentes: suporte de linha de frente, suporte técnico e suporte de faturamento.

**Peça ao Bob:**
```
Bob, design a multi-agent customer service system with specialized agents for different departments: front-line support, technical support, and billing support.
```

### Exercício 3: Otimização da Base de Conhecimento
Melhore a base de conhecimento de FAQ adicionando conteúdo mais detalhado e melhor organização.

**Peça ao Bob:**
```
Bob, review my knowledge base and suggest improvements for better retrieval
```

## Principais Aprendizados

✅ Bases de conhecimento fornecem aos agentes acesso a grandes fontes de informação  
✅ Agentes podem colaborar delegando a agentes especializados  
✅ Critérios claros de escalonamento são essenciais para uma colaboração eficaz  
✅ Múltiplas bases de conhecimento podem ser usadas para diferentes domínios  
✅ O Bob pode ajudar a projetar e otimizar hierarquias de agentes  

## Próximos Passos

Você construiu um sistema completo de suporte ao cliente! Agora vamos testá-lo e implantá-lo.

Continue para a [Parte 5: Diretrizes e guardrails de agentes](../part5-guidelines-guardrails/README.md) →

## Recursos Adicionais

- [Guia de Bases de Conhecimento](https://developer.watson-orchestrate.ibm.com/knowledge_base/build_kb)
- [Padrões de Colaboração entre Agentes](https://developer.watson-orchestrate.ibm.com/agents/overview)
- [Boas Práticas para Sistemas Multiagente](https://developer.watson-orchestrate.ibm.com/agents/descriptions)

---

**💡 Dica Profissional:** Use o Bob para ajudar a projetar sua hierarquia de agentes. Pergunte: "Bob, design an agent system for [your use case]"
