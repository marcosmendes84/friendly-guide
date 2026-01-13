# 📦 Arquivos completos do projeto – SaaS Funis com Pagar.me

Conteúdo pronto para copiar para o seu repositório GitHub.

---

## 🗂 Estrutura sugerida

```
funil-saas/
├── frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── index.html
│   ├── .env.example
│   └── src/
│       ├── main.jsx
│       └── App.jsx
│
├── backend/
│   ├── package.json
│   ├── server.js
│   ├── .env.example
│   └── README.md
│
└── README.md
```

---

# 🧩 FRONTEND

## 📄 frontend/package.json

```
{
  "name": "funil-saas-frontend",
  "private": true,
  "version": "1.0.0",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0",
    "framer-motion": "^10.18.0"
  },
  "devDependencies": {
    "vite": "^5.0.0"
  }
}
```

## 📄 frontend/.env.example

```
VITE_BACKEND_URL=https://SEU_BACKEND_DEPLOY
```

## 📄 frontend/index.html

```
<!doctype html>
<html lang="pt-br">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Gerador de Funis de Vendas SaaS</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

## 📄 frontend/src/main.jsx

```
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App.jsx';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
```

## 📄 frontend/src/App.jsx

👉 já está criado no canvas principal (gerador de funis + planos + pagar.me)

---

# 🧩 BACKEND

## 📄 backend/package.json

```
{
  "name": "funil-saas-backend",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "start": "node server.js"
  },
  "dependencies": {
    "axios": "^1.6.0",
    "body-parser": "^1.20.2",
    "cors": "^2.8.5",
    "crypto": "^1.0.1",
    "express": "^4.18.2"
  }
}
```

## 📄 backend/.env.example

```
PAGARME_API_KEY=sua-chave-secreta
APP_BASE_URL=https://seu-frontend
PORT=4000
```

## 📄 backend/server.js

👉 já está criado no canvas (API + checkout + webhooks)

## 📄 backend/README.md

```
# Backend – Pagar.me Checkout + Webhooks

Rotas:
- POST /pagarme/checkout
- POST /webhook/pagarme

Instalação:
- npm install
- node server.js
```

---

# 🧭 README principal do projeto (raiz)

```
# SaaS – Gerador de Funis de Vendas com Assinatura

Aplicação web que cria funis de vendas completos e cobra assinatura PRO usando Pagar.me.

## 🚀 Tecnologias
- React + Vite
- Node + Express
- Pagar.me

## 💳 Assinatura PRO
- checkout real via Pagar.me
- webhooks para ativar/cancelar acesso

## ▶️ Executar localmente

### Frontend
tcd frontend
npm install
npm run dev

### Backend
cd backend
npm install
node server.js

## 🔐 Variáveis de ambiente
Consulte `.env.example` em cada pasta.

---

Pronto para deploy em Vercel + Railway.
```
