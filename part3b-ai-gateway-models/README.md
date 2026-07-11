# Parte 3b: AI Gateway e Provedores de Modelos Externos

<p align="center">
  <img src="bobchestrate_part3b.png" alt="Bobchestrate - AI Gateway" width="700">
</p>

**Duração:** 25 minutos

**Objetivo:** Aprender a configurar modelos de IA externos através do AI Gateway do watsonx Orchestrate e implementar políticas de modelo

> 📋 **Referência Rápida:** Confira o [Guia de Seleção de Modelo](model-selection-guide.md) para uma referência rápida sobre as capacidades do AI Gateway!

## O Que Você Vai Aprender

- Entender a arquitetura do AI Gateway
- Como conectar provedores externos de LLM
- Configurar políticas de modelo para governança
- Gerenciar acesso e uso de modelos
- Testar agentes com modelos externos
- Boas práticas para gerenciamento de modelos

## Por Que o AI Gateway Importa

O AI Gateway no watsonx Orchestrate oferece:

- 🔌 **Interface Unificada** - Acesse múltiplos provedores de LLM através de uma única API
- 🌐 **Suporte a Provedores Externos** - Conecte-se a OpenAI, Anthropic, Google, AWS Bedrock, Azure e outros
- 🔄 **Flexibilidade de Modelos** - Alterne entre modelos sem mudar o código do agente
- 🛡️ **Governança e Políticas** - Controle centralizado sobre acesso a modelos, limites de uso e compliance
- 💰 **Gestão de Custos** - Acompanhe e controle o uso e os custos dos modelos
- 📊 **Monitoramento** - Visibilidade abrangente sobre desempenho de modelos e padrões de uso

## Opções de Modelo Disponíveis

O watsonx Orchestrate suporta modelos através de duas abordagens principais.

### Modelos Padrão da Plataforma

A plataforma inclui um modelo padrão que é otimizado e validado:

- **groq/openai/gpt-oss-120b** ⭐ - Modelo de alto desempenho otimizado para velocidade, chamadas de ferramentas (tool calling) e suporte multilíngue
  - Disponível via Groq (inferência ultrarrápida)
  - Também disponível via AWS Bedrock (confiabilidade de nível empresarial)

### Modelos Externos via AI Gateway

Você pode se conectar a provedores de modelos externos através do AI Gateway:

| Provedor | Modelos de Exemplo | Casos de Uso |
|----------|---------------|-----------|
| **OpenAI** | GPT-4, GPT-4-turbo, GPT-3.5-turbo | Uso geral, raciocínio avançado |
| **Anthropic** | Claude 3 Opus, Sonnet, Haiku | Contexto longo, análise, programação |
| **Google** | Gemini Pro, Gemini Flash | Multimodal, inferência rápida |
| **AWS Bedrock** | Vários modelos de fundação | Implantação empresarial, compliance |
| **Azure OpenAI** | Modelos OpenAI hospedados no Azure | Integração com o ecossistema Microsoft |
| **Ollama** | Modelos hospedados localmente | On-premises, privacidade de dados |

> **Observação:** Modelos externos exigem configuração adequada através do AI Gateway e podem gerar custos adicionais do provedor.

## Passo 1: Entendendo a Arquitetura do AI Gateway

O AI Gateway atua como uma interface unificada entre seus agentes e vários provedores de LLM:

```
┌────────────────────────────────────────────────────┐
│             watsonx Orchestrate                    │
│                                                    │
│  ┌──────────┐  ┌──────────┐  ┌──────────┐          │
│  │ Agent A  │  │ Agent B  │  │ Agent C  │          │
│  └────┬─────┘  └────┬─────┘  └────┬─────┘          │
│       │             │             │                │
│       └─────────────┴─────────────┘                │
│                     │                              │
│              ┌──────▼──────┐                       │
│              │ AI Gateway  │                       │
│              │  + Policies │                       │
│              └──────┬──────┘                       │
│                     │                              │
└─────────────────────┼──────────────────────────────┘
                      │
        ┌─────────────┼─────────────┐
        │             │             │
   ┌────▼────┐   ┌───▼─────┐   ┌───▼────┐
   │ OpenAI  │   │Anthropic│   │ Google │
   └─────────┘   └─────────┘   └────────┘
```

### Capacidades Principais

1. **Abstração de Provedor** - Os agentes não precisam saber qual provedor estão usando
2. **Aplicação de Políticas** - Governança e compliance centralizados
3. **Rastreamento de Uso** - Monitore custos e desempenho em todos os modelos
4. **Suporte a Failover** - Fallback automático para provedores alternativos
5. **Limitação de Taxa** - Controle o uso para gerenciar custos

## Passo 2: Configurando Provedores de Modelo Externos

### Como Conectar-se a um Modelo Externo

Para conectar um provedor de modelo externo ao watsonx Orchestrate, você precisa seguir estas etapas principais:

#### 1. Criar uma Definição de Conexão

Primeiro, estabeleça uma conexão com seu provedor externo configurando as credenciais necessárias e as informações de endpoint. Isso geralmente envolve:

- **Credenciais do provedor** - normalmente uma chave de API
- **Configuração de endpoint** - URL base e configurações de região do provedor - necessário para provedores personalizados
- **Método de autenticação** - como o gateway vai se autenticar com o provedor - se for diferente de chave de API

>**NOTA**: Se você quiser testar isso com a OpenAI, por exemplo, pode obter sua chave de API aqui: https://platform.openai.com/api-keys, mas antes você precisa fazer login / criar sua conta de desenvolvedor. Você pode ver os modelos OpenAI disponíveis aqui: https://developers.openai.com/api/docs/models/all

Exemplo de configuração de conexão com chave de API:
```bash
orchestrate connections add -a openai
orchestrate connections configure -a openai --env draft -k key_value -t team
orchestrate connections set-credentials -a openai --env draft -e "api_key=<your_openai_api_key>"
```
>**NOTA**: A flag `--env draft` indica que a configuração é para o ambiente draft (rascunho). Se você quiser usá-la também com agentes implantados em produção, precisa criar a conexão com `--env live` também.

> **Nota de Segurança:** Sempre use variáveis de ambiente ou sistemas seguros de gerenciamento de credenciais para chaves de API. Nunca faça commit de credenciais no controle de versão.

#### 2. Adicionar a Definição do Modelo

Uma vez estabelecida a conexão, você pode adicionar modelos específicos usando um dos dois métodos abaixo:

**Método A: Usando um Arquivo YAML (Recomendado para configurações complexas)**

Crie um arquivo de definição de modelo:
```yaml
# gpt-5.yaml
spec_version: v1
kind: model
name: openai/gpt-5-2025-08-07
display_name: GPT 5
description: |-
    GPT-5 is our flagship model for coding, reasoning, and agentic tasks across domains. Learn more in our GPT-5 usage guide.
tags:
- openai
- gpt
model_type: chat
```

Importe o modelo:
```bash
orchestrate models import -f gpt-5.yaml -a openai
```

**Método B: Usando Comandos CLI (Configuração rápida)**

Adicione um modelo diretamente pela linha de comando:
```bash
orchestrate models add \
  --name openai/gpt-5-2025-08-07 \
  --description "OpenAI GPT-5 for advanced reasoning" \
  --display-name "GPT 5" \
  --app-id openai \
  --type chat
```

#### 3. Verificar o Modelo

Depois de adicionar o modelo, verifique se ele está disponível:
```bash
# List all available models
orchestrate models list
```

#### 4. Usar em Seus Agentes

Referencie o modelo na configuração do seu agente:
```yaml
spec_version: v1
kind: native
name: my_agent
style: default
hide_reasoning: true
description: Agent using external model

llm: virtual-model/openai/gpt-5-2025-08-07   # Reference your external model as it shows when listing models from your orchestrate instance

instructions: |
  Your agent instructions here...
```

## Passo 3: Implementando Políticas de Modelo

Políticas de modelo permitem coordenar múltiplos modelos para balanceamento de carga, fallback e estratégias de nova tentativa.

### Tipos de Estratégia de Política

1. **Balanceamento de Carga** - Distribui requisições entre múltiplas instâncias de modelo
2. **Fallback** - Alterna automaticamente para modelos de backup em caso de erros
3. **Único com Nova Tentativa** - Tenta novamente requisições que falharam no mesmo modelo

### Criando Políticas de Modelo

#### Política de Balanceamento de Carga

Distribui o tráfego entre múltiplos modelos com base em peso:

```yaml
# load-balance-policy.yaml
spec_version: v1
kind: model
name: balanced_gpt
description: Load balances between Groq and AWS Bedrock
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
    - model_name: bedrock/openai.gpt-oss-120b-1:0
      weight: 0.25   # 25% of traffic
```

#### Política de Fallback

Alterna automaticamente para o modelo de backup em caso de erros:

```yaml
# fallback-policy.yaml
spec_version: v1
kind: model
name: resilient_gpt
description: Falls back to AWS Bedrock if Groq fails
display_name: Resilient GPT

policy:
  strategy:
    mode: fallback
  retry:
    attempts: 1
    on_status_codes: [503, 500]
  targets:
    - model_name: groq/openai/gpt-oss-120b
    - model_name: bedrock/openai.gpt-oss-120b-1:0
```

#### Modelo Único com Nova Tentativa

Tenta novamente no mesmo modelo em caso de erros transitórios:

```yaml
# retry-policy.yaml
spec_version: v1
kind: model
name: retry_gpt
description: Retries up to 3 times on transient errors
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

### Gerenciando Políticas de Modelo

```bash
# Add a policy via CLI
orchestrate models policy add \
  --name resilient_gpt \
  --model groq/openai/gpt-oss-120b \
  --model bedrock/openai.gpt-oss-120b-1:0 \
  --strategy fallback \
  --strategy-on-code 503 \
  --retry-attempts 2

# Import from YAML file
orchestrate models policy import --file fallback-policy.yaml

# Export a policy
orchestrate models policy export -n resilient_gpt -o policy.zip

# Remove a policy
orchestrate models policy remove -n resilient_gpt
```

### Aplicando Políticas a Agentes

Uma vez criada, referencie o nome da política no campo `llm` do seu agente:

```yaml
# agent-with-policy.yaml
spec_version: v1
kind: native
name: resilient_support_agent
style: default
hide_reasoning: true
description: Support agent with automatic fallback

instructions: |
  You are a customer support agent providing helpful, efficient responses.

# Reference the policy name (not a direct model)
llm: resilient_gpt

tools:
  - check_order_status
  - process_refund
```

## Criar com o Bob

Teste a criação de algumas das configurações relacionadas a modelos com o Bob.

1. Crie um script para adicionar uma nova definição de conexão a ser usada para importar um modelo externo da OpenAI

```
Bob, create a shell script that adds a new connection definition for importing OpenAI LLM model with an API key to both draft and live enviroment. Connection app-id should be "openai". The script should be named "add_openai_connection.sh" and should be executable.
```

> NOTA: Ao pedir ao Bob para criar algo, é uma boa prática ser o mais específico possível sobre o que você quer que seja criado. Isso ajuda o Bob a gerar o resultado mais preciso e útil.

2. Crie um script para importar um modelo externo da OpenAI

```
Bob, create a shell script that imports an external model "openai/gpt-5-2025-08-07" from OpenAI using the connection definition "openai" to both draft and live enviroment. The script should be named "import_openai_model.sh" and should be executable.
```

## Boas Práticas

### ✅ FAÇA:

- **Comece com os modelos padrão** - Use groq/openai/gpt-oss-120b para a maioria dos casos de uso
- **Implemente políticas cedo** - Configure a governança antes de escalar
- **Monitore o uso de perto** - Acompanhe custos e desempenho regularmente
- **Use variáveis de ambiente** - Nunca fixe chaves de API diretamente no código
- **Teste modelos externos** - Valide o comportamento antes do uso em produção
- **Documente as escolhas de modelo** - Registre por que modelos específicos foram selecionados
- **Configure alertas** - Seja notificado sobre problemas antes que eles se tornem críticos
- **Revise as políticas regularmente** - Ajuste conforme os padrões de uso mudam

### ❌ NÃO FAÇA:

- **Expor chaves de API** - Sempre use gerenciamento seguro de credenciais
- **Pular a configuração de políticas** - Governança é crítica para produção
- **Ignorar o monitoramento de custos** - Modelos externos podem ser caros
- **Usar modelos não testados** - Sempre valide antes da implantação em produção
- **Esquecer o compliance** - Considere requisitos de residência de dados e privacidade
- **Negligenciar limites de taxa** - Planeje para as limitações do provedor
- **Misturar ambientes** - Mantenha as configurações de desenvolvimento e produção separadas

## Principais Aprendizados

✅ O AI Gateway fornece acesso unificado a múltiplos provedores de modelo  
✅ Políticas de modelo permitem governança e controle de custos  
✅ Modelos externos oferecem flexibilidade, mas exigem gerenciamento cuidadoso  
✅ Comece com modelos padrão e adicione provedores externos conforme necessário  
✅ Segurança e compliance devem ser incorporados desde o início  

## Próximos Passos

Agora que você entende o AI Gateway e as políticas de modelo, vamos adicionar bases de conhecimento e colaboradores!

Continue para [Parte 4: Bases de Conhecimento e Colaboradores](../part4-knowledge/README.md) →

## Recursos Adicionais

- [Documentação do AI Gateway do watsonx Orchestrate](https://developer.watson-orchestrate.ibm.com/llm/managing_llm)
- [Guia de Políticas de Modelo](https://developer.watson-orchestrate.ibm.com/llm/model_policies)
- [Configuração de Provedor Externo](https://developer.watson-orchestrate.ibm.com/llm/managing_llm#supported-providers)
- [Monitoramento e Observabilidade de LLM](https://developer.watson-orchestrate.ibm.com/llm/observability)

---

**💡 Dica Profissional:** Comece com o modelo padrão groq/openai/gpt-oss-120b e só adicione provedores externos quando tiver requisitos específicos que o modelo padrão não consiga atender!
