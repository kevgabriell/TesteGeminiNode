# Chat Gemini Node.js

Um chat web simples usando a API do Google Gemini.

## Setup

### 1. Obtenha sua chave de API do Google Gemini

1. Acesse [Google AI Studio](https://aistudio.google.com/app/apikeys)
2. Clique em "Create API key"
3. Copie a chave gerada

### 2. Configure a variável de ambiente

Crie um arquivo `.env` na raiz do projeto:

```bash
GOOGLE_API_KEY=sua_chave_api_aqui
```

Ou defina a variável de ambiente diretamente:

```bash
export GOOGLE_API_KEY=sua_chave_api_aqui
npm start
```

### 3. Execute o servidor

```bash
npm install
npm start
```

O servidor estará disponível em `http://localhost:3000`

## Uso

1. Abra `http://localhost:3000` no navegador
2. Digite uma pergunta na caixa de texto
3. Clique em "Enviar"
4. Aguarde a resposta do Gemini

## Arquivos

- `server.mjs` - Servidor Node.js com express
- `public/index.html` - Interface do chat
- `gemini-connection.mjs` - Exemplo de conexão direto com Gemini API
