# Entrega 3: Modelo do Banco de Dados

Retificado em 08/11/2026: o Anexo guarda apenas imagens (JPG ou PNG); PDF foi retirado de `event_files`.

## Apresentação

Será apresentada ao vivo em aula.

## Modelo

[![Modelo do banco de dados: users, events, event_files e event_user](banco/modelo-do-banco-de-dados.png)](https://dbdiagram.io/d/eventos-do-campus-6ab5c5450f25a52d0100ff20)

Quatro tabelas:

- `users`: Participante e Administrador (RF01, RF02, RF03)
- `events`: Evento (RF04)
- `event_files`: Anexo de um Evento, relação 1xN
- `event_user`: Inscrição, relação NxN entre `events` e `users` (RF05, RF06).

Diagrama no dbdiagram.io: [dbdiagram.io/d/eventos-do-campus](https://dbdiagram.io/d/eventos-do-campus-6ab5c5450f25a52d0100ff20)

## Como o banco se relaciona com cada diagrama de atividades

### DA01: Cadastrar e divulgar evento

| Ação do diagrama | Banco de dados |
|---|---|
| Precondição: Administrador autenticado e autorizado | `users`: busca por `email`, `password_verify` sobre `encrypted_password`, `role = 'admin'` |
| Informar ou corrigir os dados do evento | colunas de `events`: `title`, `description`, `kind`, `modality`, `audience`, `starts_on`, `location`, `capacity` |
| Conferir os dados do evento | `NOT NULL` em todas as colunas; ENUM em `kind` e `modality`; SET em `audience`; DATE em `starts_on`; `CHECK (capacity >= 1)` |
| Cadastrar o evento | `INSERT INTO events` com o `user_id` do Administrador da sessão |
| Disponibilizar o evento na listagem central | `SELECT ... FROM events ORDER BY starts_on` com paginação; sem coluna de status (P01) |
| Consultar os eventos divulgados | mesma consulta, com o cartaz em `event_files` e vagas restantes = `capacity - COUNT(*)` em `event_user` |

### DA02: Alterar ou remover evento

| Ação do diagrama | Banco de dados |
|---|---|
| Selecionar o evento | `SELECT * FROM events WHERE id = ?` |
| Informar ou corrigir os novos dados do evento | mesmas colunas e validações do DA01 |
| Conferir dados e capacidade em relação aos inscritos | `SELECT COUNT(*) FROM event_user WHERE event_id = ?`; regra `capacity >= inscritos` (P02) |
| Salvar alterações e atualizar o evento divulgado | `UPDATE events SET ... WHERE id = ?`; `updated_at` automático |
| Verificar se o evento possui inscrições | mesmo `COUNT(*)` em `event_user` |
| Remoção impedida: existem inscrições | `fk_event_user_event` com `ON DELETE RESTRICT`: o banco recusa o `DELETE` (P03) e a aplicação mostra a mensagem |
| Remover o evento da listagem e do cadastro | `DELETE FROM events WHERE id = ?`; Anexos apagados em cascata (`fk_event_files_event`, `ON DELETE CASCADE`) e arquivos apagados do disco pela aplicação |

### DA03: Inscrever participante em evento

| Ação do diagrama | Banco de dados |
|---|---|
| Precondição: Participante cadastrado e autenticado | `users` (RF01, RF02) |
| Consultar eventos e avaliar interesse, data e local | `SELECT title, kind, modality, starts_on, location ... FROM events` com vagas restantes |
| Verificar inscrição do Participante no evento | `SELECT id FROM event_user WHERE event_id = ? AND user_id = ?`, pelo índice único |
| Conferir vagas disponíveis | `capacity - COUNT(*)` em transação, com `SELECT ... FOR UPDATE` na linha do evento |
| Registrar uma única inscrição e atualizar as vagas | `INSERT INTO event_user (event_id, user_id)`; o índice único recusa a segunda inscrição (RF06); vagas restantes caem sem coluna extra |
| Apresentar a confirmação da inscrição | `created_at` da inscrição e vagas restantes; "Minhas inscrições": `events JOIN event_user WHERE user_id = ?` |

## Como o banco garante os requisitos do sistema

### Autenticação

- `users.email` único: identifica o usuário no login (RF02)
- `users.encrypted_password`: hash bcrypt de `password_hash`; a senha não é gravada (RNF02)
- `users.role`: `admin` libera a área administrativa (RF03); `participant` é o padrão do cadastro (RF01)
- `users.last_login_at`, `created_at` e `updated_at`: registro dos acessos
- sessão no servidor (`$_SESSION`), fora do banco.

### CRUD

- CRUD completo da Entrega 4.2: `events` (RF04)
- criar e alterar: `INSERT` e `UPDATE` após as validações (`NOT NULL`, ENUM, SET, DATE, `CHECK`)
- listar: `SELECT ... ORDER BY starts_on LIMIT 10 OFFSET ?` (RNF04)
- remover: `DELETE` recusado com Inscrições (RESTRICT) e propagado aos Anexos (CASCADE)
- `events.user_id`: Administrador que cadastrou o Evento.

### Galeria de imagens (relação 1xN)

- `event_files.event_id` → `events.id`: um Evento, vários Anexos (imagens JPG ou PNG, como o cartaz)
- `path`: arquivo em `public/assets/uploads/events/{event_id}/`; `name`: nome original; `mime_type`: `image/jpeg` ou `image/png`, verificado pelo conteúdo no upload
- chave estrangeira recusa Anexo de Evento inexistente
- `ON DELETE CASCADE`: remover o Evento apaga os Anexos no banco; a aplicação apaga os arquivos do disco.

### Relação NxN com Ajax

- `event_user`: pivô entre `events` e `users`
- índice único `(event_id, user_id)`: uma Inscrição por Participante por Evento (RF06)
- `ON DELETE RESTRICT` em `event_id`: Evento com Inscrições não é removido (P03)
- Ajax: botão inscrever/cancelar na página do Evento, sem recarregar; inscrever = `INSERT`, cancelar = `DELETE` da linha; resposta JSON (`renderJson`) com as vagas restantes
- vagas restantes: `capacity - COUNT(*)`, calculadas a cada consulta.

## Tipos de campos

| Campo do formulário | Tabela e coluna |
|---|---|
| text | `users.name`; `events.title`, `events.location`; `events.description` (textarea) |
| email | `users.email` |
| password | `users.encrypted_password` (campos `password` e `password_confirmation`; só o hash é gravado) |
| date | `events.starts_on` |
| file | `event_files.path` (`name` e `mime_type` preenchidos a partir do upload) |
| select | `events.kind`: palestra, oficina, minicurso ou semana acadêmica |
| checkbox | `events.audience`: alunos, professores, servidores, comunidade (uma ou mais opções) |
| radio | `events.modality`: presencial, on-line ou híbrido |

## Padronização

| Convenção | No modelo |
|---|---|
| nomes em inglês | `users`, `events`, `event_files`, `event_user` |
| tabelas no plural | `users`, `events`, `event_files` |
| pivô no singular e em ordem alfabética | `event_user` |
| colunas em snake_case | `encrypted_password`, `starts_on`, `mime_type`, `created_at` |
| chave primária `id` | todas as tabelas |
| chave estrangeira `<tabela no singular>_id` | `events.user_id`, `event_files.event_id`, `event_user.event_id`, `event_user.user_id` |
| senha | `encrypted_password` |

## Uso de Inteligência Artificial

- Ferramenta: Claude Code cli.
- Uso: Proposição de modelagem relacionada ao banco de dados conforme requisitos listados e diagramas de atividades aprovados.
- Prompt: "Create the DBML from the requirements, the approved activity diagrams, and the proposed tables: `users`, `events`, `event_files`, `event_user`"
- Resultado: quatro tabelas; mapeamento dos três diagramas, dos requisitos do sistema e dos tipos de campos.
- Revisão da equipe: restrição no banco para remover Evento com Inscrições, índice único da Inscrição e lista "Minhas inscrições" aprovados; decisões de modelagem validadas pela equipe antes da publicação.
- Regras que o banco não garante sozinho e ficam na aplicação: P02 na alteração (capacidade não menor que o total de inscritos), validação de extensão e tamanho do upload, remoção dos arquivos do disco e a data do evento não ser passada.

