<<<<<<< HEAD
# 📊 React Dashboard — UI Moderna com shadcn/ui + Tailwind

![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB&style=for-the-badge)
![TailwindCSS](https://img.shields.io/badge/TailwindCSS-06B6D4?logo=tailwindcss&logoColor=white&style=for-the-badge)
![shadcn/ui](https://img.shields.io/badge/shadcn/ui-000000?logo=vercel&logoColor=white&style=for-the-badge)
![License](https://img.shields.io/badge/license-MIT-green?style=for-the-badge)

---

## 🧠 Sobre o Projeto

**React Dashboard** é uma aplicação moderna e responsiva desenvolvida com **React**, utilizando **shadcn/ui** e **TailwindCSS** para um design limpo e profissional.  
O projeto simula um **painel de controle interativo**, com **gráficos, navegação lateral, cabeçalho funcional e layout adaptável**, ideal para portfólios e estudos de front-end moderno.

---

## 💡 Funcionalidades

- 🧭 Navegação entre páginas (Dashboard, Relatórios, Configurações)  
- 📊 Gráficos interativos com **Recharts**  
- 🎨 Estilo consistente e responsivo com **Tailwind + shadcn/ui**  
- 🌙 Layout leve, moderno e facilmente customizável  
- 💾 Dados mockados prontos para integrar APIs reais  
- 💫 Animações sutis e transições suaves (com **Framer Motion**)

---

## 🧩 Stack Principal

| Tecnologia | Descrição |
|-------------|------------|
| ⚛️ **React** | Biblioteca principal de interface |
| 🎨 **TailwindCSS** | Estilização moderna e responsiva |
| 🧱 **shadcn/ui** | Componentes acessíveis e elegantes |
| 📈 **Recharts** | Criação de gráficos e dashboards |
| 🧭 **React Router DOM** | Navegação entre rotas |
| 🎞️ **Framer Motion** | Animações fluidas e simples |

---

## 📁 Estrutura do Projeto

src/
├─ components/
│ ├─ layout/ → Navbar e Sidebar
│ ├─ charts/ → Gráficos (SalesChart)
│ └─ ui/ → Componentes do shadcn/ui
│
├─ pages/
│ ├─ Dashboard.jsx
│ ├─ Reports.jsx
│ └─ Settings.jsx
│
├─ data/
│ └─ mockData.js
│
├─ App.jsx
├─ main.jsx
└─ index.css

---

## 🖥️ Prévia

> *(adicione aqui um print ou GIF mostrando a dashboard — ex: `/preview.png`)*  

Exemplo:  
![Preview do projeto](./preview.png)

---

## 🚀 Como Executar Localmente

```bash
# Clonar o repositório
git clone https://github.com/seu-usuario/react-dashboard-shadcn.git

# Acessar a pasta
cd react-dashboard-shadcn

# Instalar dependências
npm install

# Rodar o projeto
npm run dev

🛠️ Customização

Para adicionar novos gráficos → crie novos componentes em src/components/charts/

Para novas páginas → adicione em src/pages/ e configure no App.jsx

Os estilos são totalmente baseados em TailwindCSS e tokens de tema do shadcn

🧑‍💻 Autor

Breno Rodrigues
📎 GitHub

💼 Projeto criado para estudo e portfólio front-end.

=======
This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
>>>>>>> b12d201 (Initial commit from Create Next App)
