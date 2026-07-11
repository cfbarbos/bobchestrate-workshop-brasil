# Exercícios da Parte 3: Praticando a Construção de Ferramentas

<p align="center">
  <img src="../bobchestrate_part3_exercises.png" alt="Bobchestrate - Exercises for Part 2" width="700">
</p>

Complete estes exercícios para dominar a criação de ferramentas personalizadas.

## Exercício 1: Ferramenta de Calculadora (Fácil)

**Objetivo:** Criar uma ferramenta que realiza cálculos matemáticos

**Tarefa:** Crie uma ferramenta de calculadora que possa somar, subtrair, multiplicar e dividir dois números.

**Requisitos:**<br>
- Nome da função: `calculate`<br>
- Parâmetros: `operation` (string: "add", "subtract", "multiply", "divide"), `num1` (float), `num2` (float)<br>
- Deve tratar divisão por zero<br>
- Deve validar o parâmetro operation

**Peça ajuda ao Bob:**
```
Bob, create a calculator tool for watsonx Orchestrate that can add, subtract, multiply, and divide two numbers
```

**Casos de teste:**<br>
- Calcular 10 + 5 = 15<br>
- Calcular 20 - 8 = 12<br>
- Calcular 6 * 7 = 42<br>
- Calcular 100 / 4 = 25<br>
- Calcular 10 / 0 = Erro

**Critérios de sucesso:**<br>
- Todas as operações funcionam corretamente<br>
- Divisão por zero é tratada de forma adequada<br>
- Operações inválidas retornam erros úteis

---

## Exercício 2: Ferramenta Validadora de E-mail (Fácil)

**Objetivo:** Criar uma ferramenta que valida endereços de e-mail

**Tarefa:** Construa uma ferramenta que verifica se um endereço de e-mail é válido.

**Requisitos:**<br>
- Nome da função: `validate_email`<br>
- Parâmetro: `email` (string)<br>
- Deve verificar símbolo @, domínio e formato básico<br>
- Retornar resultado da validação com explicação

**Peça ajuda ao Bob:**
```
Bob, create an email validator tool that checks if an email address is properly formatted
```

**Casos de teste:**<br>
- user@example.com → Válido<br>
- invalid.email → Inválido (sem @)<br>
- user@domain → Inválido (sem TLD)<br>
- @example.com → Inválido (sem nome de usuário)

**Critérios de sucesso:**<br>
- Identifica corretamente e-mails válidos<br>
- Fornece mensagens de erro claras para e-mails inválidos<br>
- Trata casos extremos

---

## Exercício 3: Ferramenta Conversora de Temperatura (Médio)

**Objetivo:** Criar uma ferramenta que converte entre unidades de temperatura

**Tarefa:** Construa uma ferramenta que converte temperaturas entre Celsius, Fahrenheit e Kelvin.

**Requisitos:**<br>
- Nome da função: `convert_temperature`<br>
- Parâmetros: `value` (float), `from_unit` (string), `to_unit` (string)<br>
- Suporte a: Celsius, Fahrenheit, Kelvin<br>
- Validar que valores em Kelvin não fiquem abaixo do zero absoluto

**Peça ajuda ao Bob:**
```
Bob, create a temperature converter tool that converts between Celsius, Fahrenheit, and Kelvin
```

**Casos de teste:**<br>
- 0°C para Fahrenheit = 32°F<br>
- 100°C para Kelvin = 373.15K<br>
- 32°F para Celsius = 0°C<br>
- -300K = Erro (abaixo do zero absoluto)

**Critérios de sucesso:**<br>
- Todas as conversões são precisas<br>
- Valida os intervalos de entrada<br>
- Trata todas as combinações de unidades

---

## Exercício 4: Ferramenta Formatadora de Dados (Médio)

**Objetivo:** Criar uma ferramenta que formata dados de diferentes maneiras

**Tarefa:** Construa uma ferramenta que recebe dados estruturados e os formata como JSON, CSV ou uma tabela em markdown.

**Requisitos:**<br>
- Nome da função: `format_data`<br>
- Parâmetros: `data` (lista de dicts), `format` (string: "json", "csv", "table")<br>
- Deve tratar dados vazios<br>
- Deve criar a formatação adequada para cada tipo

**Peça ajuda ao Bob:**
```
Bob, create a data formatter tool that can output data as JSON, CSV, or markdown table
```

**Dados de teste:**
```python
[
    {"name": "Alice", "age": 30, "city": "NYC"},
    {"name": "Bob", "age": 25, "city": "LA"}
]
```

**Critérios de sucesso:**<br>
- A saída em JSON é um JSON válido<br>
- A saída em CSV tem cabeçalhos e linhas adequados<br>
- A saída em tabela está formatada corretamente em markdown<br>
- Trata dados vazios de forma adequada

---

## Exercício 5: Ferramenta Analisadora de Texto (Avançado)

**Objetivo:** Criar uma ferramenta que analisa texto e fornece estatísticas

**Tarefa:** Construa uma ferramenta que analisa um texto e retorna contagem de palavras, contagem de caracteres, contagem de frases e tempo de leitura.

**Requisitos:**<br>
- Nome da função: `analyze_text`<br>
- Parâmetro: `text` (string)<br>
- Calcular: contagem de palavras, contagem de caracteres, contagem de frases, comprimento médio de palavra, tempo estimado de leitura<br>
- Tempo de leitura: assumir 200 palavras por minuto

**Peça ajuda ao Bob:**
```
Bob, create a text analyzer tool that provides statistics about a piece of text including word count, character count, and reading time
```

**Texto de teste:**
```
"The quick brown fox jumps over the lazy dog. This is a test sentence."
```

**Saída esperada:**
- Palavras: 15<br>
- Caracteres: 68<br>
- Frases: 2<br>
- Comprimento médio de palavra: ~4.5<br>
- Tempo de leitura: ~5 segundos

**Critérios de sucesso:**<br>
- Todas as contagens são precisas<br>
- O cálculo do tempo de leitura é razoável<br>
- Trata texto vazio<br>
- Trata texto sem pontuação

---

## Exercício 6: Ferramenta de Busca de Produtos (Avançado)

**Objetivo:** Criar uma ferramenta que pesquisa em um catálogo de produtos

**Tarefa:** Construa uma ferramenta que pesquisa produtos por nome, categoria ou faixa de preço.

**Requisitos:**<br>
- Nome da função: `search_products`<br>
- Parâmetros: `query` (string, opcional), `category` (string, opcional), `min_price` (float, opcional), `max_price` (float, opcional)<br>
- Usar um banco de dados de produtos simulado (lista de dicts)<br>
- Suportar correspondência parcial de nome<br>
- Retornar resultados ordenados

**Peça ajuda ao Bob:**
```
Bob, create a product search tool with a mock database that can search by name, category, and price range
```

**Banco de dados simulado:**
```python
products = [
    {"id": 1, "name": "Laptop", "category": "Electronics", "price": 999.99},
    {"id": 2, "name": "Mouse", "category": "Electronics", "price": 29.99},
    {"id": 3, "name": "Desk", "category": "Furniture", "price": 299.99},
    {"id": 4, "name": "Chair", "category": "Furniture", "price": 199.99},
]
```

**Casos de teste:**<br>
- Buscar "Laptop" → Encontra o laptop<br>
- Categoria "Electronics" → Encontra laptop e mouse<br>
- Faixa de preço $100-$500 → Encontra desk e chair<br>
- Filtros combinados → Múltiplos critérios

**Critérios de sucesso:**<br>
- Todos os filtros de busca funcionam<br>
- A correspondência parcial funciona<br>
- Os resultados são ordenados por relevância<br>
- Retorna lista vazia quando não há correspondências

---

## Exercício 7: Ferramenta de Agendamento de Compromissos (Avançado)

**Objetivo:** Criar uma ferramenta que verifica disponibilidade de horários

**Tarefa:** Construa uma ferramenta que verifica se um horário está disponível e agenda compromissos.

**Requisitos:**<br>
- Nome da função: `schedule_appointment`<br>
- Parâmetros: `date` (string), `time` (string), `duration_minutes` (int), `customer_name` (string)<br>
- Manter uma agenda simples em memória<br>
- Verificar conflitos<br>
- Horário comercial: 9h - 17h, de segunda a sexta

**Peça ajuda ao Bob:**
```
Bob, create an appointment scheduler tool that checks availability and books time slots
```

**Casos de teste:**<br>
- Agendar 2024-03-20 às 10:00 por 30 minutos → Sucesso<br>
- Agendar o mesmo horário novamente → Erro de conflito<br>
- Agendar às 8:00 → Fora do horário comercial<br>
- Agendar no sábado → Erro de fim de semana

**Critérios de sucesso:**<br>
- Detecta conflitos de agendamento<br>
- Valida o horário comercial<br>
- Valida o formato de data/hora<br>
- Armazena os compromissos corretamente

---

## Desafio Bônus: Agente com Múltiplas Ferramentas

**Objetivo:** Criar um agente que usa várias ferramentas em conjunto

**Tarefa:** Crie um agente "Assistente Pessoal" que use pelo menos 3 das suas ferramentas personalizadas.

**Requisitos:**<br>
- O agente deve escolher de forma inteligente qual ferramenta usar<br>
- O agente deve encadear ferramentas quando necessário<br>
- O agente deve tratar erros de ferramentas de forma adequada<br>

**Exemplo de fluxo de trabalho:**
```
User: "Calculate 15% tip on $85.50 and format the result as a table"
Agent: 
1. Uses calculator tool: 85.50 * 0.15 = 12.83
2. Uses formatter tool to create table with original amount, tip, and total
```

**Peça ajuda ao Bob:**
```
Bob, create an agent that uses my calculator, formatter, and text analyzer tools together
```

**Critérios de sucesso:**<br>
- O agente usa múltiplas ferramentas de forma apropriada<br>
- O agente encadeia ferramentas quando é lógico<br>
- O agente fornece respostas coerentes<br>
- O agente trata falhas de ferramentas

---

## Exercício de Depuração

**Objetivo:** Corrigir ferramentas quebradas

**Tarefa:** Esta ferramenta tem vários bugs. Encontre-os e corrija-os!

```python
from ibm_watsonx_orchestrate.agent_builder.tools import tool

@tool
def broken_calculator(num1, num2, operation):
    """Performs calculations"""
    if operation == "add":
        return num1 + num2
    elif operation == "subtract":
        return num1 - num2
    elif operation == "multiply":
        return num1 * num2
    elif operation == "divide":
        return num1 / num2
```

**Problemas a encontrar:**<br>
1. Type hints ausentes<br>
2. Nenhuma validação de entrada<br>
3. Divisão por zero não tratada<br>
4. Nenhuma documentação do tipo de retorno<br>
5. Docstring vaga<br>
6. Nenhum tratamento de erro<br>
7. Não retorna uma resposta estruturada

**Peça ajuda ao Bob:**
```
Bob, review this calculator tool and identify all the problems: [paste code]
```

---

## Perguntas de Reflexão

Depois de concluir os exercícios:

1. **O que faz uma boa ferramenta?**
   - Propósito claro e específico
   - Validação de entrada abrangente
   - Saída estruturada e consistente
   - Bom tratamento de erros
   - Documentação útil

2. **Como você testa ferramentas de forma eficaz?**
   - Testar o caminho feliz
   - Testar casos extremos
   - Testar condições de erro
   - Testar com um agente real

3. **Quando você deve criar uma nova ferramenta versus modificar uma existente?**
   - Nova funcionalidade → nova ferramenta
   - Correção de bug/melhoria → modificar a existente
   - Manter as ferramentas focadas e com propósito único

4. **Como o Bob pode ajudar você a construir ferramentas melhores?**
   - Gerar código inicial
   - Revisar em busca de problemas
   - Sugerir melhorias
   - Escrever casos de teste

---

## Próximos Passos

Depois de dominar as ferramentas personalizadas, você está pronto para adicionar bases de conhecimento e criar agentes colaboradores!

Continue para [Parte 3b: AI Gateway e provedores de modelos externos](../part3b-ai-gateway-models/README.md) →
