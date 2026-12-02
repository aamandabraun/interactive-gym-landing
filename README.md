# 🏋️ BarbiApp

> *A academia inteira no celular do aluno, a gestão na mão de quem cuida dela.*

O BarbiApp é uma plataforma de gestão de academias que conecta academia, equipe e aluno num só lugar. O aluno acompanha treino, aulas, evolução física e mensalidades pelo app; a academia gerencia alunos, matrículas, planos, cobranças e aulas pelo app ou pelo computador, com a própria identidade visual.

O código do sistema fica em repositórios privados da organização [BarbiApp](https://github.com/BarbiApp). Este repositório guarda a apresentação interativa do projeto, com o app e o painel recriados na página para testar no navegador ou no celular.

🌐 **[ACESSE](https://aamandabraun.github.io/interactive-gym-landing/)** · 🏢 **[ORGANIZAÇÃO](https://github.com/BarbiApp)**

<br>

## 🚀 Funcionalidades

### Aluno
- ✅ Ativação da conta por convite enviado pelo WhatsApp
- ✅ "Treinei hoje" com sequência de dias e calendário de frequência
- ✅ Ficha de treino, aulas coletivas com reserva de vaga e caixa de avisos
- ✅ Evolução física com bioimpedância e gráfico do peso
- ✅ Matrícula, mensalidades e novidades da academia

### Academia
- ✅ Painel com alunos ativos, convites pendentes e matrículas que vencem
- ✅ Cadastro de alunos com acompanhamento de cada etapa do convite
- ✅ Gestão de planos, matrículas, cobranças, avaliações e aulas coletivas
- ✅ Tema da unidade: 10 estilos prontos ou um tema do zero, aplicado no app e no painel

<br>

## 🧩 Disposição do Projeto

O sistema é dividido em três repositórios privados. O app e o painel são clientes da mesma API, que é a única fonte de dados.

| Repositório | Função | Stack | Acesso |
|-------------|--------|-------|--------|
| `BarbiApp/app` | App mobile para alunos e administradores | Flutter | 🔒 Privado |
| `BarbiApp/web` | Painel de gestão no computador, só para administradores | Next.js | 🔒 Privado |
| `BarbiApp/api` | Backend: autenticação, regras de negócio e banco de dados | NestJS + PostgreSQL | 🔒 Privado |
| `interactive-gym-landing` | Apresentação interativa do projeto (este repositório) | HTML, CSS e JavaScript | 🌐 Público |

```
App (Flutter) ──┐
                ├──▶ API (NestJS) ──▶ PostgreSQL
Web (Next.js) ──┘        │
                         ├──▶ WhatsApp (Evolution API) · convites e redefinição de senha
                         └──▶ Firebase · notificações push
```

<br>

## 🛠️ Tecnologias e Ferramentas

### App
- **Flutter** + **Dart** — app para Android e iOS
- **go_router** + **provider** — navegação e estado em camadas (telas, ViewModels, repositórios e serviços)

### Web
- **Next.js** + **React** + **TypeScript** — painel de gestão
- **Tailwind CSS** + **shadcn/ui** — interface
- **TanStack Query** — dados da API

### API
- **NestJS** + **TypeScript** — API REST
- **Prisma** + **PostgreSQL** — banco de dados
- **JWT** — autenticação com acesso por perfil
- **Evolution API** (Docker) — envio de mensagens pelo WhatsApp
- **Firebase** — notificações push

### Apresentação
- **HTML5** + **CSS3** + **JavaScript** puro — página e telas interativas
- **GitHub Pages** — deploy em produção

<br>

## 📊 O Projeto em Números

| | |
|---|---|
| 📱 Telas no app | 40 |
| 🧱 Componentes reutilizáveis | 22 |
| 🔌 Endpoints na API | 72 |
| 🧪 Arquivos de teste | 107 |

<br>

## 🎨 Estilos de Tema

| Estilo | Cores | Fonte |
|--------|-------|-------|
| BarbiApp | Vermelho original | Roboto |
| Clássico | Azul-marinho e dourado | Tinos |
| Brutalista | Cinza e vermelho | Archivo Black |
| Esportivo | Laranja e amarelo | Bebas Neue |
| Minimalista | Preto e cinza | Inter |
| Elegante | Vinho e areia | Playfair Display |
| Natureza | Verde-mata e terra | Nunito |
| Oceano | Azul e água | Poppins |
| Neon | Roxo e verde-limão | Space Grotesk |
| Energia | Amarelo e preto | Montserrat |

<br>

## 👥 Equipe

- **Amanda** — UI/UX e design system
- **Gabriel** — Integrações e full stack
- **Juan** — Arquitetura e backend

