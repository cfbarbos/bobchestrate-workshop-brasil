# Parte 1: Configuração e Ambiente

<p align="center">
  <img src="bobchestrate_part1.png" alt="Bobchestrate - Configuração" width="700">
</p>

**Duração:** 15 minutos

**Objetivo:** Deixar seu ambiente de desenvolvimento pronto para construir agentes do watsonx Orchestrate

## Verificação de Pré-requisitos

Antes de começar, garanta que você tenha:

- [ ] Python 3.11-3.13 instalado
- [ ] uv instalado
- [ ] IBM Bob IDE instalado
- [ ] Acesso ao watsonx Orchestrate (SaaS ou Developer Edition)

### ⚠️ Aviso ⚠️ ###

> **Certifique-se de ter todos os pré-requisitos preenchidos! Você enfrentará muitos problemas com a versão errada do Python, por exemplo. Siga os passos na ordem correta para garantir que o procedimento de configuração funcione conforme planejado!** 

## Passo 1: Verificar a Instalação do Python

Abra um terminal e execute:
```bash
python --version
# ou
python3 --version
```
***IMPORTANTE: Se você vir algo diferente da versão 3.11.x, 3.12.x ou 3.13.x, você precisa instalar uma das versões suportadas, 3.11.x - 3.13.x, no seu computador!***

Baixe uma versão suportada do Python: ([https://www.python.org/downloads/](https://www.python.org/downloads/))

## Passo 2: Verificar a Instalação do uv

Abra um terminal e execute:
```bash
uv --version
```
***IMPORTANTE: Você deve ver uma versão exibida. O número da versão não importa, você só precisa ter o uv instalado.***

Baixe o uv: ([https://pypi.org/project/uv/](https://pypi.org/project/uv/))

## Passo 3: Criar uma Nova Pasta para o Workshop

Crie uma pasta dedicada para o seu projeto do workshop - você pode colocá-la onde quiser:

```bash
mkdir bobchestrate-ws
cd bobchestrate-ws
```

Esta pasta conterá todos os seus arquivos, agentes e ferramentas do workshop.
## Passo 4: Abrir o IBM Bob IDE e Fazer Login com seu IBM ID

> **Baixar o IBM Bob IDE:** Se você ainda não instalou o IBM Bob IDE, baixe-o em [bob.ibm.com/download](https://bob.ibm.com/download). Baixe a versão TRIAL, caso você não tenha o Bob oferecido pelo instrutor do workshop.

<img src="images/image-0.png" alt="Primeiros passos" width="700px">

> **Instruções Detalhadas de Instalação:** Para orientações completas de instalação, visite [bob.ibm.com/docs/ide/getting-started/install](https://bob.ibm.com/docs/ide/getting-started/install)

### ❗️ IMPORTANTE ❗️ ###
> Você deve estar logado para usar os recursos de IA do Bob ao longo do workshop. Se você encontrar algum problema de login, entre em contato com o instrutor.

## Passo 5: Abrir a Pasta no IBM Bob IDE

1. Quando o Bob IDE abrir:
2. Clique em **File** → **Open Folder**
   
      <img src="images/image.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="250px">

3. Navegue até a pasta `bobchestrate-ws` e selecione-a
4. Clique em **Open**
5. Clique em **Yes, I trust the author** para confiar no workspace

      <img src="images/image-1.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="400px">

O workspace vazio será aberto.

## Passo 6: Criar o Ambiente Virtual Python

### ❗️ IMPORTANTE ❗️ ###
> O ambiente virtual Python é crucial para o workshop. Certifique-se de concluir este passo antes de prosseguir para instalar a extensão wxO do VS Code e o próprio wxO ADK.

Crie um ambiente virtual para o workshop para manter as dependências isoladas, usando os comandos integrados do IBM Bob IDE:

1. Abra a Paleta de Comandos no IBM Bob IDE (pressione `Cmd+Shift+P` no Mac / `Ctrl+Shift+P` no Windows/Linux)
2. Comece a digitar "Python: Create Environment" e selecione essa opção
3. Escolha "Venv" como o tipo de ambiente
4. Selecione seu interpretador Python (Python 3.11-3.13) e aguarde a criação do ambiente virtual

   **IMPORTANTE:** _Certifique-se de selecionar a versão do interpretador Python suportada (3.11-3.13). Se você não vir a versão correta, talvez seja necessário instalá-la primeiro. Se você já instalou a versão correta e ainda assim não a vê, reinicie o IBM Bob IDE._

Agora você pode ver a pasta .venv na visualização do explorador do seu workspace.

<img src="images/image-6-new.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="350px">

O IBM Bob IDE automaticamente irá:<br>
- Criar uma pasta `.venv` no seu workspace<br>
- Ativar o ambiente virtual em novos terminais<br>
- Mostrar `(.venv)` no prompt do seu terminal

> **NOTA:** O ambiente virtual será ativado automaticamente quando você abrir novos terminais no IBM Bob IDE.

## Passo 7: Instalar a Extensão do VS Code watsonx Orchestrate ADK

### ❗️ IMPORTANTE ❗️ ###
> **Se você já tiver a extensão instalada**, recarregue a janela do Bob IDE! Isso garante que a extensão detecte corretamente seu novo ambiente virtual. Abra a Paleta de Comandos no IBM Bob IDE (pressione `Cmd+Shift+P` no Mac / `Ctrl+Shift+P` no Windows/Linux), comece a digitar "**Developer: Reload Window**" e selecione essa opção. A janela do Bob IDE recarrega e a extensão será reiniciada. Você pode então prosseguir diretamente para o Passo 8. **NÃO** use a extensão para inicializar o workspace!

Instale a extensão watsonx Orchestrate para o IBM Bob IDE:

1. Abra a visualização de Extensões no IBM Bob IDE (clique no ícone de Extensões na Barra de Atividades ou pressione `Cmd+Shift+X` no Mac / `Ctrl+Shift+X` no Windows/Linux)
   
      <img src="images/image-2.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="50px">

2. Pesquise por "**watsonx Orchestrate**"

      <img src="images/image-4.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="350px">

3. Clique em **Install** na extensão "_**watsonx Orchestrate ADK**_"
4. Aguarde a conclusão da instalação
5. Recarregue o VS Code se solicitado
6. Você deverá ver agora o ícone da extensão aparecer na Barra de Atividades - Você NÃO precisa abri-lo. Se abrir, **NÃO** inicialize o workspace usando-o. Isso pode causar alguns problemas com o procedimento de configuração que estamos usando agora:
   
      <img src="images/image-3.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="75px">

A extensão do VS Code do IBM watsonx Orchestrate ADK fornece:

- Gerenciamento de Workspace: Cria e inicializa automaticamente estruturas de pastas para desenvolvimento de agentes
- Gerenciamento de Versão do ADK: Instale e atualize o watsonx Orchestrate ADK diretamente pelo VS Code
- Criação de Arquivos de Agentes e Ferramentas: Ajuda na criação de arquivos de agentes e ferramentas
- Controle do Servidor Developer Edition: Inicie/pare o servidor watsonx Orchestrate Developer Edition diretamente pela interface
- Orchestrate AI Builder Assistant: Assistente de IA interativo que o guia na construção e refinamento de agentes usando prompts

### ❗️ IMPORTANTE ❗️ ###
> **NÃO** abra a extensão em si, você só precisa tê-la instalada. Usar a extensão para inicializar o workspace pode causar problemas!

## Passo 8: Instalar o watsonx Orchestrate SDK

Como você já tem a extensão do watsonx Orchestrate ADK instalada, verá as informações do ADK na Barra de Status inferior. Como acabamos de criar um ambiente virtual Python novo no nosso workspace, você deverá ver apenas um X vermelho ❌ indicando que é necessário instalar o ADK.

<img src="images/image-7.png" alt="Barra de Status do IBM Bob IDE mostrando que o ADK não está instalado" width="300px">

Clique no X vermelho para instalar o ADK. Isso abrirá alguns comandos na barra de pesquisa/comando. **Selecione o comando para instalar o ADK**.

<img src="images/image-8.png" alt="Paleta de Comandos do IBM Bob IDE mostrando o comando Install ADK" width="500px">

Aguarde a conclusão da instalação. Após um tempo, você deverá ver uma notificação e um sinal de verificação verde na Barra de Status com o número da versão mais recente do ADK.

<img src="images/image-9.png" alt="Barra de Status do IBM Bob IDE mostrando o ADK instalado" width="300px">

>**NOTA**: O número da versão que você está vendo na Barra de Status é a versão do ADK que está instalada. Ele pode ser diferente da versão mostrada na imagem acima. Novas versões do ADK são lançadas regularmente, então o número da versão mudará ao longo do tempo.

## Passo 9: Instalar os Servidores MCP do watsonx Orchestrate

Instale os servidores MCP do watsonx Orchestrate através da extensão ADK:

1. Abra a Paleta de Comandos no IBM Bob IDE (pressione `Cmd+Shift+P` no Mac / `Ctrl+Shift+P` no Windows/Linux)
2. Comece a digitar "**watsonx Orchestrate: Install WXO MCP Servers**" e selecione essa opção
3. Aguarde a conclusão da instalação
4. Você deverá ver uma mensagem de confirmação de que os servidores MCP foram instalados com sucesso

**Verifique a instalação:**

Para confirmar que os servidores MCP estão instalados e funcionando:

1. Abra o painel de chat do Bob no IBM Bob IDE
2. Pergunte ao Bob: "What MCP servers are available?"
3. Você deverá ver os seguintes servidores MCP do watsonx Orchestrate listados:
   - `watsonx-orchestrate-adk` - Fornece ferramentas para interagir com o watsonx Orchestrate (listar agentes, ferramentas, etc.)
   - `watsonx-orchestrate-adk-docs` - Fornece acesso à documentação do watsonx Orchestrate

Alternativamente, você pode verificar a configuração dos servidores MCP:
1. Abra a Paleta de Comandos (`Cmd+Shift+P` / `Ctrl+Shift+P`)
2. Digite "MCP Servers" e selecione essa opção
3. Verifique se os servidores MCP do watsonx Orchestrate estão listados na configuração e ambos marcados com um ponto verde

   <img src="images/image-5.png" alt="Menu File do IBM Bob IDE mostrando a opção Open Folder" width="650px">

>**NOTA**: Pode levar alguns segundos após a execução da instalação para que ambos os servidores MCP apareçam na lista.

Os servidores MCP fornecem:

- Acesso à documentação do watsonx Orchestrate
- Integração com o watsonx Orchestrate ADK
- Ferramentas para listar agentes, ferramentas e outros recursos
- Recursos aprimorados do Bob para desenvolvimento com watsonx Orchestrate

## Passo 10: Importar o Modo WXO Agent Architect

Importe um modo personalizado pré-configurado especializado na construção de agentes do watsonx Orchestrate.

>**NOTA**: O IBM Bob Marketplace tem muitos modos pré-configurados para o IBM Bob IDE, incluindo um modo para construir agentes do watsonx Orchestrate. Infelizmente, o marketplace atualmente não está disponível para quem não é da IBM, mas estará em breve. Este passo vai orientá-lo sobre como importar um modo personalizado manualmente.

Baixe o arquivo de configuração do modo:

1. O arquivo está localizado em: [wxo-agent-architect-export.yaml](files/wxo-agent-architect-export.yaml)
2. Clique no botão **Download raw file**

      <img src="images/image-10.png" alt="Baixar o arquivo bruto" width="300px">

3. Salve o arquivo na sua pasta de Downloads ou em um local de fácil acesso
4. Abra a Paleta de Comandos no IBM Bob IDE (pressione `Cmd+Shift+P` no Mac / `Ctrl+Shift+P` no Windows/Linux)
5. Digite "**Modes**" e selecione essa opção
6. Clique no ícone **Import** no painel de modos

      <img src="images/image-11.png" alt="Importar modo personalizado" width="400px">

7. Selecione o arquivo `wxo-agent-architect-export.yaml` que você baixou e clique em **Open**
8. Você deverá ver uma mensagem de confirmação de que o modo foi importado com sucesso e ver o modo aparecer no painel de modos

O modo importado "WXO Agent Architect" inclui:

- **Definição de Papel**: Especializado na construção de agentes do watsonx Orchestrate
- **Instruções Personalizadas**: Orientação sobre o uso de servidores MCP para o desenvolvimento de agentes
- **Integração com Servidor MCP**: Usa automaticamente os servidores `watsonx-orchestrate-adk` e `watsonx-orchestrate-adk-docs`
- **Grupos de Ferramentas**: Acesso a ferramentas de leitura, edição, navegador, comando e MCP

**Verifique o modo:**

1. Abra o painel de chat do Bob, se ainda não estiver aberto
2. Clique no seletor de modo (geralmente mostra o modo atual como "Code" ou "Ask")
3. Você deverá ver "WXO Agent Architect" na lista de modos disponíveis
4. Selecione o modo "**WXO Agent Architect**"
5. Pergunte ao Bob: "What can you help me with in this mode?"
6. O Bob deverá responder com informações sobre a construção de agentes do watsonx Orchestrate e mencionar os servidores MCP disponíveis

## Passo 11: Obter sua Chave de API e URL de API do watsonx Orchestrate

Para o workshop, usaremos o watsonx Orchestrate ADK para interagir com uma instância do watsonx Orchestrate SaaS. O ADK requer sua chave de API e URL de API para autenticar e conectar-se à sua instância do watsonx Orchestrate.

> **_Nota:_** `Seu instrutor fornecerá a chave de API e a URL de API para sua instância do watsonx Orchestrate.` Se você estiver usando sua própria instância, pode seguir as instruções abaixo para obter a chave de API e a URL de API necessárias.

### OPCIONAL: Usando sua própria instância do watsonx Orchestrate SaaS

<ins>Para gerar uma chave de API para o ADK:</ins>

1. No seu console do watsonx Orchestrate, clique no ícone do seu **perfil** no canto superior direito
2. Selecione **Settings** no menu suspenso
3. Navegue até a aba **API details**
4. Clique no botão **Generate API key**

      <img src="images/image-12.png" alt="Botão Generate API key destacado" width="350px">

5. Quando a chave for gerada, clique em **Copy** para salvá-la na sua área de transferência
6. **Importante**: Copie a chave de API imediatamente e _armazene-a_ com segurança
   - A chave só será exibida uma vez
   - Se você perdê-la, precisará criar uma nova

> **Boa Prática de Segurança**: Trate sua chave de API como uma senha. Nunca a envie para o controle de versão nem a compartilhe publicamente.

<ins>Para obter a URL de API:</ins>

Copie a **Service instance URL** das informações de detalhes da API. Esta é a URL base para sua instância do watsonx Orchestrate.

   <img src="images/image-13.png" alt="Obter a URL do serviço" width="600px">

## Passo 12: Configurar o Ambiente do ADK

#### Opção A: Usando a CLI do ADK - confira a Opção B antes de decidir qual opção usar 😉

1. Abra uma janela de terminal dentro do Bob IDE:

   - Na barra de menu principal do Bob, selecione **Terminal** > **New Terminal**

      <img src="images/image-14.png" alt="Abrir terminal" width="500px">
   
   - Isso abrirá uma janela de terminal no Bob IDE - observe que seu ambiente virtual Python é ativado automaticamente

      <img src="images/image-15.png" alt="Janela de terminal aberta no Bob IDE" width="700px">

2. Execute o seguinte comando no seu terminal para **adicionar** seu ambiente:

   ```bash
   orchestrate env add -n <your-env-name> -u <your-api-url>
   ```
   Onde `<your-env-name>` é um nome que você escolhe para o seu ambiente (por exemplo, "my-wxo-cloud") e `<your-api-url>` é a URL que você obteve no Passo 10.
   
   Após executar o comando, você deverá ver a mensagem: `[INFO] Environment '<your-env-name>' has been created`

3. Execute o seguinte comando para **ativar** o ambiente:

   ```bash
   orchestrate env activate <your-env-name> -a <your-api-key>
   ```
   Onde `<your-env-name>` é um nome que você escolhe para o seu ambiente (por exemplo, "my-wxo-cloud") e `<your-api-key>` é a chave de API que você obteve no Passo 10.
   
   Após executar o comando, você deverá ver a mensagem: `[INFO] Environment '<your-env-name>' is now active`. Isso significa que seu ambiente agora está ativo e pronto para uso com o ADK. Você pode ignorar o aviso sobre o Auth Type.

### ❗️ IMPORTANTE ❗️ ###
> A autenticação em um ambiente remoto expira a cada duas horas. Após a expiração, você precisa executar `orchestrate env activate` novamente. Portanto, mantenha sua chave de API disponível e pronta para uso.

#### Opção B: Usando o Bob para ajudá-lo 😃

Agora que você tem os servidores MCP do watsonx Orchestrate e o modo WXO Agent Architect habilitados, você pode usar o Bob para ajudá-lo na configuração.

1. Certifique-se de ter o modo **WXO Agent Architect** selecionado para o seu chat do Bob. Em seguida, peça ao Bob para criar um script para adicionar e ativar um novo ambiente watsonx Orchestrate para o ADK:

      ```
      Create a simple shell script to add and activate new watsonx Orchestrate SaaS environment for the ADK. I have the environment URL and API key ready.
      ```

      <img src="images/image-16.png" alt="Criar um script para adicionar e ativar um novo ambiente watsonx Orchestrate para o ADK" width="400px">

2. Quando o Bob começar a trabalhar, ele pedirá permissão para acessar o servidor MCP watsonx-orchestarte-adk-docs. Clique no botão **Aprove** para permitir que o Bob acesse a documentação.

      >**NOTA**: Você também pode marcar a caixa **Always allow** para sempre permitir que o Bob acesse o servidor MCP. Uma opção é habilitar a **Auto-approval**. Se você fizer isso, poderá especificar as diferentes opções que deseja permitir.

      <img src="images/image-17.png" alt="Aprovar acesso ao servidor MCP" width="350px">

      >**NOTA**: O Bob pode pedir para você aprovar o acesso ao servidor MCP várias vezes. Isso acontece porque o Bob está tentando acessar o servidor MCP para obter informações mais detalhadas após aprender sobre a configuração do ambiente. A recomendação é habilitar a **Auto-approval** para os servidores MCP, evitando conceder a permissão manualmente toda vez.

3. Depois que o Bob criar o script (por exemplo, _add_wxo_env.sh_, o nome pode ser diferente para você), ele pedirá permissão para salvar o script. Clique no botão **Save** para salvar o script.

4. Em seguida, o Bob irá (ou não, depende do dia 😅) criar uma documentação - um arquivo MD - para o script. Clique no botão **Save** para salvar a documentação.

5. Depois que o Bob salvar a documentação, ele pedirá permissão para tornar o script executável. Clique em **Run** para executar o comando.

6. Finalmente, o Bob resumirá a tarefa para você

    <img src="images/image-18.png" alt="Resumo da tarefa" width="350px">

7. Abra uma janela de terminal dentro do Bob IDE

   - Na barra de menu principal do Bob, selecione **Terminal** > **New Terminal**

      <img src="images/image-14.png" alt="Abrir terminal" width="550px">
   
   - Isso abrirá uma janela de terminal no Bob IDE - observe que seu ambiente Python é ativado automaticamente

      <img src="images/image-15.png" alt="Janela de terminal aberta no Bob IDE" width="700px">

8. Execute o script criado no seu terminal para **adicionar** seu ambiente

      `./<name_of_your_created_script>, e.g. ./add_wxo_env.sh`

9. Quando solicitado, forneça o nome do seu ambiente, por exemplo, `my-wxo-cloud`

      <img src="images/image-19.png" alt="Nome do ambiente" width="450px">

10. Quando solicitado, forneça a URL da sua instância do Orchestrate que você obteve anteriormente

      <img src="images/image-20.png" alt="URL do ambiente" width="700px">

11. Quando solicitado, forneça a chave de API da sua instância do Orchestrate que você obteve anteriormente. O script então criará um novo ambiente e o ativará.

      <img src="images/image-21.png" alt="Chave de API do ambiente" width="450px">

12. Verifique se sua conexão está funcionando. Execute o seguinte comando no terminal do seu Bob IDE

      ```bash
      orchestrate agents list
      ```

      Se configurado corretamente, este comando listará quaisquer agentes no seu ambiente (ou mostrará uma lista vazia se você ainda não tiver criado nenhum agente).

### ❗️ IMPORTANTE ❗️ ###
> A autenticação em um ambiente remoto expira a cada duas horas. Após a expiração, você precisa executar `orchestrate env activate` novamente. Portanto, mantenha sua chave de API disponível e pronta para uso.

## Usando o Bob ao Longo do Workshop

O Bob é seu par de programação com IA para este workshop. Veja como usar o Bob de forma eficaz:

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
- 🔍 **Pesquisar documentação**: O Bob pode pesquisar a documentação do watsonx Orchestrate
- 💻 **Escrever código**: O Bob pode criar ferramentas Python e especificações de agentes
- 🐛 **Depurar**: O Bob pode analisar erros e sugerir correções
- 📚 **Explicar**: O Bob pode explicar conceitos e boas práticas
- 🔧 **Refatorar**: O Bob pode melhorar seu código

### Gerenciando Sessões de Chat do Bob:
- ✅ **Continuar na mesma sessão**: Ao trabalhar em tarefas relacionadas ou no mesmo tópico/artefatos, continue na mesma sessão de chat do Bob para manter o contexto
- 🆕 **Iniciar nova tarefa**: Ao mudar para um tópico completamente diferente ou trabalho não relacionado, inicie uma nova tarefa com o Bob para um contexto limpo
  - Clique no botão "Start New Task" no painel de chat do Bob para iniciar uma nova tarefa
  - Isso ajuda o Bob a focar no novo tópico sem confusão do contexto anterior
- 💡 **Boa prática**: Pense em cada sessão do Bob como uma sessão de trabalho focada - mantenha o trabalho relacionado junto, separe o trabalho não relacionado

## Solução de Problemas

### Problema: "orchestrate: command not found"
**Solução:** Certifique-se de que instalou o SDK e que ele está no seu PATH:
```bash
pip install --user ibm-watsonx-orchestrate
# Adicione ~/.local/bin ao seu PATH, se necessário
```

### Problema: "Authentication failed"
**Solução:** Verifique a configuração do seu ambiente:
```bash
# Listar ambientes
orchestrate env list

# Adicionar/atualizar ambiente
orchestrate env add

# Ativar ambiente
orchestrate env activate <name>
```

### Problema: O Bob não está respondendo
**Solução:**

1. Reinicie o Bob IDE
2. Verifique o painel de saída do Bob em busca de erros

## Referência Rápida

### Comandos Úteis
```bash
# Adicionar ambiente
orchestrate env add

# Listar ambientes
orchestrate env list

# Ativar ambiente
orchestrate env activate <name>

# Listar agentes
orchestrate agents list

# Listar ferramentas
orchestrate tools list

# Obter ajuda
orchestrate --help

# Verificar versão
orchestrate --version
```
**Lembre-se de que você sempre pode pedir ajuda ao Bob a qualquer momento!**

## Próximos Passos

Depois que sua configuração for verificada:

1. ✅ Você consegue se conectar ao watsonx Orchestrate
2. ✅ O Bob está respondendo às suas perguntas
3. ✅ Seu workspace está pronto para o desenvolvimento

**Você está pronto para construir seu primeiro agente!**

Continue para a [Parte 2: Construindo Seu Primeiro Agente](../part2-first-agent/README.md) →

## Recursos Adicionais

- [Guia de Instalação](https://developer.watson-orchestrate.ibm.com/getting_started/installing)
- [Configuração de Ambiente](https://developer.watson-orchestrate.ibm.com/environment/initiate_environment)
- [Configuração do Developer Edition](https://developer.watson-orchestrate.ibm.com/developer_edition/wxOde_setup)

---

**💡 Dica Profissional:** Mantenha o painel de chat do Bob aberto durante todo o workshop. Sempre que estiver travado, basta pedir ajuda ao Bob!
