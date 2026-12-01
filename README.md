# RH Platform — Módulo de Currículos

Projeto demonstrativo desenvolvido com Angular e JSON Server para cadastro, edição, visualização, exclusão e listagem de currículos.

## Tecnologias
- Angular 19 (componentes standalone)
- TypeScript
- Reactive Forms
- HttpClient e RxJS
- JSON Server 0.17.4
- HTML e CSS

## Requisitos
- Node.js e npm instalados
- VS Code (recomendado)

## Como executar

Abra a pasta `rh-platform-curriculos` no VS Code e execute no terminal:

```bash
npm install
```

Abra **dois terminais** no VS Code.

**Terminal 1 — iniciar a API simulada:**

```bash
npm run api
```

A API ficará disponível em `http://localhost:3000`. Não feche esse terminal.

**Terminal 2 — iniciar o Angular:**

```bash
npm start
```

Abra o endereço exibido no terminal, normalmente `http://localhost:4200`.

## Funcionalidades

| Funcionalidade | Rota |
|---|---|
| Meu currículo | `/meu-curriculo` |
| Novo currículo | `/curriculos/novo` |
| Editar currículo | `/curriculos/editar/:id` |
| Banco de talentos (empresa simulada) | `/empresa/curriculos` |

## Usuário simulado

O projeto utiliza `usuarioId = 1` como identificação do usuário logado. O exemplo já vem com um currículo cadastrado em `db.json`. Para testar um cadastro novo, você pode editar o exemplo ou excluir o currículo pela tela e cadastrar outro.

## Endpoints JSON Server

- `GET /curriculos`
- `GET /curriculos?usuarioId=1`
- `GET /curriculos/:id`
- `POST /curriculos`
- `PUT /curriculos/:id`
- `DELETE /curriculos/:id`

## Observações importantes

- O JSON Server é um backend **simulado**, adequado para a atividade; não é um sistema de autenticação ou armazenamento pronto para produção.
- O usuário logado é simulado pelo valor fixo `usuarioId = 1`.
- A área da empresa lista todos os currículos cadastrados, sem autenticação ou controle real de permissões.
- Os dados são persistidos no arquivo `db.json` enquanto o JSON Server estiver em execução.
- Se aparecer erro de conexão, confira se o terminal da API continua aberto na porta 3000.
