# Parte 3: Adicionando Ferramentas Personalizadas

<p align="center">
  <img src="bobchestrate_part3.png" alt="Bobchestrate - Setup" width="700">
</p>

**Duração:** 30 minutos  

**Objetivo:** Criar ferramentas Python personalizadas que seus agentes podem usar para executar ações

## O Que Você Vai Aprender

- Como criar ferramentas Python para o watsonx Orchestrate
- Estrutura de ferramentas e boas práticas
- Conectar ferramentas a agentes
- Usar o Bob para gerar e depurar ferramentas

## Por Que Ferramentas Personalizadas?

Ferramentas estendem as capacidades do seu agente para além da conversa. Elas permitem que os agentes:

- 🔍 Consultem bancos de dados e APIs
- 📊 Processem e analisem dados
- 📝 Criem e modifiquem arquivos
- 🔧 Executem cálculos e transformações
- 🌐 Se integrem com sistemas externos

## Estrutura de uma Ferramenta

Uma ferramenta Python do watsonx Orchestrate tem esta estrutura:

```python
from ibm_watsonx_orchestrate.agent_builder.tools import tool

@tool
def my_tool(param1: str) -> dict:
    """Tool description that helps the agent understand when to use it.
    
    Args:
        param1 (str): What this parameter is for
        
    Returns:
        dict: The result of the tool execution
    """
    # Your code here
    return {
        "result": "success",
        "data": "your result"
    }
```

**Alternativa: usando o parâmetro description do decorator:**

```python
from ibm_watsonx_orchestrate.agent_builder.tools import tool

@tool(
    name="my_custom_tool",
    description="Tool description that helps the agent understand when to use it"
)
def my_tool(param1: str) -> dict:
    """
    Args:
        param1 (str): What this parameter is for
        
    Returns:
        dict: The result of the tool execution
    """
    # Your code here
    return {
        "result": "success",
        "data": "your result"
    }
```

**Pontos-chave:**

- Use o decorator `@tool` para definir ferramentas
- O nome da ferramenta usa por padrão o nome da função (ou especifique com `@tool(name="custom_name")`)
- A descrição pode ser fornecida de duas formas:
  - **Via docstring** (recomendado): Extraída da docstring da função
  - **Via parâmetro do decorator**: Passada diretamente ao decorator como `@tool(description="Your description here")`
- Os tipos e descrições dos parâmetros vêm das type hints e da seção Args da docstring
- É necessário usar docstrings no estilo Google para a documentação correta dos parâmetros quando se usa a abordagem via docstring
- O decorator `@tool` também aceita outros parâmetros opcionais, como `expect_credentials`, para ferramentas que exigem autenticação

> 📖 **Referência:** Para detalhes completos sobre o decorator `@tool` e seus parâmetros, veja a documentação [Authoring Python-Based Tools](https://developer.watson-orchestrate.ibm.com/tools/create_tool#authoring-python-based-tools).

## Passo 1: Criar uma Ferramenta de Status de Pedido

Vamos criar uma ferramenta que verifica o status de um pedido (simulado para este workshop).

### Pergunte ao Bob:
```
Bob, create a Python tool for watsonx Orchestrate that checks order status. It should take an order_id parameter and return mock order information including status, items, and delivery date.
```

Ou crie manualmente:

```python
# order_status_tool.py
from ibm_watsonx_orchestrate.agent_builder.tools import tool
from datetime import datetime, timedelta
import random

@tool
def check_order_status(order_id: str) -> dict:
    """
    Retrieves the current status and details of a customer order by order ID.
    Use this when customers ask about their order status, delivery date, or order details.
    
    Args:
        order_id (str): The unique order identifier (e.g., ORD-12345)
        
    Returns:
        dict: Dictionary with order details including status, items, dates, and tracking
    """
    # Validate order ID format
    if not order_id.startswith("ORD-"):
        return {
            "success": False,
            "error": "Invalid order ID format. Must start with 'ORD-'"
        }
    
    # Simulate order lookup
    statuses = ["Processing", "Shipped", "Out for Delivery", "Delivered"]
    status = random.choice(statuses)
    
    # Generate mock order data
    order_date = datetime.now() - timedelta(days=random.randint(1, 10))
    delivery_date = order_date + timedelta(days=random.randint(3, 7))
    
    items = [
        {"name": "Laptop", "quantity": 1, "price": 999.99},
        {"name": "Mouse", "quantity": 1, "price": 29.99},
        {"name": "Keyboard", "quantity": 1, "price": 79.99}
    ]
    
    total = sum(item["price"] * item["quantity"] for item in items)
    
    return {
        "success": True,
        "order_id": order_id,
        "status": status,
        "order_date": order_date.strftime("%Y-%m-%d"),
        "estimated_delivery": delivery_date.strftime("%Y-%m-%d"),
        "items": items,
        "total": f"${total:.2f}",
        "tracking_number": f"TRK{random.randint(100000, 999999)}"
    }
```

## Passo 2: Criar uma Ferramenta de Processamento de Reembolso

Agora vamos criar uma ferramenta que processa solicitações de reembolso.

### Pergunte ao Bob:
```
Bob, create a Python tool that processes refund requests. It should take order_id, reason, and amount parameters, validate them, and return a refund confirmation.
```
Um exemplo do que o Bob pode criar:
```python
# refund_tool.py
from ibm_watsonx_orchestrate.agent_builder.tools import tool
from datetime import datetime
import random

@tool
def process_refund(order_id: str, reason: str, amount: float) -> dict:
    """
    Processes a refund request for a customer order.
    Use this when customers request refunds or returns.
    
    Args:
        order_id (str): The order ID to refund (format: ORD-XXXXX)
        reason (str): Reason for the refund request (must be at least 10 characters)
        amount (float): Refund amount in dollars (must be positive and under $10,000)
        
    Returns:
        dict: Refund confirmation details including refund ID, status, and processing time
    """
    # Validation
    if not order_id.startswith("ORD-"):
        return {
            "success": False,
            "error": "Invalid order ID format"
        }
    
    if amount <= 0:
        return {
            "success": False,
            "error": "Refund amount must be greater than 0"
        }
    
    if amount > 10000:
        return {
            "success": False,
            "error": "Refund amount exceeds maximum. Please contact manager.",
            "requires_approval": True
        }
    
    if not reason or len(reason) < 10:
        return {
            "success": False,
            "error": "Please provide a detailed reason (at least 10 characters)"
        }
    
    # Process refund (simulated)
    refund_id = f"REF-{random.randint(10000, 99999)}"
    processing_time = "3-5 business days"
    
    return {
        "success": True,
        "refund_id": refund_id,
        "order_id": order_id,
        "amount": f"${amount:.2f}",
        "reason": reason,
        "status": "Approved",
        "processing_time": processing_time,
        "refund_method": "Original payment method",
        "confirmation_date": datetime.now().strftime("%Y-%m-%d %H:%M:%S")
    }
```

>NOTA: Você pode ver o Bob criando também testes para as ferramentas e alguma documentação relacionada às ferramentas. Se for esse o caso, sinta-se à vontade para explorar esses arquivos também.

## Passo 3: Importar Suas Ferramentas

### IMPORTANTE: Como os participantes do workshop estarão usando o mesmo ambiente watsonx Orchestrate, RENOMEIE os _nomes das suas ferramentas_ (nomes de função) dentro dos arquivos python das ferramentas, adicionando suas iniciais como sufixo. LEMBRE-SE de salvar suas alterações! ###

>Por exemplo, `def check_order_status` se torna `def check_order_status_JKJ`. Certifique-se de usar o mesmo sufixo para todas as suas ferramentas.

<img src="images/image-1.png" alt="" width="450px">

⬇︎

<img src="images/image.png" alt="" width="480px">

Perceba que agora, como o Bob está usando a regra de desenvolvimento personalizada do wxO, as ferramentas ficam armazenadas no diretório _**tools**_.

Importe as ferramentas para o watsonx Orchestrate:

```bash
orchestrate tools import -k python -f tools/check_order_status.py
orchestrate tools import -k python -f tools/process_refund.py
```

>NOTA: O nome dos arquivos python - quando o Bob os gera - pode ser diferente do que é mostrado aqui. Use os nomes de arquivo como o Bob os criou para você.

💡 OU peça ao Bob para fazer isso por você:

```bash
Import the created tools to my active wxO environment
```


Se você ver mensagens [WARNING], está tudo bem. Elas são causadas por um bug do Langchain na análise de docstrings.

Verifique se elas foram importadas:
```
orchestrate tools list | grep -E "<your_initials>", for example: orchestrate tools list | grep -E "JKJ"
```

Você deve ver suas ferramentas listadas!

## Passo 4: Criar um Agente de Suporte ao Cliente com Ferramentas

Agora crie um agente que use essas ferramentas. Você pode usar a definição abaixo - ela também foi criada pelo Bob.

1. Crie um novo arquivo `customer-support-agent.yaml` no diretório `agents` do seu workspace. O diretório deve ter sido criado pelo Bob quando ele criou as ferramentas. Se não, crie-o manualmente.
2. Copie o conteúdo abaixo para o arquivo e salve-o.


Você também pode criar sua própria definição de agente, se preferir.

## IMPORTANTE: Certifique-se de alterar os nomes das ferramentas na definição do agente para corresponder aos nomes das ferramentas que você importou! TAMBÉM adicione o sufixo com suas iniciais ao nome do agente! ###

```yaml
# customer-support-agent.yaml
spec_version: v1
kind: native
name: customer_support_agent_<your_initials_here>
description: A customer support agent that can check orders and process refunds

instructions: |
  You are a helpful customer support agent for an e-commerce company.
  
  Your capabilities:
  - Check order status using the check_order_status tool
  - Process refund requests using the process_refund tool
  - Answer general customer service questions
  
  When a customer asks about their order:
  1. Ask for their order ID if they haven't provided it
  2. Use the check_order_status tool to get order details
  3. Present the information clearly and helpfully
  
  When processing refunds:
  1. Confirm the order ID
  2. Ask for the reason if not provided
  3. Confirm the refund amount
  4. Use the process_refund tool to process the request
  5. Provide the refund confirmation details
  
  Always be professional, empathetic, and helpful. If you encounter errors,
  explain them clearly and offer alternatives.

llm: groq/openai/gpt-oss-120b

# Specify which tools this agent can use
tools:
  - check_order_status_<your_initials_here>
  - process_refund_<your_initials_here>

```

Importe o agente:
```bash
orchestrate agents import -f agents/customer-support-agent.yaml
```

## Passo 5: Testar Seu Agente com Ferramentas

Teste o agente:

```bash
orchestrate chat ask -n customer_support_agent_<your_initials_here>
```

Experimente estes cenários de teste:

**Cenário 1: Verificar Status do Pedido**
```
User: Can you check the status of order ORD-12345?
```

O agente deve chamar a ferramenta `check_order_status` e apresentar os resultados.

**Cenário 2: Processar Reembolso**
```
User: I need to request a refund for order ORD-12345
Agent: [asks for reason]
User: The product arrived damaged
Agent: [provides you with the refund amount / asks for confirmation]
User: $99.99
```

O agente deve chamar a ferramenta `process_refund` e fornecer a confirmação.

**Cenário 3: Tratamento de Erros**
```
User: Check order status for ABC123
```

O agente deve tratar o ID de pedido inválido de forma adequada.

## Passo 6: Depurar Problemas nas Ferramentas

Se suas ferramentas não estiverem funcionando, peça ajuda ao Bob:

```
Bob, my agent isn't calling the check_order_status tool. Here's the agent YAML and tool code: [paste code]
```

Problemas comuns:<br>
- Incompatibilidade de nome da ferramenta entre o YAML do agente e a definição da ferramenta<br>
- Descrições de parâmetros ausentes ou incorretas<br>
- Ferramenta não importada com sucesso<br>
- As instruções do agente não mencionam quando usar a ferramenta

## Boas Práticas para Ferramentas

### ✅ FAÇA:
- Forneça nomes de ferramentas claros e descritivos
- Escreva descrições detalhadas dos parâmetros
- Inclua validação de entrada
- Retorne respostas estruturadas e consistentes
- Trate erros de forma adequada
- Adicione mensagens de erro úteis

### ❌ NÃO FAÇA:
- Usar descrições de ferramentas vagas
- Pular a validação de parâmetros
- Retornar formatos de resposta inconsistentes
- Ignorar casos de erro
- Fazer com que as ferramentas façam coisas demais (mantenha-as focadas)

## Avançado: Ferramentas com APIs Externas

Ferramentas podem chamar APIs reais. Aqui está um exemplo de estrutura:

```python
import requests
from ibm_watsonx_orchestrate.agent_builder.tools import PythonTool

class WeatherTool(PythonTool):
    """Get weather information"""
    
    def __init__(self):
        super().__init__(
            name="get_weather",
            description="Get current weather for a city",
            parameters={
                "city": {
                    "type": "string",
                    "description": "City name",
                    "required": True
                }
            },
            # Specify credentials needed
            expect_credentials={
                "api_key": "Weather API key"
            }
        )
    
    def run(self, city: str, credentials: dict = None) -> dict:
        """Get weather data"""
        api_key = credentials.get("api_key") if credentials else None
        
        if not api_key:
            return {"error": "API key not configured"}
        
        # Call external API
        response = requests.get(
            f"https://api.weather.com/v1/current",
            params={"city": city, "key": api_key}
        )
        
        return response.json()
```

## Exercícios

Pronto para praticar? Preparamos um conjunto abrangente de exercícios para ajudar você a dominar a criação de ferramentas personalizadas!

📝 **[Ver Todos os Exercícios](exercises.md)** - Exercícios completos, do nível fácil ao avançado

Recomendamos fortemente que você resolva pelo menos alguns desses exercícios antes de avançar no workshop. Eles vão ajudar a consolidar seu entendimento sobre:

- Estrutura de ferramentas e boas práticas
- Validação de entrada e tratamento de erros
- Criação de ferramentas que os agentes conseguem usar de forma eficaz
- Depuração de problemas comuns em ferramentas

Os exercícios incluem requisitos detalhados, casos de teste e critérios de sucesso para guiar seu aprendizado.

## Principais Aprendizados

✅ Ferramentas estendem as capacidades do agente com lógica personalizada  
✅ Ferramentas têm nomes, descrições e parâmetros claros  
✅ Agentes devem listar as ferramentas que podem usar em seu YAML  
✅ Ferramentas devem validar entradas e tratar erros  
✅ O Bob pode ajudar a gerar, depurar e melhorar ferramentas  

## Próximos Passos

Agora que seu agente tem ferramentas, vamos explorar como usar diferentes modelos de IA!

Continue para [Parte 3b: AI Gateway e Uso de Diferentes Modelos](../part3b-ai-gateway-models/README.md) →

## Recursos Adicionais

- [Guia de Ferramentas Python](https://developer.watson-orchestrate.ibm.com/tools/create_tool)
- [Gerenciando Ferramentas](https://developer.watson-orchestrate.ibm.com/tools/manage_tool)
- [Associando Conexões a Ferramentas Python](https://developer.watson-orchestrate.ibm.com/connections/associate_connection_to_tool/python_connections)

---

**💡 Dica Profissional:** Use o Bob para gerar templates de ferramentas e depois personalize-os para suas necessidades específicas!
