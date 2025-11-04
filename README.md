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

