# Parte 6b: Workflows Agênticos - Orquestração Determinística de Tools

<p align="center">
  <img src="bobchestrate_part6b.png" alt="Bobchestrate - Workflows Agênticos" width="700">
</p>

**Duração**: 25-30 minutos

**Dificuldade**: Intermediário

## Visão Geral

Nesta lição, você vai aprender a criar **workflows agênticos** - sequências determinísticas e predefinidas de execução de tools que são mais rápidas e mais econômicas do que abordagens baseadas em agentes para processos de negócio fixos.

### O Que Você Vai Aprender

- O que são workflows agênticos e quando usá-los
- A diferença entre workflows e abordagens baseadas em agentes
- Como construir workflows usando o Flow Builder
- Mapeamento de parâmetros e ramificação condicional
- Testes e importação de workflows
- Boas práticas para o design de workflows

### O Que Você Vai Construir

Um **Workflow de Aprovação de Empréstimo** que demonstra:

- Execução sequencial de tools
- Ramificação condicional baseada em regras de negócio
- Mapeamento de parâmetros entre tools
- Integração com tools de toolkit MCP
- Tratamento de erros e validação

---

## O Que São Workflows Agênticos?

**Workflows agênticos** são sequências determinísticas e predefinidas de execução de tools - NÃO são agentes que usam raciocínio de LLM a cada etapa. Pense neles como "pipelines de automação inteligentes" que executam tools em uma ordem específica com lógica condicional.

### Características Principais

- ✅ **Determinístico** - As mesmas entradas sempre produzem o mesmo caminho de execução
- ✅ **Predefinido** - As etapas são definidas antecipadamente, não decididas pela LLM
- ✅ **Rápido** - 60% mais rápido do que abordagens baseadas em agentes
- ✅ **Econômico** - 80% de custo menor (sem chamadas de LLM entre etapas)
- ✅ **Previsível** - Ordem e comportamento de execução garantidos

### Workflows vs Agentes

| Aspecto | Workflow Agêntico | Baseado em Agente |
|--------|-----------------|-------------|
| **Tomada de Decisão** | Regras predefinidas | Raciocínio de LLM |
| **Tempo de Execução** | ~2-3 segundos | ~5-8 segundos |
| **Custo** | 80% menor | Referência |
| **Previsibilidade** | 100% determinístico | Variável |
| **Melhor Para** | Processos fixos | Raciocínio dinâmico |
| **Uso de Tokens** | Mínimo | Alto |

---

## Quando Usar Workflows vs Agentes

### Use Workflows Agênticos Quando:

- ✅ O processo é determinístico e segue uma sequência fixa
- ✅ As etapas são bem definidas com entradas/saídas claras
- ✅ Você precisa de ordem de execução garantida
- ✅ Otimização de performance e custo são críticas
- ✅ Nenhum raciocínio de LLM é necessário entre as etapas
- ✅ Exemplos: aprovação de empréstimo, processamento de pedidos, pipelines de validação de dados

### Use Agentes Quando:

- ✅ O processo requer tomada de decisão dinâmica
- ✅ As etapas dependem de raciocínio de LLM e contexto
- ✅ Flexibilidade e adaptabilidade são mais importantes do que velocidade
- ✅ Interação e conversação com o usuário são necessárias
- ✅ Exemplos: suporte ao cliente, resolução de problemas complexos, tarefas criativas

---

## Construindo Seu Primeiro Workflow

### Etapa 1: Criar o Toolkit MCP com Tools

Primeiro, precisamos de tools que nosso workflow vai orquestrar. Vamos criar um toolkit simples de processamento de empréstimos.

Crie `tools/loan_processing_server.py`:

```python
"""
Loan Processing MCP Server
Provides tools for credit checks, income verification, and loan decisions.
"""

from mcp.server import Server
from mcp.types import Tool, TextContent
import mcp.server.stdio
import json

# Initialize MCP server
server = Server("loan-processing")

@server.list_tools()
async def list_tools() -> list[Tool]:
    """List available loan processing tools."""
    return [
        Tool(
            name="check_credit_score",
            description="Check applicant's credit score",
            inputSchema={
                "type": "object",
                "properties": {
                    "applicant_id": {
                        "type": "string",
                        "description": "Unique applicant identifier"
                    }
                },
                "required": ["applicant_id"]
            }
        ),
        Tool(
            name="verify_income",
            description="Verify applicant's income and employment",
            inputSchema={
                "type": "object",
                "properties": {
                    "applicant_id": {
                        "type": "string",
                        "description": "Unique applicant identifier"
                    }
                },
                "required": ["applicant_id"]
            }
        ),
        Tool(
            name="calculate_debt_to_income",
            description="Calculate debt-to-income ratio",
            inputSchema={
                "type": "object",
                "properties": {
                    "applicant_id": {
                        "type": "string",
                        "description": "Unique applicant identifier"
                    },
                    "monthly_income": {
                        "type": "number",
                        "description": "Monthly income amount"
                    }
                },
                "required": ["applicant_id", "monthly_income"]
            }
        ),
        Tool(
            name="make_loan_decision",
            description="Make final loan approval decision",
            inputSchema={
                "type": "object",
                "properties": {
                    "applicant_id": {
                        "type": "string",
                        "description": "Unique applicant identifier"
                    },
                    "credit_score": {
                        "type": "number",
                        "description": "Credit score"
                    },
                    "dti_ratio": {
                        "type": "number",
                        "description": "Debt-to-income ratio"
                    },
                    "loan_amount": {
                        "type": "number",
                        "description": "Requested loan amount"
                    }
                },
                "required": ["applicant_id", "credit_score", "dti_ratio", "loan_amount"]
            }
        )
    ]

@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    """Execute loan processing tools."""
    
    if name == "check_credit_score":
        applicant_id = arguments["applicant_id"]
        # Simulate credit check
        credit_score = 720  # Mock data
        result = {
            "applicant_id": applicant_id,
            "credit_score": credit_score,
            "status": "excellent" if credit_score >= 700 else "good" if credit_score >= 650 else "fair"
        }
        return [TextContent(type="text", text=json.dumps(result))]
    
    elif name == "verify_income":
        applicant_id = arguments["applicant_id"]
        # Simulate income verification
        result = {
            "applicant_id": applicant_id,
            "monthly_income": 8500,
            "employment_status": "employed",
            "years_employed": 5,
            "verified": True
        }
        return [TextContent(type="text", text=json.dumps(result))]
    
    elif name == "calculate_debt_to_income":
        applicant_id = arguments["applicant_id"]
        monthly_income = arguments["monthly_income"]
        # Simulate DTI calculation
        monthly_debt = 2000  # Mock data
        dti_ratio = (monthly_debt / monthly_income) * 100
        result = {
            "applicant_id": applicant_id,
            "monthly_income": monthly_income,
            "monthly_debt": monthly_debt,
            "dti_ratio": round(dti_ratio, 2),
            "status": "excellent" if dti_ratio < 36 else "acceptable" if dti_ratio < 43 else "high"
        }
        return [TextContent(type="text", text=json.dumps(result))]
    
    elif name == "make_loan_decision":
        applicant_id = arguments["applicant_id"]
        credit_score = arguments["credit_score"]
        dti_ratio = arguments["dti_ratio"]
        loan_amount = arguments["loan_amount"]
        
        # Business rules for loan approval
        approved = (
            credit_score >= 650 and
            dti_ratio < 43 and
            loan_amount <= 500000
        )
        
        result = {
            "applicant_id": applicant_id,
            "decision": "approved" if approved else "denied",
            "credit_score": credit_score,
            "dti_ratio": dti_ratio,
            "loan_amount": loan_amount,
            "reason": "Meets all criteria" if approved else "Does not meet approval criteria"
        }
        return [TextContent(type="text", text=json.dumps(result))]
    
    else:
        raise ValueError(f"Unknown tool: {name}")

async def main():
    """Run the MCP server."""
    async with mcp.server.stdio.stdio_server() as (read_stream, write_stream):
        await server.run(
            read_stream,
            write_stream,
            server.create_initialization_options()
        )

if __name__ == "__main__":
    import asyncio
    asyncio.run(main())
```

### Etapa 2: Criar o YAML do Toolkit

Crie `tools/loan-processing-toolkit.yaml`:

```yaml
spec_version: v1
kind: mcp
name: loan-processing
description: Loan processing toolkit with credit checks, income verification, and decision tools
command: python3 loan_processing_server.py
env: []
tools:
  - "*"
package_root: .
```

### Etapa 3: Criar o Workflow Agêntico

Agora crie o workflow que orquestra essas tools. Crie `tools/loan_approval_workflow.py`:

```python
"""
Loan Approval Workflow
Deterministic workflow for processing loan applications.
"""

from ibm_watsonx_orchestrate.flow_builder.flows import (
    Flow, flow, START, END, Branch
)
from pydantic import BaseModel, Field
from typing import Dict, Any

class LoanApplicationInput(BaseModel):
    """Input schema for loan application workflow."""
    applicant_id: str = Field(description="Unique applicant identifier")
    loan_amount: float = Field(description="Requested loan amount")

class LoanApplicationOutput(BaseModel):
    """Output schema for loan application workflow."""
    decision: str = Field(description="Loan decision: approved or denied")
    applicant_id: str = Field(description="Applicant identifier")
    credit_score: float = Field(description="Credit score")
    dti_ratio: float = Field(description="Debt-to-income ratio")
    reason: str = Field(description="Decision reason")

@flow(
    name="loan_approval_workflow",
    description="Automated loan approval workflow with credit checks and income verification",
    input_schema=LoanApplicationInput,
    output_schema=LoanApplicationOutput
)
def build_loan_approval_workflow(aflow: Flow) -> Flow:
    """
    Build the loan approval workflow graph.
    
    This workflow:
    1. Checks credit score
    2. Verifies income
    3. Calculates debt-to-income ratio
    4. Makes loan decision based on business rules
    
    Args:
        aflow (Flow): The flow builder instance
        
    Returns:
        Flow: The configured workflow
    """
    
    # Step 1: Check credit score
    check_credit = aflow.tool("loan-processing:check_credit_score")
    check_credit.map_input(
        input_variable="applicant_id",
        expression="flow.input.applicant_id"
    )
    
    # Step 2: Verify income
    verify_income = aflow.tool("loan-processing:verify_income")
    verify_income.map_input(
        input_variable="applicant_id",
        expression="flow.input.applicant_id"
    )
    
    # Step 3: Calculate debt-to-income ratio
    calculate_dti = aflow.tool("loan-processing:calculate_debt_to_income")
    calculate_dti.map_input(
        input_variable="applicant_id",
        expression="flow.input.applicant_id"
    )
    calculate_dti.map_input(
        input_variable="monthly_income",
        expression="verify_income.output.monthly_income"
    )
    
    # Step 4: Make loan decision
    make_decision = aflow.tool("loan-processing:make_loan_decision")
    make_decision.map_input(
        input_variable="applicant_id",
        expression="flow.input.applicant_id"
    )
    make_decision.map_input(
        input_variable="credit_score",
        expression="check_credit.output.credit_score"
    )
    make_decision.map_input(
        input_variable="dti_ratio",
        expression="calculate_dti.output.dti_ratio"
    )
    make_decision.map_input(
        input_variable="loan_amount",
        expression="flow.input.loan_amount"
    )
    
    # Build the workflow graph
    aflow.edge(START, check_credit)
    aflow.edge(check_credit, verify_income)
    aflow.edge(verify_income, calculate_dti)
    aflow.edge(calculate_dti, make_decision)
    aflow.edge(make_decision, END)
    
    return aflow
```

### Etapa 4: Criar requirements.txt

Crie `tools/requirements.txt`:

```
mcp>=1.0.0
pydantic>=2.0.0
```

---

## Importação e Testes

### Importar o Toolkit

```bash
# Import the MCP toolkit
orchestrate toolkits import -f tools/loan-processing-toolkit.yaml

# Verify tools are available
orchestrate tools list | grep loan-processing
```

### Importar o Workflow

**CRÍTICO**: Workflows são importados como tools do tipo flow:

```bash
# Import the workflow
orchestrate tools import -k flow -f tools/loan_approval_workflow.py

# Verify workflow is imported
orchestrate tools list | grep loan_approval_workflow
```

### Criar um Agente de Teste

Crie `agents/loan-processor-agent.yaml`:

```yaml
spec_version: v1
kind: native
name: loan_processor_agent
description: Agent that uses the loan approval workflow

llm: groq/openai/gpt-oss-120b
style: default

instructions: |
  You are a loan processing assistant. When a user provides loan application details,
  use the loan_approval_workflow tool to process their application.
  
  Always collect:
  - Applicant ID
  - Loan amount requested
  
  Then use the workflow to get an instant decision.

tools:
  - loan_approval_workflow

guidelines:
  - condition: "User provides loan application details"
    action: "Use loan_approval_workflow with applicant_id and loan_amount"
    tool: "loan_approval_workflow"

hidden: false
```

### Importar e Testar o Agente

```bash
# Import the agent
orchestrate agents import -f agents/loan-processor-agent.yaml

# Test in chat
orchestrate chat -a loan_processor_agent
```

**Conversa de teste:**
```
You: I'd like to apply for a loan. My applicant ID is APP-12345 and I need $250,000.

Agent: [Uses loan_approval_workflow and returns decision]
```

---

## Padrões de Workflow

### Execução Sequencial

```python
# Connect tools in sequence
aflow.edge(START, tool1)
aflow.edge(tool1, tool2)
aflow.edge(tool2, tool3)
aflow.edge(tool3, END)

# Or use sequence helper
aflow.sequence(START, tool1, tool2, tool3, END)
```

### Ramificação Condicional

```python
# Create branch with evaluator expression
branch: Branch = aflow.branch(
    evaluator="check_credit.output.credit_score > 700"
)

# Define cases
branch.case(True, approved_path)
branch.case(False, rejected_path)

# Connect to END
aflow.edge(approved_path, END)
aflow.edge(rejected_path, END)
```

### Execução Paralela (Foreach)

```python
# Process items in parallel
foreach_node = aflow.foreach(
    items="flow.input.items",
    body=process_item_tool
)

aflow.edge(START, foreach_node)
aflow.edge(foreach_node, END)
```

---

## Regras de Mapeamento de Parâmetros

**CRÍTICO**: Sempre use `map_input()` para passar dados aos nós de tool.

### Sintaxe

```python
node.map_input(
    input_variable="param_name",
    expression="source"
)
```

### Fontes

- **Entrada do workflow**: `"flow.input.parameter_name"`
- **Saída do nó anterior**: `"node_name.output.field_name"`
- **Valores padrão**: Adicione o parâmetro `default_value="value"`

### Erro Comum

❌ **Errado - Esquecendo o map_input():**
```python
tool_node = aflow.tool("toolkit:tool_name")
# Missing parameter mapping!
```

✅ **Correto - Com mapeamento de parâmetros:**
```python
tool_node = aflow.tool("toolkit:tool_name")
tool_node.map_input(
    input_variable="customer_id",
    expression="flow.input.customer_id"
)
```

---

## Boas Práticas

### 1. Nomenclatura Clara
Use nomes de workflow descritivos:
- ✅ `loan_approval_workflow`
- ❌ `process_loan`

### 2. Validação de Schema
Sempre defina schemas de entrada/saída em Pydantic:

```python
class WorkflowInput(BaseModel):
    """Clear description of inputs."""
    param: str = Field(description="What this parameter does")

class WorkflowOutput(BaseModel):
    """Clear description of outputs."""
    result: str = Field(description="What this result means")
```

### 3. Tratamento de Erros
Projete workflows para lidar com falhas de forma robusta:

```python
# Add error handling nodes
error_handler = aflow.tool("toolkit:handle_error")
aflow.edge(risky_operation, error_handler, condition="on_error")
```

### 4. Documentação
Inclua docstrings abrangentes:

```python
@flow(
    name="my_workflow",
    description="Clear one-line description",
    input_schema=InputSchema,
    output_schema=OutputSchema
)
def build_workflow(aflow: Flow) -> Flow:
    """
    Detailed explanation of what the workflow does.
    
    Steps:
    1. First step
    2. Second step
    3. Third step
    
    Args:
        aflow: Flow builder instance
        
    Returns:
        Configured flow
    """
```

### 5. Dependências de Tools
Garanta que todas as tools referenciadas sejam importadas antes do workflow:

```bash
# Import toolkit first
orchestrate toolkits import -f toolkit.yaml

# Then import workflow
orchestrate tools import -k flow -f workflow.py
```

---

## Testando Workflows

**IMPORTANTE**: Workflows só podem ser testados programaticamente no ambiente local do Developer Edition. Para outros ambientes, teste através de agentes.

### Opção 1: Testar via Agente (Recomendado)

Crie um agente de teste que usa o workflow como uma tool:

```yaml
# agents/test-agent.yaml
spec_version: v1
kind: native
name: workflow_test_agent
llm: groq/openai/gpt-oss-120b

tools:
  - my_workflow

guidelines:
  - condition: "User requests workflow execution"
    action: "Use my_workflow tool with required parameters"
    tool: "my_workflow"
```

### Opção 2: Teste de Simulação (Local)

```python
# tests/test_workflow.py
def test_workflow_logic():
    """Test workflow business logic without platform."""
    # Simulate workflow steps
    result = simulate_workflow_execution(test_input)
    assert result['status'] == 'success'
```

---

## Erros Comuns

### ❌ Errado - Faltando o prefixo do toolkit

```python
tool_node = aflow.tool("check_credit")  # Will fail
```

### ✅ Correto - Com o prefixo do toolkit

```python
tool_node = aflow.tool("loan-processing:check_credit_score")
```

### ❌ Errado - Caminho de import incorreto

```python
from ibm_watsonx_orchestrate.agent_builder.tools import flow  # Wrong module
```

### ✅ Correto - Import do flow builder

```python
from ibm_watsonx_orchestrate.flow_builder.flows import flow
```

### ❌ Errado - Faltando mapeamento de parâmetros

```python
tool_node = aflow.tool("toolkit:tool")
# No map_input() - tool will receive empty parameters!
```

### ✅ Correto - Com mapeamento de parâmetros

```python
tool_node = aflow.tool("toolkit:tool")
tool_node.map_input(input_variable="param", expression="flow.input.param")
```

---

## Comparação de Performance

| Métrica | Workflow Agêntico | Baseado em Agente |
|--------|-----------------|-------------|
| Tempo de Execução | ~2-3 segundos | ~5-8 segundos |
| Uso de Tokens | Mínimo (sem chamadas de LLM) | Alto (LLM a cada etapa) |
| Custo | 80% menor | Referência |
| Previsibilidade | 100% determinístico | Variável |
| Caso de Uso | Processos fixos | Raciocínio dinâmico |

---

## Próximos Passos

Agora que você entende os workflows agênticos, você pode:

1. ✅ Criar workflows para seus próprios processos de negócio
2. ✅ Combinar workflows com agentes para soluções híbridas
3. ✅ Usar workflows dentro de sistemas multiagente
4. ✅ Otimizar custos substituindo cadeias de agentes por workflows

Continue para [Parte 7: Avaliação de Agentes](../part7-agent-evaluation/README.md) para aprender a avaliar seus workflows e agentes! →
