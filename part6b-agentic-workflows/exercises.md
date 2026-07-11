# Parte 6b: Workflows Agênticos - Exercícios

<p align="center">
  <img src="bobchestrate_part6b_exercises.png" alt="Bobchestrate - Exercícios" width="700">
</p>

## Exercício 1: Construir um Workflow de Processamento de Pedidos

**Dificuldade:** Intermediário
**Tempo:** 20-25 minutos

### Objetivo
Crie um workflow agêntico que processa pedidos de clientes através de validação, verificação de estoque, processamento de pagamento e envio.

### Requisitos

1. **Crie um toolkit MCP** com estas ferramentas:
   - `validate_order` - Valida os detalhes do pedido (ID do cliente, itens, quantidades)
   - `check_inventory` - Verifica se os itens estão em estoque
   - `process_payment` - Processa o pagamento do pedido
   - `schedule_shipping` - Agenda o envio para pedidos aprovados

2. **Crie o workflow** que:
   - Recebe os detalhes do pedido como entrada (customer_id, items, total_amount)
   - Valida o pedido primeiro
   - Verifica a disponibilidade de estoque
   - Processa o pagamento se houver estoque disponível
   - Agenda o envio se o pagamento for bem-sucedido
   - Retorna o status do pedido e informações de rastreamento

3. **Adicione ramificação condicional**:
   - Se a verificação de estoque falhar → retorne o status "fora de estoque"
   - Se o pagamento falhar → retorne o status "pagamento recusado"
   - Se tudo for bem-sucedido → retorne "pedido confirmado" com o número de rastreamento

### Critérios de Sucesso

- ✅ O workflow executa todas as etapas na ordem correta
- ✅ Os ramos condicionais funcionam corretamente
- ✅ Os parâmetros são mapeados corretamente entre as ferramentas
- ✅ O workflow pode ser importado e usado por um agente
- ✅ O agente consegue processar pedidos de teste com sucesso

### Dicas

```python
# Workflow structure
@flow(
    name="order_processing_workflow",
    description="Process customer orders from validation to shipping",
    input_schema=OrderInput,
    output_schema=OrderOutput
)
def build_order_workflow(aflow: Flow) -> Flow:
    # Create tool nodes
    validate = aflow.tool("order-processing:validate_order")
    check_inv = aflow.tool("order-processing:check_inventory")
    process_pay = aflow.tool("order-processing:process_payment")
    schedule_ship = aflow.tool("order-processing:schedule_shipping")
    
    # Map inputs
    validate.map_input(input_variable="customer_id", expression="flow.input.customer_id")
    # ... add more mappings
    
    # Create branches for conditional logic
    inventory_branch = aflow.branch(
        evaluator="check_inv.output.in_stock == true"
    )
    
    # Build graph
    aflow.edge(START, validate)
    aflow.edge(validate, check_inv)
    aflow.edge(check_inv, inventory_branch)
    inventory_branch.case(True, process_pay)
    inventory_branch.case(False, END)
    # ... complete the graph
    
    return aflow
```

---

## Exercício 2: Adicionar Tratamento de Erros ao Workflow de Empréstimo

**Dificuldade:** Avançado
**Tempo:** 15-20 minutos

### Objetivo
Aprimore o workflow de aprovação de empréstimo com tratamento de erros e lógica de retry.

### Requisitos

1. **Adicione ferramentas de tratamento de erros** ao toolkit de processamento de empréstimo:
   - `handle_credit_check_error` - Trata falhas na verificação de crédito
   - `retry_income_verification` - Tenta novamente a verificação de renda com um método alternativo
   - `log_workflow_error` - Registra erros para monitoramento

2. **Modifique o workflow** para:
   - Capturar erros da verificação de crédito e da verificação de renda
   - Tentar novamente as operações que falharam uma vez antes de falhar definitivamente
   - Registrar todos os erros para depuração
   - Retornar informações detalhadas de erro na saída

3. **Teste cenários de erro**:
   - Simule um timeout na verificação de crédito
   - Simule uma falha na verificação de renda
   - Verifique se a lógica de retry funciona
   - Verifique se o registro de erros captura os detalhes

### Critérios de Sucesso

- ✅ O workflow trata erros de forma adequada
- ✅ A lógica de retry é executada corretamente
- ✅ Os erros são registrados com contexto
- ✅ O workflow retorna mensagens de erro significativas
- ✅ Workflows com falha não derrubam o agente

### Dicas

```python
# Add error handling edges
aflow.edge(check_credit, error_handler, condition="on_error")
aflow.edge(error_handler, retry_credit)
aflow.edge(retry_credit, decision_branch)

# Use try-catch in MCP tools
@server.call_tool()
async def call_tool(name: str, arguments: dict) -> list[TextContent]:
    try:
        # Tool logic
        result = perform_operation(arguments)
        return [TextContent(type="text", text=json.dumps(result))]
    except Exception as e:
        error_result = {
            "status": "error",
            "message": str(e),
            "retry_possible": True
        }
        return [TextContent(type="text", text=json.dumps(error_result))]
```

---

## Exercício 3: Criar um Workflow de Aprovação em Múltiplas Etapas

**Dificuldade:** Avançado
**Tempo:** 25-30 minutos

### Objetivo
Construa um workflow de aprovação complexo com múltiplos pontos de decisão e processamento paralelo.

### Requisitos

1. **Crie um toolkit de aprovação de despesas** com as ferramentas:
   - `validate_expense_report` - Valida o formato e os dados do relatório de despesas
   - `check_policy_compliance` - Verifica se as despesas cumprem a política da empresa
   - `verify_receipts` - Verifica a autenticidade dos recibos
   - `calculate_reimbursement` - Calcula o valor do reembolso
   - `get_manager_approval` - Simula a aprovação do gerente (auto-aprovação < $500)
   - `get_finance_approval` - Simula a aprovação financeira (para > $5000)
   - `process_reimbursement` - Processa o pagamento do reembolso

2. **Crie o workflow** com:
   - Execução paralela da verificação de política e da verificação de recibos
   - Roteamento de aprovação condicional baseado no valor:
     - < $500: Auto-aprovação
     - $500-$5000: Aprovação do gerente necessária
     - > $5000: Aprovação do gerente + financeiro necessária
   - Processamento final do reembolso

3. **Adicione regras de negócio**:
   - Violações de política → rejeição automática
   - Recibos inválidos → solicitação de reenvio
   - As aprovações devem ser sequenciais (gerente primeiro, depois financeiro)

### Critérios de Sucesso

- ✅ O processamento paralelo funciona corretamente
- ✅ O roteamento condicional baseado no valor funciona
- ✅ As aprovações sequenciais são executadas na ordem
- ✅ As regras de negócio são aplicadas
- ✅ O workflow trata todos os cenários de aprovação

### Dicas

```python
# Parallel execution
policy_check = aflow.tool("expense:check_policy_compliance")
receipt_verify = aflow.tool("expense:verify_receipts")

# Both run in parallel after validation
aflow.edge(validate, policy_check)
aflow.edge(validate, receipt_verify)

# Wait for both to complete before continuing
sync_node = aflow.sync([policy_check, receipt_verify])
aflow.edge(sync_node, calculate)

# Multi-level branching
amount_branch = aflow.branch(
    evaluator="calculate.output.amount < 500"
)
amount_branch.case(True, process_reimbursement)

high_amount_branch = aflow.branch(
    evaluator="calculate.output.amount > 5000"
)
amount_branch.case(False, manager_approval)
aflow.edge(manager_approval, high_amount_branch)
high_amount_branch.case(True, finance_approval)
high_amount_branch.case(False, process_reimbursement)
```

---

## Desafio Bônus: Otimização de Workflow

**Dificuldade:** Especialista
**Tempo:** 20-25 minutos

### Objetivo
Otimize um workflow existente em termos de performance e custo.

### Tarefa

Pegue o workflow de aprovação de empréstimo e:

1. **Identifique oportunidades de otimização**:
   - Quais ferramentas podem rodar em paralelo?
   - Alguma etapa pode ser pulada com base em resultados antecipados?
   - Há buscas de dados redundantes?

2. **Implemente as otimizações**:
   - Execute a verificação de crédito e a verificação de renda em paralelo
   - Adicione saída antecipada se o score de crédito for muito baixo (< 600)
   - Faça cache dos dados do solicitante para evitar buscas duplicadas

3. **Meça as melhorias**:
   - Compare o tempo de execução antes/depois
   - Meça a redução no uso de tokens
   - Calcule a economia de custos

### Critérios de Sucesso

- ✅ O workflow executa mais rápido (meta: 30% de melhora)
- ✅ O uso de tokens é reduzido (meta: 40% de redução)
- ✅ A lógica de saída antecipada funciona corretamente
- ✅ A execução paralela não quebra as dependências
- ✅ Os resultados são idênticos ao workflow original

---

## Dicas para o Sucesso

### Usando o Bob para Ajudar

Peça ao Bob para ajudar com estes exercícios:

```
Bob, create an MCP toolkit for order processing with validation, 
inventory check, payment, and shipping tools.
```

```
Bob, help me add error handling to my workflow. I need to catch 
errors from the credit check tool and retry once before failing.
```

```
Bob, how do I make two tools run in parallel in a workflow?
```

### Testando Seus Workflows

1. **Teste as ferramentas de forma independente primeiro**:
```bash
# Test MCP server locally
python3 your_server.py
```

2. **Importe e verifique**:
```bash
# Import toolkit
orchestrate toolkits import -f toolkit.yaml

# Import workflow
orchestrate tools import -k flow -f workflow.py

# Verify
orchestrate tools list | grep your-workflow
```

3. **Teste via agente**:
```bash
orchestrate chat -a your_test_agent
```

### Problemas Comuns

**Problema**: "Failed to find tool"
- **Solução**: Certifique-se de estar usando o prefixo completo do toolkit: `toolkit-name:tool_name`

**Problema**: "Required property missing"
- **Solução**: Adicione `map_input()` para todos os parâmetros obrigatórios

**Problema**: "Workflow import fails"
- **Solução**: Verifique se o toolkit foi importado antes do workflow

---

## Arquivos de Solução

Os arquivos de solução completos para todos os exercícios estão disponíveis no diretório `solutions/`:

- `solutions/order_processing_workflow.py`
- `solutions/loan_workflow_with_errors.py`
- `solutions/expense_approval_workflow.py`
- `solutions/optimized_loan_workflow.py`

Tente completar os exercícios por conta própria primeiro e depois compare com as soluções!

---

## Próximos Passos

Depois de completar estes exercícios, você está pronto para:

1. ✅ Avançar para [Part 7: Agent Evaluations](../part7-agent-evaluation/README.md)
2. ✅ Aprender como avaliar seus workflows
3. ✅ Entender as métricas de performance de workflows
4. ✅ Testar a confiabilidade e a corretude dos workflows

Muito bem! Agora você entende como construir workflows determinísticos e de alta performance! 🎉
