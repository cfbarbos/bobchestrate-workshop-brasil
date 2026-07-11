# Parte 2b: Usando Regras Personalizadas com o Bob IDE

<p align="center">
  <img src="bobchestrate_part2b.png" alt="Bobchestrate - Configuração" width="700">
</p>

**Duração:** 10 minutos  

**Objetivo:** Aprender a configurar o Bob IDE com regras de desenvolvimento personalizadas para projetos do watsonx Orchestrate

## O Que Você Vai Aprender

- Como criar regras personalizadas para o Bob IDE
- Como configurar o Bob para seguir convenções específicas do projeto
- Como aproveitar regras personalizadas para práticas de desenvolvimento consistentes
- Como usar a regra de desenvolvimento do watsonx Orchestrate

## Por Que Regras Personalizadas Importam

O Bob IDE pode ser configurado com regras personalizadas que orientam seu comportamento ao trabalhar em seus projetos. Essas regras ajudam o Bob a:

- Seguir convenções e padrões específicos do projeto
- Usar a estrutura de pastas correta para diferentes tipos de artefatos
- Aplicar boas práticas automaticamente
- Aproveitar as ferramentas e servidores MCP corretos para sua stack de tecnologia

## Entendendo as Regras Personalizadas do Bob

O Bob IDE suporta regras personalizadas por meio de arquivos `.md` que definem diretrizes específicas do projeto. Essas regras são aplicadas automaticamente quando o Bob trabalha no diretório do seu projeto.

Para mais informações, veja a [documentação oficial do Bob sobre regras personalizadas](https://bob.ibm.com/docs/ide/configuration/rules).

### Localização do Arquivo de Regras

Regras personalizadas devem ser colocadas no diretório `.bob/` do seu projeto:
```
your-project/
├── .bob/
│   └── rules/
│       └── your-rule.md
├── agents/
├── tools/
└── ...
```

## Passo 1: Entendendo a Regra de Desenvolvimento do watsonx Orchestrate

Vamos examinar a regra de desenvolvimento do watsonx Orchestrate que ajuda o Bob a trabalhar de forma eficaz com projetos ADK.

### Estrutura da Regra

Uma boa regra personalizada inclui:

1. **Contexto**: Quando a regra se aplica
2. **Estrutura do Projeto**: Convenções de pastas e organização
3. **Padrões Principais**: Padrões de código e decoradores a serem usados
4. **Integração de Ferramentas**: Quais ferramentas e servidores aproveitar

### Exemplo: Regra de Desenvolvimento do watsonx Orchestrate

Aqui está um exemplo simples de regra de desenvolvimento para projetos do watsonx Orchestrate:

```markdown
## watsonx Orchestrate Development Rule

When working with IBM watsonx Orchestrate or watsonx Orchestrate ADK projects:

1. **Project Structure and folders**: Follow ADK conventions when creating and saving artefacts:
   - tools/ for flows and Python tools
   - agents/ for YAML configurations
   - knowledge_bases/ for knowledge bases
   - models/ for LLM configurations
   - toolkits/ for MCP toolkits
   - import-all.sh for deployment
   - README.md with architecture + workflow diagrams

2. **Key Patterns**:
   - Use @flow decorator for flows
   - Use @tool decorator for Python tools
   - Include inline KVP schemas for document processing
   - Create native agents for document handling
   - Preferably use Command Line Interface to import the agents and tools

3. **MCP Server Integration**:
   - Use `watsonx-orchestrate-adk-docs` MCP server to search IBM watson Orchestrate ADK documentation
   - Leverage MCP tools for finding API references, code examples, and implementation guides
   - Query the knowledge base when uncertain about ADK features or best practices
```

## Passo 2: Configurando Regras Personalizadas no Seu Ambiente

### Baixar o Arquivo de Regras Aprimorado

1. **Crie a estrutura de diretório de regras:**
   ```bash
   mkdir -p .bob/rules
   ```

2. **Baixe o arquivo de regras aprimorado:**
   
      Baixe o arquivo mais completo <a href="https://github.com/juseljuk/bobchestrate-workshop/blob/main/part2b-bob-custom-rules/wxo-dev-rule-enhanced.md" target="_blank">wxo-dev-rule-enhanced.md</a> do repositório do workshop.

      Clique no link acima para visualizar o arquivo, depois clique no botão "Download raw file" no GitHub para baixá-lo e salvá-lo na sua máquina local.

3. **Coloque o arquivo no seu diretório de regras:**
   ```bash
   # Mova o arquivo baixado para o seu diretório .bob/rules
   mv ~/Downloads/wxo-dev-rule-enhanced.md .bob/rules/
   ```

### O Que Há no Arquivo de Regras Aprimorado?

O arquivo de regras aprimorado inclui orientações abrangentes sobre:

- **Estrutura do Projeto** - Organização completa de diretórios
- **Padrões de Desenvolvimento** - Tratamento de erros, logging, conexões
- **Testes e QA** - Estratégias e métricas de avaliação
- **Segurança e Guardrails** - Plugins de pré/pós-invocação, gerenciamento de credenciais
- **Deploy e Canais** - Padrões de deploy multicanal
- **Integração MCP** - Padrões de servidor MCP local e remoto
- **Padrões de Documentação** - Templates de README, documentação de YAML
- **Solução de Problemas** - Erros comuns e estratégias de depuração
- **Otimização de Desempenho** - Uso de tokens, cache, seleção de modelo
- **Referência Rápida** - Todos os comandos CLI com a sintaxe correta

## Passo 3: Verifique se o Bob Reconhece Suas Regras

Peça ao Bob para confirmar que está usando suas regras personalizadas:

```
Bob, what custom rules are you following for this watsonx Orchestrate project?
```

O Bob deve reconhecer a regra de desenvolvimento do watsonx Orchestrate e explicar como aplicará as convenções.


## Passo 4: Teste as Regras Personalizadas

Vamos testar se o Bob segue as regras personalizadas, pedindo que ele crie um novo agente:

```
Bob, create a new agent called "test-rules-agent" that demonstrates you're following the watsonx Orchestrate development conventions.
```
>NOTA: O Bob pode demorar um pouco. Seja paciente 😇 e deixe-o criar o agente e todos os outros arquivos. Fique de olho no chat também, pois o Bob pode pedir para você confirmar algumas das ações.

**O que observar:**

- ✅ O Bob deve salvar o YAML do agente no diretório `agents/`
- ✅ O Bob deve usar as convenções adequadas do ADK na especificação do agente (como a convenção de nomenclatura do agente)
- ✅ O Bob deve referenciar a documentação do servidor MCP quando necessário

## Passo 5: Criando Suas Próprias Regras Personalizadas

Você pode criar regras personalizadas adicionais para suas necessidades específicas. Aqui está um template:

```markdown
## [Your Rule Name]

When working with [technology/framework]:

1. **Project Structure**:
   - [folder1]/ for [purpose]
   - [folder2]/ for [purpose]
   - [file] for [purpose]

2. **Key Patterns**:
   - Use [pattern] for [use case]
   - Follow [convention] when [scenario]
   - Prefer [approach] over [alternative]

3. **Tool Integration**:
   - Use [tool/server] for [purpose]
   - Leverage [feature] when [condition]
   - Query [resource] for [information]

4. **Best Practices**:
   - Always [practice]
   - Never [anti-pattern]
   - Consider [guideline] when [situation]
```

## Benefícios das Regras Personalizadas

### Consistência
- Todos os membros da equipe (e o Bob) seguem as mesmas convenções
- Reduz o atrito na revisão de código
- Mantém a integridade da estrutura do projeto

### Eficiência
- O Bob aplica boas práticas automaticamente
- Menos tempo explicando convenções do projeto
- Onboarding mais rápido para novos desenvolvedores

### Qualidade
- Reforça padrões arquiteturais
- Previne erros comuns
- Aproveita corretamente as ferramentas específicas do projeto

## Casos de Uso Comuns para Regras Personalizadas

1. **Convenções Específicas de Framework**
   - Estrutura de componentes React
   - Organização de aplicações Django
   - Layout de projetos FastAPI

2. **Padrões da Empresa**
   - Convenções de nomenclatura
   - Requisitos de documentação
   - Padrões de teste

3. **Integração de Stack de Tecnologia**
   - Padrões de acesso a banco de dados
   - Diretrizes de design de API
   - Procedimentos de deploy

4. **Padrões Específicos de Domínio**
   - Requisitos de conformidade em saúde
   - Tratamento de dados financeiros
   - Workflows de e-commerce

## Dicas para Escrever Regras Personalizadas Eficazes

### Faça ✅
- **Seja específico**: "Use `@tool` decorator for Python tools" em vez de "Use decorators"
- **Forneça contexto**: Explique quando e por que as regras se aplicam
- **Inclua exemplos**: Mostre implementações concretas
- **Referencie ferramentas**: Mencione servidores MCP ou utilitários específicos
- **Seja conciso**: Foque nas diretrizes essenciais

### Não Faça ❌
- **Não seja vago**: Evite "siga as boas práticas" sem especificidades
- **Não sobrecarregue**: Regras demais tornam-se difíceis de seguir
- **Não contradiga**: Garanta que as regras funcionem em harmonia
- **Não esqueça de atualizar**: Mantenha as regras atualizadas com a evolução do projeto

## Solução de Problemas

### O Bob Não Está Seguindo Minhas Regras

**Verifique:**

1. O arquivo de regras está no diretório `.bob/rules/`
3. A sintaxe da regra é markdown válido
4. O Bob foi reiniciado ou atualizado

**Solução:**
```
Bob, please reload your custom rules and confirm you can see the watsonx Orchestrate development rule.
```

### As Regras Entram em Conflito Entre Si

**Solução:**

- Revise todos os arquivos de regras em `.bob/rules/`
- Consolide regras sobrepostas
- Estabeleça uma ordem de prioridade clara
- Remova ou atualize diretrizes conflitantes

### O Bob Interpreta Mal uma Regra

**Solução:**

- Torne a regra mais específica<
- Adicione exemplos para esclarecer a intenção
- Divida regras complexas em passos mais simples
- Teste com o Bob e itere

## Principais Conclusões

✅ Regras personalizadas orientam o comportamento do Bob nos seus projetos  
✅ As regras devem ser específicas, contextuais e acionáveis  
✅ O diretório `.bob/rules/` contém diretrizes específicas do projeto  
✅ Projetos do watsonx Orchestrate se beneficiam de regras específicas do ADK  
✅ Boas regras melhoram a consistência, a eficiência e a qualidade do código  

## Próximos Passos

Agora que você entende como configurar o Bob com regras personalizadas, você está pronto para adicionar recursos mais poderosos aos seus agentes!

Continue para a [Parte 3: Adicionando Ferramentas Personalizadas](../part3-custom-tools/README.md) →

## Recursos Adicionais

- [Documentação do Bob IDE](https://docs.bob-ide.com/custom-rules)
- [Boas Práticas do watsonx Orchestrate ADK](https://developer.watson-orchestrate.ibm.com/getting_started/best_practices)
- [Diretrizes de Estrutura de Projeto](https://developer.watson-orchestrate.ibm.com/getting_started/project_structure)

---

**💡 Dica Profissional:** Comece com um arquivo de regras simples e expanda-o conforme você descobre padrões no seu projeto. Deixe o Bob ajudá-lo a refinar as regras com base no uso real!
