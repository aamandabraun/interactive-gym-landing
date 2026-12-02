# 🏋️ BarbiApp

> *A academia inteira no celular do aluno, a gestão na mão de quem cuida dela.*

O BarbiApp é uma plataforma de gestão de academias que conecta academia, equipe e aluno num só lugar. O aluno acompanha treino, aulas, evolução física e mensalidades pelo app; a academia gerencia alunos, matrículas, planos, cobranças e aulas pelo app ou pelo computador, com a própria identidade visual.

Projeto final desenvolvido em equipe, reunindo as matérias de **Desenvolvimento Mobile** e **Microsserviços**. O código do sistema fica em repositórios privados da organização [BarbiApp](https://github.com/BarbiApp). Este repositório guarda a apresentação interativa do projeto, com o app e o painel recriados na página para testar no navegador ou no celular.

🌐 **[ACESSE](https://aamandabraun.github.io/interactive-gym-landing/)** · 🏢 **[ORGANIZAÇÃO](https://github.com/BarbiApp)**

<br>

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-2D3748?style=for-the-badge&logo=prisma&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-DD2C00?style=for-the-badge&logo=firebase&logoColor=white)

<br>

## 📸 Telas

### A apresentação
<img src="img/apresentacao.jpg" width="440" alt="Tela inicial da apresentação, com o celular interativo na tela de login">

### App do aluno
<table>
  <tr>
    <td align="center"><img src="img/aluno-inicio.jpg" width="110" alt="Início do aluno"><br><sub><b>Início</b><br>BarbiApp · escuro</sub></td>
    <td align="center"><img src="img/aluno-aulas.jpg" width="110" alt="Aulas com reserva de vaga"><br><sub><b>Aulas</b><br>Neon · escuro</sub></td>
    <td align="center"><img src="img/aluno-evolucao.jpg" width="110" alt="Evolução física com gráfico do peso"><br><sub><b>Evolução</b><br>Natureza · claro</sub></td>
    <td align="center"><img src="img/aluno-perfil.jpg" width="110" alt="Perfil com escolha de tema"><br><sub><b>Perfil</b><br>BarbiApp · escuro</sub></td>
  </tr>
</table>

### App da academia
<table>
  <tr>
    <td align="center"><img src="img/academia-painel.jpg" width="110" alt="Painel do administrador"><br><sub><b>Painel</b><br>Energia · claro</sub></td>
    <td align="center"><img src="img/academia-aulas.jpg" width="110" alt="Grade de aulas coletivas"><br><sub><b>Aulas coletivas</b><br>Minimalista · claro</sub></td>
    <td align="center"><img src="img/academia-perfil-aluno.jpg" width="110" alt="Perfil do aluno com bioimpedância"><br><sub><b>Perfil do aluno</b><br>Brutalista · escuro</sub></td>
  </tr>
</table>

### Painel web
<img src="img/web-dashboard.jpg" width="440" alt="Dashboard do painel web com alunos, convites, matrículas, cobranças e aulas do dia">

### Tema da unidade
<img src="img/temas.png" width="440" alt="Os 10 estilos de tema prontos">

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

## 📚 Matérias

### 📱 Desenvolvimento Mobile: o app em Flutter
O centro do projeto é um único app para Android e iOS, usado tanto pelo aluno quanto pela equipe da academia, cada um com as próprias abas.

- **Arquitetura em camadas:** telas, ViewModels, repositórios e serviços, cada camada falando só com a de baixo
- **Design system próprio:** tokens de cor, tipografia e espaçamento, 22 componentes reutilizáveis e tema Claro, Escuro ou Sistema
- **Tema por unidade:** cores e fonte da academia aplicadas em tempo real, com contraste garantido
- **Autenticação completa:** convite, login, sessão renovada ao abrir o app, recuperação de senha por deep link e acesso por perfil
- **Acessibilidade e responsividade:** um teste abre cada tela em celular pequeno, em paisagem e com fonte dobrada, e falha se algo estourar
- **40 telas** com estados de carregando, vazio, erro e sucesso

### 🧩 Microsserviços: os serviços em volta da API
A API em NestJS é a única fonte de dados do sistema. Em volta dela rodam serviços separados, cada um atrás de uma interface e opcional: se um cair, o resto segue funcionando.

| Serviço | Tecnologia | O que faz |
|---------|------------|-----------|
| 💬 WhatsApp | Evolution API em contêiner Docker, com banco próprio | Envia convites e links de senha; entrega e leitura voltam por webhook protegido |
| 🔔 Push | Firebase | Leva os avisos ao celular; sem ele, ficam na caixa de avisos do app |
| ⏱️ Segundo plano | Trabalhos dentro da API | Fila de envio dos convites e lembretes automáticos de hora em hora |

<br>

## 🗂️ Disposição do Projeto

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

## 👥 Equipe

- **Amanda** — UI/UX e design system · [@aamandabraun](https://github.com/aamandabraun)
- **Gabriel** — Integrações e full stack · [@gabrielblankk](https://github.com/gabrielblankk)
- **Juan** — Arquitetura e backend · [@vectr444](https://github.com/vectr444)

