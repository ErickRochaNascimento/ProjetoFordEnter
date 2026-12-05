# Projeto Ford Enter (Angular)

Aplicação Angular do programa Ford `<Enter>`: portal da Ford com autenticação local (login e cadastro), página inicial e dashboard, em estágio inicial de desenvolvimento.

> **Contexto:** Ford `<Enter>`

## Sobre

O projeto é um portal da Ford em Angular 19 com rotas de autenticação, home e dashboard organizadas sob um layout com menu. A autenticação é local, sem back-end: os usuários ficam salvos no `localStorage` do navegador e o acesso às páginas internas acontece após o login. A página inicial apresenta o "Sistema de dados FORD" e o dashboard ainda é um placeholder, sem conteúdo implementado.

## Funcionalidades

- Login e cadastro de usuários (validação de e-mail, senha com no mínimo 6 caracteres e opção "Lembrar-me")
- Página inicial ("Sistema de dados FORD — Seja bem vindo(a)!")
- Dashboard (placeholder)
- Menu e layout de navegação

## Tecnologias

- Angular 19.2 e TypeScript 5.7
- RxJS e Angular Router
- Angular Forms (formulários reativos)

## Pré-requisitos

- Node.js 20+ e npm

## Como rodar

```bash
npm install
npm start
```

O comando `npm start` roda `ng serve`. Por padrão, o Angular CLI serve a aplicação em `http://localhost:4200`.

Rotas da aplicação:

```text
/auth        # login e cadastro (rota inicial)
/home        # página inicial
/dashboard   # dashboard (placeholder)
```

## Estrutura

```
src/
├── index.html              # título "Ford", favicon da Ford
├── main.ts
├── styles.css
└── app/
    ├── app.routes.ts       # auth, home e dashboard sob o layout
    ├── app.component.ts
    └── components/
        ├── auth/           # login e cadastro (localStorage)
        ├── home/
        ├── dashboard/      # placeholder
        ├── layout/
        └── menu/
```

## Aprendizados / Contexto acadêmico

- Angular com componentes standalone e lazy loading de rotas
- Formulários reativos com validação
- Gerenciamento de sessão no navegador (`localStorage`/`sessionStorage`)

## Autor

**Erick Rocha Luciano Nascimento** — Análise e Desenvolvimento de Sistemas (IFBA)
- GitHub: https://github.com/ErickRochaNascimento
- LinkedIn: https://www.linkedin.com/in/erickrochanascimento
