# Capri — instaladores

A Capri é uma assistente que vive na área de trabalho do Windows. Este repositório guarda só os
instaladores; a Capri instalada procura versões novas aqui e **se atualiza sozinha**.

## 1. Instalar

1. Abra a [release mais nova](../../releases/latest) e baixe o **`Capri-Setup-x.y.z.exe`**.
2. Abra o arquivo. O Windows mostra **"O Windows protegeu o computador"** porque o instalador não
   é assinado: clique em **Mais informações → Executar assim mesmo**.
3. Ela instala sozinha, cria um atalho na área de trabalho e aparece na tela.

## 2. Conectar as suas contas

Uns segundos depois de abrir pela primeira vez, ela mostra a página **Primeiros passos**. Se fechar,
volte por ela: **botão direito na Capri → Primeiros passos**. Só o passo do chat é necessário.

### Chat (necessário, grátis)

Ela conversa com a IA que você quiser: basta colar a **chave de API** dela. Estas duas são grátis:

**Groq — recomendado** (o mais rápido, responde em menos de 1 segundo)

1. Entre em <https://console.groq.com/keys> com a sua conta Google ou GitHub.
2. Clique em **Create API Key**, dê um nome (por exemplo, Capri) e copie a chave (começa com `gsk_`).
   Ela só aparece uma vez.

**Gemini, do Google** (também grátis; às vezes demora quando está cheio)

1. Entre em <https://aistudio.google.com/apikey> com a sua conta Google.
2. Clique em **Create API key** (Criar chave de API) e copie a chave (começa com `AIza`).

Na Capri, em **Primeiros passos**, cole a chave e clique em **Salvar e testar**: ela reconhece
sozinha de qual IA é. Tem chave de outra IA (OpenAI, Mistral, DeepSeek, OpenRouter)? Clique em
**Outra IA**. A chave é sua e fica guardada só no seu PC. Prefere sem conta e sem internet? Num PC
bom, clique em **Usar no meu PC (Ollama)** e ela instala tudo.

### Spotify (opcional, precisa de Premium)

Para ela tocar suas músicas ("toca Daft Punk"):

1. **Botão direito na Capri → Conectar Spotify**: abre o passo a passo.
2. Entre em <https://developer.spotify.com/dashboard> com a conta do seu Spotify e clique em
   **Create app**.
3. Preencha: nome qualquer, descrição qualquer, **Redirect URI** = o endereço que a Capri mostra
   (botão **Copiar**), e marque **Web API**. Salve.
4. Copie o **Client ID** do app, cole na Capri e clique em **Conectar Spotify**.

### Celular Android (opcional)

1. Peça o link do app para quem te passou a Capri (ou, na Capri, **Primeiros passos → Copiar link do
   app**) e instale no celular, permitindo apps de fora da loja.
2. Na Capri, clique em **Mostrar QR Code**; no app, toque em **Parear** e aponte a câmera. Celular e
   PC no mesmo Wi-Fi.

### Voz (opcional)

**Botão direito na Capri → Instalar a voz** (baixa ~200 MB uma vez). Depois diga
"Capri, abre o YouTube". Tudo é reconhecido no seu PC.

### Nome

Em **Preferências** você diz como ela te chama e pode até trocar o nome dela.

## Deu problema?

Botão direito na Capri → **Copiar diagnóstico** e mande para quem te passou a Capri. Senhas, chaves e
suas tarefas não vão junto.
