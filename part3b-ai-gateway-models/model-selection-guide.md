# Guia Rápido de AI Gateway e Seleção de Modelo

<p align="center">
  <img src="../bobchestrate_gateway_which_one.png" alt="Bobchestrate - Exercises for Part 2" width="700">
</p>

Uma referência rápida para entender as capacidades do AI Gateway e escolher modelos para seus agentes do watsonx Orchestrate.

## Visão Geral do AI Gateway

O AI Gateway fornece uma interface unificada para acessar múltiplos provedores de LLM:

```
Your Agents → AI Gateway → External Providers (OpenAI, Anthropic, Google, etc.)
              ↓
         Policies & Governance
```

### Principais Benefícios

| Recurso | Descrição |
|---------|-------------|
| **API Unificada** | Interface única para todos os provedores de modelo |
| **Flexibilidade** | Troque de provedor sem alterar código |
| **Governança** | Políticas e controles centralizados |
| **Monitoramento** | Acompanhe uso, custos e desempenho |
| **Segurança** | Gerenciamento seguro de credenciais |

## Modelo Padrão da Plataforma

| Modelo | Provedor | Velocidade | Melhor Para |
|-------|----------|-------|----------|
| **groq/openai/gpt-oss-120b** | Groq / AWS Bedrock | ⚡⚡⚡ | Uso geral, chamadas de ferramentas (tool calling), uso em produção |

**Recomendado como a escolha padrão para a maioria dos casos de uso.**

## Provedores de Modelo Externos

### Comparação de Provedores

| Provedor | Pontos Fortes | Casos de Uso |
|----------|-----------|-----------|
| **OpenAI** | Raciocínio avançado, ampla gama de capacidades | Tarefas complexas, uso geral |
| **Anthropic** | Contexto longo, análise, segurança | Análise de documentos, pesquisa |
| **Google** | Multimodal, inferência rápida | Tarefas de visão, respostas rápidas |
| **AWS Bedrock** | Recursos empresariais, compliance | Setores regulados, empresas |
| **Azure OpenAI** | Integração com Microsoft | Ambientes empresariais Microsoft |
| **Ollama** | On-premises, privacidade | Aplicações sensíveis a dados |

### Quando Usar Provedores Externos

```
Start Here: groq/openai/gpt-oss-120b (default)
    |
    ├─ Need specific capabilities not in default?
    │   └─ YES → Consider external provider
    │
    ├─ Have compliance requirements?
    │   └─ YES → AWS Bedrock or Azure
    │
    ├─ Need on-premises deployment?
    │   └─ YES → Ollama
    │
    └─ Default model meets needs?
        └─ YES → Stay with default (recommended)
```

## Políticas de Modelo

Políticas de modelo permitem coordenar múltiplos modelos para balanceamento de carga, fallback e estratégias de nova tentativa.

### Tipos de Estratégia de Política

| Estratégia | Propósito | Caso de Uso |
|----------|---------|----------|
| **loadbalance** | Distribui requisições entre modelos com base em peso | Balancear carga entre múltiplas instâncias de modelo |
| **fallback** | Usa outro modelo se um ficar indisponível | Alta disponibilidade e resiliência |
| **single** | Usa um único modelo com capacidade de nova tentativa | Lógica de retry simples para erros transitórios |

### Exemplo de Política de Balanceamento de Carga

```yaml
spec_version: v1
kind: model
name: balanced_gpt
description: Load balances between two GPT model instances
display_name: Balanced GPT

policy:
  strategy:
    mode: loadbalance
    on_status_codes: [503, 504]
  retry:
    attempts: 1
  targets:
    - model_name: groq/openai/gpt-oss-120b
      weight: 0.75   # 75% of traffic
    - model_name: aws-bedrock/gpt-oss-120b
      weight: 0.25   # 25% of traffic
```

### Exemplo de Política de Fallback

```yaml
spec_version: v1
kind: model
name: resilient_gpt
description: Falls back to alternative model on errors
display_name: Resilient GPT

policy:
  strategy:
    mode: fallback
  retry:
    attempts: 1
    on_status_codes: [503, 500]
  targets:
    - model_name: groq/openai/gpt-oss-120b
    - model_name: aws-bedrock/gpt-oss-120b
```

### Exemplo de Modelo Único com Nova Tentativa

```yaml
spec_version: v1
kind: model
name: retry_gpt
description: Single model with retry on transient errors
display_name: Retry GPT

policy:
  strategy:
    mode: single
  retry:
    attempts: 3
    on_status_codes: [503]
  targets:
    - model_name: groq/openai/gpt-oss-120b
```

## Exemplos de Configuração

### Agente Básico (Modelo Padrão)

```yaml
spec_version: v1
kind: native
name: support_agent
description: Standard support agent

instructions: |
  You are a helpful customer support agent.

# Use default platform model
llm: groq/openai/gpt-oss-120b

tools:
  - check_order_status
```

### Agente com Modelo Externo

```yaml
spec_version: v1
kind: native
name: advanced_agent
description: Agent using external model

instructions: |
  You are an advanced support specialist.

# Use external OpenAI model (requires AI Gateway configuration)
llm: virtual-model/openai/gpt-4-turbo

tools:
  - check_order_status
```

### Agente com Política de Modelo

```yaml
spec_version: v1
kind: native
name: resilient_agent
description: Agent with fallback model policy

instructions: |
  You are a customer support agent with high availability.

# Use model policy for resilience (policy must be created first)
llm: resilient_gpt

tools:
  - check_order_status
```

## Estratégias de Otimização de Custos

### Estratégia 1: Padrão Primeiro
- Comece com groq/openai/gpt-oss-120b para todos os agentes
- Só adicione modelos externos quando especificamente necessário
- Monitore o uso e os custos regularmente

### Estratégia 2: Acesso em Camadas
- **Agentes padrão:** Modelo padrão (80% dos casos de uso)
- **Agentes avançados:** Modelos externos (15% dos casos de uso)
- **Agentes especializados:** Modelos premium (5% dos casos de uso)

## Padrões Comuns

### Padrão 1: Modelo Padrão para Produção

```yaml
# Most production agents should use the default model directly
spec_version: v1
kind: native
name: production_agent
description: Standard production agent

instructions: |
  You are a helpful assistant.

llm: groq/openai/gpt-oss-120b
```

### Padrão 2: Balanceamento de Carga para Alto Volume

```yaml
# Create policy first, then reference it
spec_version: v1
kind: native
name: high_volume_agent
description: Agent with load balanced models

instructions: |
  You are a helpful assistant.

llm: balanced_gpt  # References the load balancing policy
```

### Padrão 3: Fallback para Resiliência

```yaml
# Create fallback policy first, then reference it
spec_version: v1
kind: native
name: resilient_agent
description: Agent with automatic fallback

instructions: |
  You are a helpful assistant.

llm: resilient_gpt  # References the fallback policy
```

## Checklist de Decisão

Antes de escolher um modelo, pergunte-se:

- [ ] O modelo padrão (groq/openai/gpt-oss-120b) atende às minhas necessidades?
- [ ] Tenho requisitos específicos que exigem um provedor externo?
- [ ] Configurei as políticas apropriadas?
- [ ] Estou monitorando custos e uso?
- [ ] Testei o modelo com cenários reais?
- [ ] O gerenciamento da minha chave de API é seguro?
- [ ] Documentei minha escolha?

## Solução de Problemas

### Problema: Modelo externo não disponível
**Verifique:**
- Modelos disponíveis: `orchestrate models list`
- Configuração de conexão: `orchestrate connections list`
- Grafia do nome do modelo

### Problema: Custos altos
**Soluções:**
- Revise os padrões de uso
- Implemente políticas mais rígidas
- Use o modelo padrão sempre que possível

### Problema: Respostas lentas
**Soluções:**
- Verifique o status do provedor
- Considere modelos mais rápidos
- Revise a conectividade de rede

## Resumo de Boas Práticas

### ✅ FAÇA:
- Comece com o modelo padrão (groq/openai/gpt-oss-120b)
- Implemente políticas desde o primeiro dia
- Monitore o uso e os custos regularmente
- Use variáveis de ambiente para chaves de API
- Teste minuciosamente antes de ir para produção
- Documente as escolhas de modelo

### ❌ NÃO FAÇA:
- Usar modelos externos sem necessidade clara
- Pular a configuração de políticas
- Fixar chaves de API diretamente no código
- Ignorar o monitoramento de custos
- Implantar modelos não testados
- Esquecer o compliance
- Misturar configurações de desenvolvimento e produção

## Recursos Adicionais

- [Documentação do AI Gateway](https://developer.watson-orchestrate.ibm.com/llm/managing_llm)
- [Guia de Políticas de Modelo](https://developer.watson-orchestrate.ibm.com/llm/policies)
- [Configuração de Provedor Externo](https://developer.watson-orchestrate.ibm.com/llm/providers)
- [Otimização de Custos](https://developer.watson-orchestrate.ibm.com/llm/cost_optimization)

---

**Lembre-se:** O modelo padrão (groq/openai/gpt-oss-120b) é otimizado para a maioria dos casos de uso. Só adicione provedores externos quando tiver requisitos específicos que o modelo padrão não consiga atender!

---

> 📚 **Tutorial Completo:** Para explicações detalhadas e instruções passo a passo, veja o guia principal [Parte 3b: AI Gateway e Provedores de Modelos Externos](README.md).
