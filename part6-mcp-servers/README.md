# Parte 6: MCP Servers - Conectando a Serviços de Backend

<p align="center">
  <img src="bobchestrate_part6.png" alt="Bobchestrate - Setup" width="700">
</p>

**Duração**: 25 minutos

**Dificuldade**: Intermediário

## Visão Geral

Nesta lição, você aprenderá como criar e usar **MCP (Model Context Protocol) servers** para conectar seus agentes do watsonx Orchestrate a serviços de backend. MCP servers fornecem uma forma padronizada de expor múltiplas ferramentas e recursos que os agentes podem usar.

### O Que Você Vai Aprender

- O que são os MCP servers e por que são úteis
- Como criar um MCP server simples em Python
- Como importar MCP servers para o watsonx Orchestrate
- Como usar ferramentas de MCP servers em seus agentes
- Boas práticas para o desenvolvimento de MCP servers

### O Que Você Vai Construir

Um **Product Catalog MCP Server** que fornece ferramentas para:

- Buscar produtos
- Obter detalhes de produtos
- Verificar estoque
- Obter recomendações de produtos

Depois, você vai conectar esse MCP server a um agente que pode ajudar clientes a navegar e encontrar produtos.

---

## O Que São MCP Servers?

**MCP (Model Context Protocol)** é um protocolo padronizado para conectar agentes de IA a ferramentas externas e fontes de dados. Pense nisso como um "toolkit" que empacota múltiplas ferramentas relacionadas.

### Por Que Usar MCP Servers?

**Benefícios:**

- 📦 **Empacota ferramentas relacionadas** - Agrupe ferramentas por domínio (ex.: todas as ferramentas relacionadas a produtos)
- 🔄 **Reutilizável entre agentes** - Um MCP server pode servir múltiplos agentes
- 🔌 **Integração fácil** - Um protocolo padrão torna a conexão simples
- 🛡️ **Lógica centralizada** - A lógica de backend fica em um único lugar
- 🚀 **Escalável** - Pode rodar localmente ou remotamente

**Quando Usar MCP Server vs. Ferramentas Individuais:**

| Use MCP Server Quando... | Use Ferramentas Individuais Quando... |
|------------------------|------------------------------|
| Você tem 3+ ferramentas relacionadas | Você tem 1-2 ferramentas simples |
| As ferramentas compartilham lógica de backend | As ferramentas são independentes |
| Você quer reutilizar entre agentes | A ferramenta é específica de um agente |
| Você precisa de atualizações centralizadas | A lógica da ferramenta é simples |

---

## Parte 1: Criando Seu Primeiro MCP Server

### Passo 1: Entendendo a Estrutura de um MCP Server

Um MCP server em Python tem esta estrutura básica:

```python
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent

# Create server instance
app = Server("my-server")

# Define tools using @app.list_tools()
@app.list_tools()
async def list_tools() -> list[Tool]:
    return [
        Tool(
            name="tool_name",
            description="What the tool does",
            inputSchema={
                "type": "object",
                "properties": {
                    "param": {"type": "string"}
                },
                "required": ["param"]
            }
        )
    ]

# Implement tool logic using @app.call_tool()
@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    if name == "tool_name":
        result = do_something(arguments["param"])
        return [TextContent(type="text", text=result)]

# Run the server
if __name__ == "__main__":
    import asyncio
    asyncio.run(stdio_server(app))
```
**Entendendo os Componentes:**

1. **Criação da Instância do Servidor**
    ```python
    app = Server("my-server")
    ```
    - Cria o MCP server com um nome único
    - Esse nome identifica seu servidor no toolkit do watsonx Orchestrate
    - Use nomes descritivos como "product-catalog" ou "customer-data"

2. **Definição de Ferramentas com `@app.list_tools()`**
    ```python
    @app.list_tools()
    async def list_tools() -> list[Tool]:
    ```
    - Esse decorator registra uma função que retorna as ferramentas disponíveis
    - O watsonx Orchestrate chama essa função para descobrir quais ferramentas seu servidor fornece
    - Cada objeto `Tool` define:
        - **name**: Identificador único da ferramenta (use snake_case)
        - **description**: Explicação clara do que a ferramenta faz (ajuda a LLM a decidir quando usá-la)
        - **inputSchema**: JSON Schema definindo os parâmetros obrigatórios e opcionais

3. **Estrutura do Input Schema**
    ```python
    inputSchema={
        "type": "object",
        "properties": {
            "param": {"type": "string"}
        },
        "required": ["param"]
    }
    ```
    - Define os parâmetros que sua ferramenta aceita
    - **properties**: Dicionário de nomes de parâmetros e seus tipos
    - **required**: Array com os nomes de parâmetros que devem ser fornecidos
    - Suporta os tipos: `string`, `number`, `boolean`, `array`, `object`

4. **Implementação da Ferramenta com `@app.call_tool()`**
    ```python
    @app.call_tool()
    async def call_tool(name: str, arguments: dict) -> list [TextContent]:
    ```
    - Esse decorator lida com a execução real da ferramenta
    - Recebe o `name` da ferramenta e os `arguments` vindos do watsonx Orchestrate
    - Deve retornar uma lista de objetos `TextContent` com os resultados
    - Use `if name == "tool_name"` para direcionar para a lógica correta da ferramenta

5. **Execução do Servidor**
    ```python
    if __name__ == "__main__":
        import asyncio
        asyncio.run(stdio_server(app))
    ```
    - Inicia o MCP server usando o transporte stdio (entrada/saída padrão)
    - Isso permite que o watsonx Orchestrate se comunique com seu servidor
    - O servidor roda como um subprocesso e troca mensagens JSON-RPC

**Conceitos-Chave:**

- **Async/Await**: MCP servers usam Python assíncrono para melhor performance
- **JSON-RPC**: Protocolo de comunicação entre o watsonx Orchestrate e seu servidor
- **Stdio Transport**: Mensagens são trocadas via streams de entrada/saída padrão
- **Tool Discovery**: A função `list_tools()` é chamada primeiro para descobrir as ferramentas disponíveis
- **Tool Execution**: A função `call_tool()` é chamada quando um agente precisa usar uma ferramenta


### Passo 2: Criar o Product Catalog MCP Server

Vamos construir um MCP server completo para operações de catálogo de produtos.

>**NOTA**: Você pode alternar seu chat do Bob para o modo **Code** para isso.

**💡 Peça ajuda ao Bob:**
```
Bob, create a file called product_catalog_server.py with an MCP server 
that provides tools for searching products, getting product details, 
checking inventory, and getting recommendations. Use mock data for now.
```

Ou crie você mesmo:

```python
# product_catalog_server.py
from mcp.server import Server
from mcp.server.stdio import stdio_server
from mcp.types import Tool, TextContent
import json

# Mock product database
PRODUCTS = {
    "LAPTOP-001": {
        "id": "LAPTOP-001",
        "name": "ProBook 15",
        "category": "Laptops",
        "price": 899.99,
        "stock": 15,
        "description": "15-inch professional laptop with 16GB RAM",
        "specs": {"ram": "16GB", "storage": "512GB SSD", "screen": "15.6 inch"}
    },
    "PHONE-001": {
        "id": "PHONE-001",
        "name": "SmartPhone X",
        "category": "Phones",
        "price": 699.99,
        "stock": 25,
        "description": "Latest smartphone with 5G connectivity",
        "specs": {"storage": "128GB", "camera": "48MP", "battery": "4500mAh"}
    },
    "TABLET-001": {
        "id": "TABLET-001",
        "name": "TabPro 10",
        "category": "Tablets",
        "price": 449.99,
        "stock": 8,
        "description": "10-inch tablet perfect for work and play",
        "specs": {"storage": "64GB", "screen": "10.1 inch", "battery": "8000mAh"}
    }
}

# Create MCP server
app = Server("product-catalog")

@app.list_tools()
async def list_tools() -> list[Tool]:
    """List all available tools in this MCP server."""
    return [
        Tool(
            name="search_products",
            description="Search for products by name, category, or keyword",
            inputSchema={
                "type": "object",
                "properties": {
                    "query": {
                        "type": "string",
                        "description": "Search query (product name, category, or keyword)"
                    },
                    "max_results": {
                        "type": "integer",
                        "description": "Maximum number of results to return",
                        "default": 10
                    }
                },
                "required": ["query"]
            }
        ),
        Tool(
            name="get_product_details",
            description="Get detailed information about a specific product",
            inputSchema={
                "type": "object",
                "properties": {
                    "product_id": {
                        "type": "string",
                        "description": "The unique product ID"
                    }
                },
                "required": ["product_id"]
            }
        ),
        Tool(
            name="check_inventory",
            description="Check if a product is in stock and get quantity",
            inputSchema={
                "type": "object",
                "properties": {
                    "product_id": {
                        "type": "string",
                        "description": "The unique product ID"
                    }
                },
                "required": ["product_id"]
            }
        ),
        Tool(
            name="get_recommendations",
            description="Get product recommendations based on a category or product",
            inputSchema={
                "type": "object",
                "properties": {
                    "category": {
                        "type": "string",
                        "description": "Product category (e.g., Laptops, Phones, Tablets)"
                    },
                    "max_results": {
                        "type": "integer",
                        "description": "Maximum number of recommendations",
                        "default": 3
                    }
                },
                "required": ["category"]
            }
        )
    ]

@app.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    """Handle tool calls and return results."""
    
    if name == "search_products":
        query = arguments["query"].lower()
        max_results = arguments.get("max_results", 10)
        
        # Search products
        results = []
        for product in PRODUCTS.values():
            if (query in product["name"].lower() or 
                query in product["category"].lower() or
                query in product["description"].lower()):
                results.append({
                    "id": product["id"],
                    "name": product["name"],
                    "category": product["category"],
                    "price": product["price"],
                    "in_stock": product["stock"] > 0
                })
        
        results = results[:max_results]
        return [TextContent(
            type="text",
            text=json.dumps({"results": results, "count": len(results)}, indent=2)
        )]
    
    elif name == "get_product_details":
        product_id = arguments["product_id"]
        
        if product_id not in PRODUCTS:
            return [TextContent(
                type="text",
                text=json.dumps({"error": f"Product {product_id} not found"})
            )]
        
        product = PRODUCTS[product_id]
        return [TextContent(
            type="text",
            text=json.dumps(product, indent=2)
        )]
    
    elif name == "check_inventory":
        product_id = arguments["product_id"]
        
        if product_id not in PRODUCTS:
            return [TextContent(
                type="text",
                text=json.dumps({"error": f"Product {product_id} not found"})
            )]
        
        product = PRODUCTS[product_id]
        inventory = {
            "product_id": product_id,
            "product_name": product["name"],
            "in_stock": product["stock"] > 0,
            "quantity": product["stock"],
            "status": "Available" if product["stock"] > 5 else "Low Stock" if product["stock"] > 0 else "Out of Stock"
        }
        return [TextContent(
            type="text",
            text=json.dumps(inventory, indent=2)
        )]
    
    elif name == "get_recommendations":
        category = arguments["category"]
        max_results = arguments.get("max_results", 3)
        
        # Get products in category
        recommendations = [
            {
                "id": p["id"],
                "name": p["name"],
                "price": p["price"],
                "description": p["description"]
            }
            for p in PRODUCTS.values()
            if p["category"].lower() == category.lower()
        ][:max_results]
        
        return [TextContent(
            type="text",
            text=json.dumps({"recommendations": recommendations, "count": len(recommendations)}, indent=2)
        )]
    
    else:
        return [TextContent(
            type="text",
            text=json.dumps({"error": f"Unknown tool: {name}"})
        )]

# Run the server
if __name__ == "__main__":
    import asyncio
    asyncio.run(stdio_server(app))
```

### Passo 3: Criar o Arquivo de Requirements (o Bob provavelmente já criou 😊)

Certifique-se de ter um arquivo `requirements.txt` no seu workspace e que ele tenha a dependência do **mcp**:

```txt
mcp>=1.0.0
```

### Passo 4: Testar Seu MCP Server Localmente

Antes de importar para o watsonx Orchestrate, teste-o localmente:

```bash
# Install dependencies
pip install -r requirements.txt # This might run for a while, do not interrupt

# Run the server (it will wait for input)
python product_catalog_server.py
```

O servidor roda em modo stdio, aguardando mensagens JSON-RPC. Você pode agora testá-lo, claro, com o MCP inspector (https://modelcontextprotocol.io/docs/tools/inspector), mas aqui está um script simples que você também pode usar:


**Baixe o script de teste**: [simple_test.py](./simple_test.py)

Execute o teste em um <ins>**novo terminal**</ins> (deixe o servidor rodando no outro terminal):

```bash
python simple_test.py
```
Ele mostrará a resposta do servidor e concluirá os achados:

<img src="images/image.png" alt="test results" width="550px">

Agora você pode fechar o novo terminal e parar o servidor no outro terminal com `Ctrl+C`.

---

## Parte 2: Importando o MCP Server para o watsonx Orchestrate

### Passo 1: Criar a Especificação do MCP Server

Crie `product-catalog-toolkit.yaml`:

**💡 Peça ao Bob:**

>**NOTA**: Antes de consultar o Bob, verifique sua pasta **toolkit** e garanta que o Bob ainda não criou nenhum arquivo yaml nela. Se já tiver criado, remova-o para evitar confusão.

>**NOTA2**: Volte o modo de chat do Bob para **WXO Agent Architect**.

```
Bob, create a YAML file called product-catalog-toolkit.yaml that 
specifies the MCP server configuration for importing into watsonx Orchestrate.
```

Depois que o Bob terminar, você deverá ver o arquivo YAML criado na sua pasta **toolkits**.

```yaml
spec_version: v1
kind: mcp
name: product-catalog
description: Product catalog MCP server providing search, details, inventory, and recommendations
command: python3 product_catalog_server.py
env: []
tools:
  - "*"
package_root: .
```

### Passo 2: Importar o MCP Server

Use a CLI do watsonx Orchestrate para importar:

**IMPORTANTE: Como estamos usando um ambiente compartilhado, adicione novamente suas iniciais como sufixo no nome do toolkit. Isso evita conflitos de nomes. Por exemplo, se suas iniciais forem "JKJ", o nome deve ser "product-catalog-JKJ". Lembre-se de salvar as alterações no arquivo.**

**TAMBÉM IMPORTANTE: Certifique-se de que o arquivo Python que implementa o MCP server - product_catalog_server.py - também esteja na pasta <ins>toolkit</ins>, caso contrário a importação falhará.**

```bash
# Import the MCP server as a toolkit
orchestrate toolkits import -f toolkits/product-catalog-toolkit.yaml
```

Ou use o Bob:
```
Bob, import the product-catalog-toolkit.yaml MCP server into the active wxO environment. Use the python .venv in the workspace.
```

### Passo 3: Verificar a Importação

Liste os toolkits para confirmar:

```bash
orchestrate toolkits list | grep -E "<your_initials>", e.g. orchestrate toolkits list | grep -E "JKJ"
```

Você deve ver `product-catalog` na lista com as 4 ferramentas.

<img src="images/image-1.png" alt="MCP servers listing" width="750px">

---

## Parte 3: Usando Ferramentas do MCP Server em um Agente

### Passo 1: Criar o Agente Product Assistant

Crie `product-assistant-agent.yaml`:

```yaml
spec_version: v1
kind: native
name: product_assistant
title: Product Assistant
description: Helps customers find and learn about products

instructions: |
  You are a helpful product assistant for an electronics store.
  
  Your responsibilities:
  - Help customers search for products
  - Provide detailed product information
  - Check product availability and inventory
  - Suggest relevant product recommendations
  
  Guidelines:
  - Always be friendly and helpful
  - Provide accurate product information
  - If a product is out of stock, suggest alternatives
  - Use the search tool to find products based on customer needs
  - Provide recommendations when customers are unsure
  
  When customers ask about products:
  1. Use search_products to find relevant items
  2. Use get_product_details for specific information
  3. Use check_inventory to verify availability
  4. Use get_recommendations to suggest alternatives

tools:
  - <toolkit_name>:search_products
  - <toolkit_name>:get_product_details
  - <toolkit_name>:check_inventory
  - <toolkit_name>:get_recommendations

llm: groq/openai/gpt-oss-120b
```

**💡 Peça ao Bob:**
```
Bob, create an agent YAML file that uses the product-catalog MCP server tools to help customers find and learn about products.
```

O Bob deve colocar o arquivo YAML do agente criado no diretório `agents` e fornecer um resumo do que foi feito. Observe o Bob escolhendo o toolkit correto e fornecendo uma descrição clara do propósito do agente.

<img src="images/image-2.png" alt="Agent creation" width="400px">

### Passo 2: Importar o Agente

**IMPORTANTE: Como estamos usando um ambiente compartilhado, adicione novamente suas iniciais como sufixo no nome do agente no arquivo yaml. Isso evita conflitos de nomes. Por exemplo, se suas iniciais forem "JKJ", o nome deve ser "product_catalog_agent_JKJ". Lembre-se de salvar as alterações no arquivo antes de importá-lo.**

```bash
# Note that your agent might have been named differently
orchestrate agents import -f agents/product-catalog-agent.yaml
```

### Passo 3: Testar o Agente

Teste com várias consultas:

```bash
# Search for products
orchestrate chat ask --agent-name product_catalog_agent_<your_initials> "Show me the gaming products you have"

# And when the agent chat is open:
"Tell me about LAPTOP-001"

# Check inventory
"Is the SmartPhone X in stock?"

# Get recommendations
"What accessories do you recommend?"
```

>**NOTA**: Você pode não ter todos os produtos no banco de dados fictício, então seu agente pode responder dizendo que não tem aquele produto específico. Você pode conferir os dados fictícios olhando o arquivo `product-catalog-server.py` na pasta toolkits.

---

## Parte 4: Importando MCP Servers Existentes

Em cenários do mundo real, você frequentemente vai querer se conectar a **MCP servers já existentes** em vez de construir o seu próprio. O ecossistema MCP tem uma coleção crescente de servidores pré-construídos para serviços e APIs populares.

### Por Que Usar MCP Servers Existentes?

**Benefícios:**

- ⚡ **Integração mais rápida** - Não é necessário construir do zero
- 🔧 **Mantido pela comunidade** - Atualizações e correções de bugs regulares
- 📚 **Bem documentado** - Padrões e exemplos estabelecidos
- 🌐 **Ampla cobertura** - Servidores para muitos serviços populares

### Encontrando MCP Servers

**Fontes populares:**

- [MCP Servers Repository](https://github.com/modelcontextprotocol/servers) - Coleção oficial
- [NPM Registry](https://www.npmjs.com/search?q=keywords:mcp-server) - MCP servers em Node.js
- [PyPI](https://pypi.org/search/?q=mcp+server) - MCP servers em Python
- Repositórios e documentação da comunidade

### Exemplo: Importando um MCP Server Remoto

Vamos nos conectar a um MCP server remoto já existente. Usaremos o **watsonx Orchestrate Documentation MCP Server** como exemplo.

**IMPORTANTE: Novamente, como estamos todos usando o mesmo tenant SaaS do wxO, adicione suas iniciais ao nome do MCP server para evitar conflitos.**

#### Passo 1: Adicionar o MCP Server Remoto pela CLI

```bash
# Import the watsonx Orchestrate docs MCP server
orchestrate toolkits add \
  --kind mcp \
  --name wxo-docs-<your_initials> \
  --description "Search watsonx Orchestrate documentation" \
  --url "https://developer.watson-orchestrate.ibm.com/mcp" \
  --transport streamable_http \
  --tools "*"
```

**Parâmetros principais:**

- `--url`: O endpoint do servidor remoto
- `--transport`: Protocolo (`sse` ou `streamable_http`)
- `--tools`: Quais ferramentas importar (`"*"` para todas, ou uma lista separada por vírgulas)

#### Passo 2: Importar a Partir de um Arquivo YAML

Alternativamente, crie um arquivo YAML para facilitar a manutenção:

```yaml
spec_version: v1
kind: mcp
name: wxo-docs-<your_initials>
description: Search watsonx Orchestrate documentation
transport: streamable_http
server_url: https://developer.watson-orchestrate.ibm.com/mcp
tools:
  - "*"
```

Depois importe-o:

```bash
orchestrate toolkits import -f toolkits/wxo-docs-toolkit.yaml
```

#### Passo 3: Verificar a Importação

```bash
# List all toolkits with details
orchestrate toolkits list -v | grep wxo-docs

# Or list all tools to see the imported tools
orchestrate tools list | grep wxo-docs
```

### Exemplo: Importando do NPM/PyPI

Muitos MCP servers são publicados como pacotes. Veja como importá-los:

#### Do NPM (Node.js)

```bash
# Example: Import a weather MCP server from NPM
orchestrate toolkits add \
  --kind mcp \
  --name weather \
  --description "Get weather information" \
  --command "npx -y @example/weather-mcp-server" \
  --tools "*"
```

#### Do PyPI (Python)

```bash
# Example: Import a database MCP server from PyPI
orchestrate toolkits add \
  --kind mcp \
  --name database \
  --description "Database operations" \
  --command "uvx database-mcp-server" \
  --tools "*"
```

### Importando com Autenticação

Muitos MCP servers externos exigem autenticação. Veja como lidar com isso:

#### Passo 1: Criar a Conexão

```bash
# Add connection for the MCP server
orchestrate connections add -a external-api

# Configure for both environments
for env in draft live; do
    orchestrate connections configure -a external-api \
      --env $env \
      --type team \
      --kind key_value
    
    orchestrate connections set-credentials -a external-api \
      --env $env \
      --entries '{"API_KEY": "your-api-key-here"}'
done
```

#### Passo 2: Importar com a Conexão

```bash
# Import MCP server with authentication
orchestrate toolkits add \
  --kind mcp \
  --name external-service \
  --description "External service integration" \
  --url "https://api.external-service.com/mcp" \
  --transport streamable_http \
  --tools "*" \
  --app-id external-api
```

Ou em YAML:

```yaml
spec_version: v1
kind: mcp
name: external-service
description: External service integration
transport: streamable_http
server_url: https://api.external-service.com/mcp
tools:
  - "*"
connections:
  - external-api
```

### Usando MCP Servers Importados em Agentes

Depois de importados, use as ferramentas exatamente como qualquer outro toolkit:

```yaml
kind: native
name: documentation_helper
title: Documentation Helper
description: Helps users find information in watsonx Orchestrate docs

instructions: |
  You help users find information in the watsonx Orchestrate documentation.
  Use the search tool to find relevant documentation pages.

tools:
  - wxo-docs:search_ibm_watsonx_orchestrate_adk
  - wxo-docs:get_page_ibm_watsonx_orchestrate_adk

llm: groq/openai/gpt-oss-120b
```

### Boas Práticas para MCP Servers Externos

✅ **FAÇA:**

- Teste o servidor localmente antes de importar (se possível)
- Revise a documentação do servidor para saber quais credenciais são necessárias
- Use nomes específicos de ferramentas em vez de `"*"` para melhor controle
- Configure a autenticação adequada para uso em produção
- Monitore a disponibilidade do servidor e os tempos de resposta

❌ **NÃO FAÇA:**

- Importar MCP servers não confiáveis sem revisão
- Fixar credenciais diretamente nos arquivos YAML
- Importar todas as ferramentas se você só precisa de algumas
- Pular os testes no ambiente draft antes

### MCP Servers Externos Comuns

Aqui estão alguns MCP servers populares que você pode querer usar:

| Servidor | Propósito | Transporte | Pacote |
|--------|---------|-----------|---------|
| GitHub Copilot | Integração com GitHub | streamable_http | Remoto |
| Tavily | Busca na web | sse/streamable_http | NPM/PyPI |
| Brave Search | Busca na web | sse | Remoto |
| Filesystem | Operações de arquivo | stdio | NPM/PyPI |
| PostgreSQL | Consultas de banco de dados | stdio | NPM/PyPI |

### Solução de Problemas com MCP Servers Externos

**Problema: Timeout de conexão**

- Verifique se a URL do servidor está correta e acessível
- Verifique a conectividade de rede
- Verifique se a autenticação é necessária

**Problema: Ferramentas não aparecem**

- Verifique se o servidor está rodando e respondendo
- Verifique se ferramentas específicas precisam ser listadas em vez de `"*"`
- Revise os logs do servidor em busca de erros

**Problema: Falhas de autenticação**

- Verifique se as credenciais estão configuradas corretamente
- Verifique se o nome da conexão corresponde ao YAML do toolkit
- Garanta que o tipo de conexão seja `key_value` para servidores remotos

---

## Parte 5: Recursos Avançados de MCP Server

### Adicionando Autenticação

Para MCP servers que precisam acessar APIs autenticadas:

```yaml
spec_version: v1
kind: mcp
name: product-catalog
description: Product catalog with authentication
command: python product_catalog_server.py
package_root: ./
tools:
  - "*"
connections:
  - product-api-credentials  # Connection for API credentials
```

Em seguida, crie uma conexão:

```bash
# Add the connection
orchestrate connections add -a product-api-credentials

# Configure it for each environment
for env in draft live; do
    orchestrate connections configure -a product-api-credentials \
      --env $env \
      --type team \
      --kind key_value
    
    orchestrate connections set-credentials -a product-api-credentials \
      --env $env \
      --entries '{"API_KEY": "your-api-key", "API_URL": "https://api.example.com"}'
done
```

### Usando Variáveis de Ambiente no MCP Server

Acesse as credenciais no seu MCP server:

```python
import os

API_KEY = os.getenv("API_KEY")
API_URL = os.getenv("API_URL")

# Use in your tool implementations
async def call_tool(name: str, arguments: dict):
    if name == "search_products":
        # Use API_KEY and API_URL to call real backend
        response = await call_backend_api(API_URL, API_KEY, arguments)
        return [TextContent(type="text", text=response)]
```

### MCP Servers Remotos

Você também pode implantar MCP servers remotamente e se conectar via HTTP:

```yaml
spec_version: v1
kind: mcp
name: product-catalog-remote
description: Remote product catalog service
transport: streamable_http
server_url: https://your-mcp-server.example.com/mcp
tools:
  - "*"
connections:
  - api-auth  # For authentication to remote server
```

**NOTA:** MCP servers remotos suportam dois protocolos de transporte:

- `sse` - Server-Sent Events
- `streamable_http` - Streamable HTTP

Para servidores remotos, apenas conexões `key_value` são suportadas para autenticação.

---

## Parte 6: Boas Práticas

### 1. Design de Ferramentas

✅ **FAÇA:**

- Mantenha as ferramentas focadas e com propósito único
- Forneça nomes de ferramentas claros e descritivos
- Inclua descrições detalhadas
- Use um JSON schema adequado para os parâmetros
- Retorne respostas JSON estruturadas

❌ **NÃO FAÇA:**

- Criar ferramentas excessivamente complexas
- Usar nomes de ferramentas vagos
- Pular as descrições de parâmetros
- Retornar texto não estruturado

### 2. Tratamento de Erros

Sempre trate erros de forma adequada envolvendo a lógica da ferramenta em um bloco try-except:

```python
@app.call_tool()
async def call_tool(name: str, arguments: dict):
    try:
        if name == "my_tool":
            # Tool logic here
            result = process_request(arguments)
            return [TextContent(type="text", text=json.dumps(result))]
        else:
            return [TextContent(
                type="text",
                text=json.dumps({"error": f"Unknown tool: {name}"})
            )]
    except Exception as e:
        return [TextContent(
            type="text",
            text=json.dumps({"error": f"Server error: {str(e)}"})
        )]
```

**Boas práticas:**

- Envolva todo o corpo da função em um bloco try-except
- Retorne erros como JSON com uma chave "error" para manter a consistência
- Trate explicitamente nomes de ferramentas desconhecidos
- Use um handler genérico de Exception para evitar que o servidor trave

### 3. Performance

- Faça cache de dados acessados com frequência
- Use operações assíncronas para I/O
- Implemente timeouts para chamadas externas
- Retorne resultados paginados para conjuntos de dados grandes

### 4. Segurança

- Valide todas as entradas
- Sanitize dados fornecidos pelo usuário
- Use variáveis de ambiente para segredos
- Implemente rate limiting se necessário
- Registre acessos para trilhas de auditoria

### 5. Documentação

Documente seu MCP server:

```python
"""
Product Catalog MCP Server

Provides tools for product search, details, inventory, and recommendations.

Tools:
- search_products: Search for products by keyword
- get_product_details: Get detailed product information
- check_inventory: Check product availability
- get_recommendations: Get product recommendations

Environment Variables:
- API_KEY: Backend API key (optional)
- API_URL: Backend API URL (optional)
"""
```

---

## Parte 7: Exercícios

### Exercício 1: Adicionar Uma Nova Ferramenta (Fácil)

Adicione uma ferramenta `get_product_price` ao MCP server que retorna apenas o preço de um produto.

**💡 Peça ajuda ao Bob:**
```
Bob, add a new tool called get_product_price to the product_catalog_server.py 
that takes a product_id and returns just the price.
```

### Exercício 2: Aprimorar a Busca (Médio)

Melhore a ferramenta `search_products` para suportar:

- Filtragem por faixa de preço
- Filtragem por categoria
- Ordenação por preço ou nome

### Exercício 3: Adicionar Carrinho de Compras (Avançado)

Crie um novo MCP server chamado `shopping-cart` com ferramentas para:

- Adicionar itens ao carrinho
- Remover itens do carrinho
- Visualizar o conteúdo do carrinho
- Calcular o total do carrinho

Em seguida, crie um agente que use os toolkits `product-catalog` e `shopping-cart` juntos.

---

## Parte 8: Problemas Comuns

### Problema: O MCP Server Não Inicia

**Sintomas**: A importação falha ou as ferramentas não aparecem

**Soluções:**

1. Verifique a versão do Python (3.11+)
2. Verifique se o pacote `mcp` está instalado
3. Teste o servidor localmente primeiro
4. Verifique se há erros de sintaxe no código do servidor

### Problema: As Ferramentas Não Funcionam

**Sintomas**: O agente não consegue chamar as ferramentas ou recebe erros

**Soluções:**

1. Verifique se o toolkit foi importado: `orchestrate toolkit list`
2. Verifique se o YAML do agente inclui o toolkit na seção `toolkits:`
3. Revise se o input schema da ferramenta corresponde ao que o agente envia
4. Verifique os logs do servidor em busca de erros

### Problema: Erros de Autenticação

**Sintomas**: As ferramentas falham ao acessar APIs de backend

**Soluções:**

1. Verifique se a conexão foi criada e configurada
2. Verifique se as credenciais estão configuradas corretamente
3. Garanta que o `app_id` no YAML do toolkit corresponda ao nome da conexão
4. Teste as credenciais da API de forma independente

---

## Parte 9: Resumo

Nesta lição, você aprendeu:

✅ O que são os MCP servers e seus benefícios
✅ Como criar um MCP server em Python
✅ Como definir ferramentas com schemas adequados
✅ Como importar MCP servers para o watsonx Orchestrate
✅ Como usar ferramentas de MCP servers em agentes
✅ Boas práticas para o desenvolvimento de MCP servers

### Principais Conclusões

1. **MCP servers empacotam ferramentas relacionadas** - Agrupe ferramentas por domínio para uma melhor organização
2. **Protocolo padrão** - Integração fácil com o watsonx Orchestrate
3. **Reutilizável** - Um MCP server pode servir múltiplos agentes
4. **Flexível** - Pode rodar localmente ou remotamente
5. **Seguro** - Use conexões para autenticação

### Próximos Passos

- Complete os exercícios para reforçar o aprendizado
- Tente se conectar a uma API de backend real
- Explore a implantação remota de MCP servers
- Construa MCP servers para seus próprios casos de uso

---

## Recursos Adicionais

- [MCP Protocol Specification](https://modelcontextprotocol.io/)
- [watsonx Orchestrate Toolkit Documentation](https://developer.watson-orchestrate.ibm.com/tools/toolkits/)
- [Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk)
- [MCP Server Examples](https://github.com/modelcontextprotocol/servers)

---

**Pronto para a próxima lição?** Vá para [Part 7: Agent Evaluations & Red-Teaming](../part7-agent-evaluation/README.md) para aprender como avaliar e proteger seus agentes! 🚀
