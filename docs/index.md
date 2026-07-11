# Bobchestrate Workshop - Construindo Agentes de IA com watsonx Orchestrate e IBM Bob

![Logo do Workshop](Bobchestrate_Workshop_logo_new.png)

## Um Workshop Prático para Desenvolvimento de IA Agêntica

Bem-vindo! Este workshop vai guiar você na construção de agentes de IA usando o IBM watsonx Orchestrate. Você vai usar o IBM Bob, um assistente de codificação com IA, para ajudar você ao longo do caminho.

## Visão Geral do Workshop

**Duração:** 270-300 minutos (4,5-5 horas) para o workshop completo

Essa estimativa inclui:

- Tempo de instrução principal: 220 minutos
- Configuração e resolução de problemas: 20-30 minutos
- Pausas curtas: 15-20 minutos
- Perguntas e discussão: 15-30 minutos

**Opções Alternativas:**

- **Workshop Principal** (Partes 1-8): 240-270 minutos (4-4,5 horas)
- **Somente Exercício Avançado** (Parte 1 + Parte 9): 60-75 minutos (1-1,25 horas) - configuração + orquestração multiagente como exercício independente

**Nível:** Iniciante a Intermediário (Avançado para a Parte 9)

**Pré-requisitos:**

- Computador com acesso à internet, sistema operacional Windows, macOS ou Linux, pelo menos 8GB de RAM e 500 MB de espaço livre em disco
- Conhecimento básico de Python e Python 3.11-3.13 instalado ([https://www.python.org/downloads/](https://www.python.org/downloads/))
- uv instalado ([https://pypi.org/project/uv/](https://pypi.org/project/uv/))
- Acesso ao watsonx Orchestrate SaaS (fornecido pelo instrutor ou você pode usar o seu próprio)
- IBM Bob IDE instalado (trial ou fornecido pelo instrutor)

## O Que Você Vai Construir

Ao longo deste workshop, você vai construir agentes de IA progressivamente mais sofisticados:

### 1. Agente Hello World (Parte 2)
Seu primeiro agente simples para entender o básico de configuração e comportamento de agentes.

### 2. Sistema de Suporte ao Cliente (Partes 3-5)
Uma solução completa de suporte ao cliente com:

- **Ferramentas Python personalizadas** para verificação de status de pedidos e processamento de reembolsos
- **Integração com base de conhecimento** para tratamento de FAQ
- **Agente de escalonamento especializado** para questões complexas
- **Diretrizes e guardrails de segurança** para IA responsável

### 3. Sistema de Catálogo de Produtos (Parte 6)
Um **agente potencializado por servidor MCP** que demonstra integração com backend:

- Busca e detalhes de produtos
- Verificação de estoque
- Recomendações de produtos
- Arquitetura de servidor MCP reutilizável

### 4. Avaliações de Agentes e Red-Teaming (Parte 7)
Aprenda a **avaliar e proteger** seus agentes:

- Criação de conjuntos de dados de avaliação abrangentes
- Execução de avaliações automatizadas
- Técnicas de red-teaming para testes de segurança
- Identificação e correção de vulnerabilidades
- Medição de métricas de desempenho do agente

### 5. Testes e Implantação (Parte 8)
Aprenda a **testar e implantar** seu agente de suporte ao cliente:

- Estratégias abrangentes de teste
- Testes unitários e de integração
- Boas práticas de implantação
- Monitoramento e observabilidade
- Checklist de prontidão para produção

Cada sistema constrói sobre os conceitos das partes anteriores, ensinando você a criar soluções de IA agêntica cada vez mais sofisticadas.

## Estrutura do Workshop

### [Parte 1: Configuração e Ambiente](part1-setup/README.md) (15 min)
- Configurar credenciais do watsonx Orchestrate
- Verificar se o Bob está funcionando como seu parceiro de desenvolvimento de IA
- Entender a estrutura do projeto
- Configurar seu ambiente de desenvolvimento

### [Parte 2: Construindo Seu Primeiro Agente](part2-first-agent/README.md) (20 min)
- Criar um agente simples "Hello World"
- Entender instruções e comportamento de agentes
- Testar seu agente com a interface de chat
- Aprender a usar o Bob para ajudar a depurar problemas

### [Parte 2b: Usando Regras Personalizadas com o Bob IDE](part2b-bob-custom-rules/README.md) (10 min)
- Aprender a configurar o Bob com regras de desenvolvimento personalizadas
- Entender a regra de desenvolvimento do watsonx Orchestrate
- Configurar convenções específicas do projeto para o Bob
- Criar suas próprias regras personalizadas para desenvolvimento consistente

### [Parte 3: Adicionando Ferramentas Personalizadas](part3-custom-tools/README.md) (30 min)
- Criar uma ferramenta Python para verificar status de pedidos
- Criar uma ferramenta para processar solicitações de reembolso
- Importar ferramentas para o seu agente
- Usar o Bob para ajudar a escrever e depurar código de ferramentas

### [Parte 3b: AI Gateway e Uso de Diferentes Modelos](part3b-ai-gateway-models/README.md) (25 min)
- Entender a arquitetura do AI Gateway
- Aprender sobre diferentes provedores de LLM e modelos
- Configurar agentes com diferentes modelos
- Comparar desempenho e custos de modelos
- Criar agentes de roteamento inteligente de modelos
- Boas práticas para seleção de modelos

### [Parte 4: Bases de Conhecimento e Colaboradores](part4-knowledge/README.md) (25 min)
- Adicionar uma base de conhecimento para FAQs
- Criar um agente de escalonamento especializado
- Conectar agentes como colaboradores
- Testar o fluxo completo de suporte ao cliente

### [Parte 5: Diretrizes e Guardrails de Agentes](part5-guidelines-guardrails/README.md) (20 min)
- Escrever diretrizes abrangentes para agentes
- Implementar guardrails de segurança de conteúdo
- Criar plugins de filtragem de entrada/saída
- Testar medidas de segurança e conformidade
- Aprender boas práticas de IA responsável

### [Parte 6: Servidores MCP - Conectando a Serviços de Backend](part6-mcp-servers/README.md) (25 min)
- Entender o que são servidores MCP e seus benefícios
- Criar um servidor MCP em Python com múltiplas ferramentas
- Definir schemas de ferramentas e implementar a lógica das ferramentas
- Importar servidores MCP para o watsonx Orchestrate
- Usar ferramentas de servidor MCP nos seus agentes
- Aprender boas práticas e padrões de MCP

### [Parte 6b: Fluxos de Trabalho Agênticos - Orquestração Determinística de Ferramentas](part6b-agentic-workflows/README.md) (25-30 min)
- Entender o que são fluxos de trabalho agênticos e quando usá-los
- Aprender a diferença entre fluxos de trabalho e abordagens baseadas em agentes
- Construir fluxos de trabalho determinísticos usando o Flow Builder
- Implementar mapeamento de parâmetros e ramificação condicional
- Criar fluxos de trabalho 60% mais rápidos e 80% mais baratos que agentes
- Testar e implantar fluxos de trabalho para processos de negócio fixos

### [Parte 7: Avaliações de Agentes e Red-Teaming](part7-agent-evaluation/README.md) (30-35 min)
- Criar conjuntos de dados de avaliação abrangentes
- Executar avaliações automatizadas com a CLI do watsonx Orchestrate
- Realizar exercícios de red-teaming para testar a segurança do agente
- Identificar e corrigir vulnerabilidades do agente
- Medir métricas de desempenho do agente
- Implementar correções com base nos resultados da avaliação

### [Parte 8: Testes e Implantação](part8-deployment/README.md) (20 min)
- Testar seu agente minuciosamente
- Implantar em diferentes ambientes
- Gerar código de incorporação do webchat
- Monitorar o desempenho do agente

### [Parte 9: Orquestração Multiagente e Fluxos de Trabalho](part9-multi-agent-orchestration/README.md) (30 min)
- Entender quando e por que usar sistemas multiagente
- Projetar agentes especialistas focados para domínios específicos
- Criar agentes orquestradores com roteamento inteligente
- Gerenciar contexto e transferências entre agentes
- Implementar fluxos de trabalho multiagente complexos
- Aprender boas práticas para hierarquias de agentes
- **Exercício avançado independente** - Construir um sistema completo de planejamento de viagens

## Como o Bob Ajuda Você

Ao longo deste workshop, você vai usar o Bob para:

- **Gerar código**: "Bob, crie uma ferramenta Python que verifica o status do pedido"
- **Depurar problemas**: "Bob, por que meu agente não está chamando a ferramenta de reembolso?"
- **Explicar conceitos**: "Bob, explique como funcionam as instruções de agente"
- **Refatorar código**: "Bob, melhore o tratamento de erros na minha ferramenta"
- **Criar testes**: "Bob, escreva testes para minha ferramenta de status de pedido"

## Objetivos de Aprendizado

Ao final deste workshop, você vai:

- ✅ Entender a arquitetura de agentes do watsonx Orchestrate
- ✅ Criar e configurar agentes usando especificações YAML
- ✅ Construir ferramentas Python personalizadas para lógica de negócio específica
- ✅ Integrar bases de conhecimento para tratamento de FAQ
- ✅ Usar colaboradores de agentes para fluxos de trabalho complexos
- ✅ Configurar e usar diferentes modelos de IA através do AI Gateway
- ✅ Implementar diretrizes e guardrails de segurança
- ✅ Criar e usar servidores MCP para integração com backend
- ✅ Projetar e orquestrar sistemas multiagente
- ✅ Construir agentes de IA responsáveis
- ✅ Aproveitar o Bob como um parceiro de programação com IA
- ✅ Testar e implantar agentes em produção

## Dicas para o Sucesso

1. **Peça ajuda ao Bob**: Não hesite em fazer perguntas ao Bob ao longo do workshop
2. **Experimente**: Tente modificar os exemplos para ver o que acontece
3. **Leia as mensagens de erro**: Elas geralmente dizem exatamente o que está errado
4. **Teste incrementalmente**: Construa e teste uma funcionalidade de cada vez
5. **Use a documentação**: O Bob pode pesquisar a documentação do watsonx Orchestrate para você

## Recursos Adicionais

- [Prompts Úteis do Bob](bob-prompts/helpful-prompts.md)
- [Documentação do watsonx Orchestrate](https://developer.watson-orchestrate.ibm.com/)
- [Guia de Ferramentas Python](https://developer.watson-orchestrate.ibm.com/tools/create_tool)
- [Referência da API do Agent Builder](https://developer.watson-orchestrate.ibm.com/apis/agents/)
- [Fórum da Comunidade](https://community.ibm.com/community/user/groups/community-home?CommunityKey=3ad46381-9535-462e-85c9-568b21f4b067)

## Precisa de Ajuda?

- Pergunte ao Bob: "Bob, estou travado em [problema específico]"
- Revise o guia de bob-prompts para prompts úteis
- Consulte a documentação do watsonx Orchestrate

## Relatando problemas e pedindo melhorias

Se você tiver algum problema ou sugestão de melhoria, por favor abra uma issue no [repositório Bobchestrate](https://github.com/juseljuk/bobchestrate-workshop/issues) - você vai precisar de uma conta no GitHub para isso. Saúde 🍻

## Começando

Vamos começar! 🚀  Vá para a [Parte 1: Configuração](part1-setup/README.md) →
