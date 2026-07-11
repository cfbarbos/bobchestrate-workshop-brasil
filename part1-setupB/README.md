# Parte 1B: Configuração e Ambiente (VM do Workshop)

**Duração:** 15 minutos

**Objetivo:** Deixar seu ambiente de desenvolvimento pronto para construir agentes do watsonx Orchestrate, usando a VM disponibilizada para o workshop.

Siga este guia se você estiver usando a VM disponibilizada para o workshop. Se preferir instalar tudo localmente na sua máquina, siga o setup em [Parte 1: Configuração e Ambiente](../part1-setup/README.md).

   > **Nota:** Seu instrutor fornecerá como acessar a VM via remote desktop da sua maquina.

## Passo 1: Atualizar o ADK do watsonx Orchestrate

Abra um terminal:

<img src="images/image-1.png" alt="Prompt de comando do Windows" width="600px">

Execute o comando abaixo para atualizar o ADK:

```bash
pip install --upgrade ibm-watsonx-orchestrate
```


Valide a versão instalada:

```bash
orchestrate --version
```

<img src="images/image-3.png" alt="Saída do comando orchestrate --version" width="500px">

### ❗️ IMPORTANTE ❗️ ###
> A versão precisa ser a **2.12.0**.

## Passo 2: Atualizar o IBM Bob

1. Faça o download do Bob em: [bob.ibm.com/download](https://bob.ibm.com/download)

   <img src="images/image-4.png" alt="Página de download do IBM Bob" width="600px">

2. Execute o `.exe` com **Run as administrator** (mantenha o padrão — não mude o endereço de instalação)

   <img src="images/image-5.png" alt="Menu de contexto executando o instalador do Bob como administrador" width="500px">

3. Abra o Bob. Se aparecer a opção, pode clicar em **Migrate all**

   <img src="images/image-6.png" alt="Tela de boas-vindas do Bob com opção de migração" width="700px">

4. Faça login com o seu usuário (seu instrutor fornecerá o usuário e senha), clicando em **Log in to Bob**

   <img src="images/image-7.png" alt="Tela de boas-vindas do Bob com opção de login" width="700px">

5. Clique em **Allow**

   <img src="images/image-8.png" alt="Diálogo pedindo permissão para login no Bob" width="500px">

6. Clique em **Open** para abrir o site no navegador

   <img src="images/image-9.png" alt="Diálogo perguntando se deseja abrir o site externo" width="500px">

7. Na página que abrir no navegador, informe seu usuário (seu instrutor fornecerá o usuário e senha) e continue o login
> **Nota:** Seu instrutor fornecerá o usuário e senha

   <img src="images/image-10.png" alt="Página de login do IBM Bob solicitando SSO/IBMid" width="500px">
   <img src="images/image-11.png" alt="Página de login do IBM solicitando senha" width="500px">

8. Será solicitado um código de verificação enviado ao seu e-mail

   > **Nota:** Seu instrutor fornecerá como acessar o duplo fator de autenticação. Abra o e-mail de verificação, copie o código recebido e digite-o na página, usando o código que seu instrutor te forneceu.

   <img src="images/image-12.png" alt="Página solicitando o código enviado por e-mail" width="500px">
   <img src="images/image-13.png" alt="Código de verificação preenchido" width="500px">

9. Clique em **Open IBM Bob**

   <img src="images/image-14.png" alt="Diálogo para abrir o IBM Bob" width="500px">

## Passo 3: Abrir a Pasta no IBM Bob IDE

Quando o Bob IDE abrir:

1. Clique em **File** → **Open Folder**

   <img src="images/image-15.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="350px">

2. Navegue até a pasta `Documents`, clique em **New folder** e crie a pasta `bobchestrate-ws`. Selecione-a e clique em **Open**
```bash
bobchestrate-ws
```


   <img src="images/image-16.png" alt="Diálogo Open Folder criando a pasta bobchestrate-ws" width="600px">

3. Clique em **Yes, I trust the author** para confiar no workspace

   <img src="images/image-17.png" alt="Diálogo de confiança no workspace" width="500px">

O workspace vazio será aberto.

## Passo 4: Instalar os Servidores MCP do watsonx Orchestrate

Instale os servidores MCP do watsonx Orchestrate através da extensão ADK:

1. Abra a Paleta de Comandos no IBM Bob IDE (`Cmd+Shift+P` no Mac / `Ctrl+Shift+P` no Windows/Linux)
2. Comece a digitar "**watsonx Orchestrate: Install WXO MCP Servers**" e selecione essa opção
3. Aguarde a conclusão da instalação
4. Você deverá ver uma mensagem de confirmação de que os servidores MCP foram instalados com sucesso

**Verifique a instalação:**

Para confirmar que os servidores MCP estão instalados e funcionando:

1. Abra o painel de chat do Bob no IBM Bob IDE
2. Pergunte ao Bob: `What MCP servers are available?`
```bash
What MCP servers are available?
```
3. Você deverá ver os seguintes servidores MCP listados:
   - `watsonx-orchestrate-adk` — ferramentas para interagir com o watsonx Orchestrate (listar agentes, ferramentas etc.)
   - `watsonx-orchestrate-adk-docs` — acesso à documentação do watsonx Orchestrate

Alternativamente, você pode verificar a configuração dos servidores MCP:

1. Abra a Paleta de Comandos (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Digite "**MCP Servers**" e selecione essa opção
3. Verifique se os servidores MCP do watsonx Orchestrate estão listados na configuração e ambos marcados com um ponto verde

   <img src="images/image-18.png" alt="Painel de configuração do MCP com os servidores watsonx Orchestrate ativos" width="500px">

> **Nota:** Pode levar alguns segundos após a instalação para que ambos os servidores MCP apareçam na lista.

Os servidores MCP fornecem:

- Acesso à documentação do watsonx Orchestrate
- Integração com o watsonx Orchestrate ADK
- Ferramentas para listar agentes, ferramentas e outros recursos
- Recursos aprimorados do Bob para desenvolvimento com watsonx Orchestrate

## Passo 5: Importar o Modo WXO Agent Architect

Importe um modo personalizado pré-configurado, especializado na construção de agentes do watsonx Orchestrate.

> **Nota:** O IBM Bob Marketplace tem muitos modos pré-configurados para o IBM Bob IDE, incluindo um modo para construir agentes do watsonx Orchestrate. Infelizmente, o marketplace atualmente não está disponível para quem não é da IBM, mas estará em breve. Este passo orienta como importar um modo personalizado manualmente.

**Baixe o arquivo de configuração do modo:**

1. O arquivo está localizado em: [wxo-agent-architect-export.yaml](files/wxo-agent-architect-export.yaml)
2. Clique no botão **Download raw file**

   <img src="images/image-19.png" alt="Botão Download raw file" width="350px">

3. Salve o arquivo na sua pasta de Downloads ou em um local de fácil acesso

**Importe o modo:**

1. Abra a Paleta de Comandos no IBM Bob IDE (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Digite "**Modes**" e selecione essa opção
3. Clique no ícone **Import** no painel de modos

   <img src="images/image-20.png" alt="Ícone Import no painel de modos" width="400px">

4. Selecione o arquivo `wxo-agent-architect-export.yaml` que você baixou e clique em **Open**
5. Você deverá ver uma mensagem de confirmação de que o modo foi importado com sucesso e vê-lo aparecer no painel de modos

O modo importado "WXO Agent Architect" inclui:

- **Definição de Papel**: especializado na construção de agentes do watsonx Orchestrate
- **Instruções Personalizadas**: orientação sobre o uso de servidores MCP para o desenvolvimento de agentes
- **Integração com Servidor MCP**: usa automaticamente os servidores `watsonx-orchestrate-adk` e `watsonx-orchestrate-adk-docs`
- **Grupos de Ferramentas**: acesso a ferramentas de leitura, edição, navegador, comando e MCP

**Verifique o modo:**

1. Abra o painel de chat do Bob, se ainda não estiver aberto
2. Clique no seletor de modo
3. Você deverá ver "WXO Agent Architect" na lista de modos disponíveis
4. Selecione o modo **WXO Agent Architect**

   <img src="images/image-21.png" alt="Seletor de modos com WXO Agent Architect selecionado" width="450px">

5. Pergunte ao Bob: `What can you help me with in this mode?`
```bash
What can you help me with in this mode?
```

6. O Bob deverá responder com informações sobre a construção de agentes do watsonx Orchestrate e mencionar os servidores MCP disponíveis

## Passo 6: Obter a Chave de API e a URL de API do watsonx Orchestrate

Para o workshop, usaremos o watsonx Orchestrate ADK para interagir com uma instância do watsonx Orchestrate SaaS. O ADK requer sua chave de API e URL de API para autenticar e conectar-se à sua instância.

> **Nota:** Seu instrutor fornecerá a chave de API e a URL de API para sua instância do watsonx Orchestrate. Se você estiver usando sua própria instância, siga as instruções opcionais abaixo.

### OPCIONAL: Usando sua própria instância do watsonx Orchestrate SaaS

**Para gerar uma chave de API para o ADK:**

1. No seu console do watsonx Orchestrate, clique no ícone do seu **perfil** no canto superior direito
2. Selecione **Settings** no menu suspenso
3. Navegue até a aba **API details**
4. Clique no botão **Generate API key**

   <img src="images/image-22.png" alt="Botão Generate API key" width="350px">

5. Quando a chave for gerada, clique em **Copy** para salvá-la na sua área de transferência
6. **Importante**: copie a chave de API imediatamente e armazene-a com segurança. A chave só será exibida uma vez — se você perdê-la, precisará criar uma nova

> **Boa prática:** Trate sua chave de API como uma senha. Nunca a envie para o controle de versão nem a compartilhe publicamente.

**Para obter a URL de API:**

Copie a **Service instance URL** das informações em API details. Esta é a URL base da sua instância do watsonx Orchestrate.

<img src="images/image-23.png" alt="Campo Service instance URL" width="700px">

## Passo 7: Configurar o Ambiente do ADK

#### Opção A: Usando a CLI do ADK — confira a Opção B antes de decidir 😉

1. Abra uma janela de terminal dentro do Bob IDE: na barra de menu principal, selecione **Terminal** → **New Terminal**. Observe que seu ambiente virtual Python é ativado automaticamente

   <img src="images/image-24.png" alt="Menu Terminal com a opção New Terminal" width="700px">
   <img src="images/image-25.png" alt="Terminal aberto com o ambiente virtual ativado automaticamente" width="700px">

2. Execute o seguinte comando no terminal para adicionar seu ambiente:

   ```bash
   orchestrate env add -n <your-env-name> -u <your-api-url>
   ```
   Onde `<your-env-name>` é um nome que você escolhe para o ambiente (por exemplo, `my-wxo-cloud`) e `<your-api-url>` é a URL obtida no Passo 6. Você deverá ver a mensagem: `[INFO] Environment '<your-env-name>' has been created`

3. Execute o seguinte comando para ativar o ambiente:

   ```bash
   orchestrate env activate <your-env-name> -a <your-api-key>
   ```
   Onde `<your-api-key>` é a chave de API obtida no Passo 6. Você deverá ver a mensagem: `[INFO] Environment '<your-env-name>' is now active`. Isso significa que seu ambiente está ativo e pronto para uso com o ADK. Você pode ignorar o aviso sobre o Auth Type.

#### Opção B: Usando o Bob para ajudá-lo 😃

Agora que você tem os servidores MCP do watsonx Orchestrate e o modo WXO Agent Architect habilitados, você pode usar o Bob para ajudá-lo na configuração.

1. Certifique-se de ter o modo **WXO Agent Architect** selecionado no chat do Bob. Em seguida, peça ao Bob para criar um script para adicionar e ativar um novo ambiente watsonx Orchestrate para o ADK:

   ```
   Create a simple shell script to add and activate new watsonx Orchestrate SaaS environment for the ADK. I have the environment URL and API key ready.
   ```

   <img src="images/image-26.png" alt="Prompt pedindo ao Bob para criar o script de ambiente" width="450px">

2. Quando o Bob começar a trabalhar, ele pedirá permissão para acessar o servidor MCP `watsonx-orchestrate-adk-docs`. Clique no botão **Approve** para permitir o acesso à documentação

   <img src="images/image-27.png" alt="Diálogo de aprovação de acesso ao servidor MCP watsonx-orchestrate-adk-docs" width="400px">

   > **Nota:** Você também pode marcar a caixa "Always allow" para sempre permitir que o Bob acesse o servidor MCP. Outra opção é habilitar a **Auto-approval**, especificando as permissões que deseja conceder.

   > **Nota:** O Bob pode pedir para você aprovar o acesso ao servidor MCP várias vezes — ele acessa o servidor para obter informações mais detalhadas conforme aprende sobre a configuração do ambiente. A recomendação é habilitar a **Auto-approval** para os servidores MCP, evitando conceder a permissão manualmente toda vez.

3. Depois que o Bob criar o script (por exemplo, `add_wxo_env.sh` — o nome pode ser diferente para você), ele pedirá permissão para salvá-lo. Clique no botão **Save**
4. Em seguida, o Bob irá (ou não, depende do dia 😅) criar uma documentação — um arquivo MD — para o script. Clique no botão **Save** para salvar a documentação
5. Depois de salvar a documentação, o Bob pedirá permissão para tornar o script executável. Clique em **Run** para executar o comando
6. Finalmente, o Bob resumirá a tarefa para você

   <img src="images/image-28.png" alt="Resumo da tarefa mostrando o script add-wxo-env.sh criado" width="450px">

7. Abra uma janela de terminal dentro do Bob IDE: **Terminal** → **New Terminal** (o ambiente Python é ativado automaticamente)
8. Execute o script criado no seu terminal para adicionar seu ambiente:

   ```bash
   ./<name_of_your_created_script>   # e.g. ./add_wxo_env.sh
   ```

9. Quando solicitado, forneça o nome do seu ambiente (por exemplo, `my-wxo-cloud`)

   <img src="images/image-29.png" alt="Terminal solicitando o nome do ambiente" width="600px">

10. Quando solicitado, forneça a URL da sua instância do Orchestrate obtida anteriormente

    <img src="images/image-30.png" alt="Terminal solicitando a URL do ambiente" width="700px">

11. Quando solicitado, forneça a chave de API da sua instância do Orchestrate obtida anteriormente. O script então criará um novo ambiente e o ativará

    <img src="images/image-31.png" alt="Terminal mostrando o ambiente criado e ativado com sucesso" width="600px">

**Verifique a conexão:**

Execute o seguinte comando no terminal do Bob IDE:

```bash
orchestrate agents list
```

Se configurado corretamente, este comando listará quaisquer agentes no seu ambiente (ou mostrará uma lista vazia se você ainda não tiver criado nenhum agente).

### ❗️ IMPORTANTE ❗️ ###
> A autenticação em um ambiente remoto expira a cada duas horas. Após a expiração, você precisa executar `orchestrate env activate` novamente. Portanto, mantenha sua chave de API disponível e pronta para uso.

## Usando o Bob ao Longo do Workshop

O Bob é seu par de programação com IA para este workshop. Veja como usá-lo de forma eficaz.

### Bons Prompts para o Bob:
✅ "Bob, create a Python tool that checks order status given an order ID"
✅ "Bob, why is my agent not responding to user messages?"
✅ "Bob, explain what agent instructions do in watsonx Orchestrate"
✅ "Bob, refactor this tool to handle errors better"

### Prompts Menos Eficazes:
❌ "Bob, fix this" (vago demais)
❌ "Bob, make it work" (sem contexto)
❌ "Bob, do everything for me" (você não vai aprender!)

### Poderes Especiais do Bob:
- 🔍 **Pesquisar documentação**: o Bob pode pesquisar a documentação do watsonx Orchestrate
- 💻 **Escrever código**: o Bob pode criar ferramentas Python e especificações de agentes
- 🐛 **Depurar**: o Bob pode analisar erros e sugerir correções
- 📚 **Explicar**: o Bob pode explicar conceitos e boas práticas
- 🔧 **Refatorar**: o Bob pode melhorar seu código

### Gerenciando Sessões de Chat do Bob:
- ✅ **Continuar na mesma sessão**: ao trabalhar em tarefas relacionadas ou no mesmo tópico/artefatos, continue na mesma sessão de chat para manter o contexto
- 🆕 **Iniciar nova tarefa**: ao mudar para um tópico completamente diferente, inicie uma nova tarefa para um contexto limpo. Clique no botão "Start New Task" no painel de chat do Bob — isso ajuda o Bob a focar no novo tópico sem confusão do contexto anterior
- 💡 **Boa prática**: pense em cada sessão do Bob como uma sessão de trabalho focada — mantenha o trabalho relacionado junto, separe o trabalho não relacionado

## Solução de Problemas

### Problema: "orchestrate: command not found"
**Solução:** certifique-se de que instalou o SDK e que ele está no seu PATH:
```bash
pip install --user ibm-watsonx-orchestrate
# Adicione ~/.local/bin ao seu PATH, se necessário
```

### Problema: "Authentication failed"
**Solução:** verifique a configuração do seu ambiente:
```bash
orchestrate env list                  # Listar ambientes
orchestrate env add                   # Adicionar/atualizar ambiente
orchestrate env activate <name>       # Ativar ambiente
```

### Problema: O Bob não está respondendo
**Solução:**
- Reinicie o Bob IDE
- Verifique o painel de saída do Bob em busca de erros

## Referência Rápida — Comandos Úteis

```bash
orchestrate env add                   # Adicionar ambiente
orchestrate env list                  # Listar ambientes
orchestrate env activate <name>       # Ativar ambiente
orchestrate agents list               # Listar agentes
orchestrate tools list                # Listar ferramentas
orchestrate --help                    # Obter ajuda
orchestrate --version                 # Verificar versão
```

**Lembre-se: você sempre pode pedir ajuda ao Bob a qualquer momento!**

## Próximos Passos

Depois que sua configuração for verificada:

1. ✅ Você consegue se conectar ao watsonx Orchestrate
2. ✅ O Bob está respondendo às suas perguntas
3. ✅ Seu workspace está pronto para o desenvolvimento

**Você está pronto para construir seu primeiro agente!**

Continue para a [Parte 2: Construindo Seu Primeiro Agente](../part2-first-agent/README.md) →
