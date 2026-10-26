# Entrega 4.2: CRUD de Eventos

## Descrição geral

CRUD completo da entidade Evento (tabela `events`, RF04).
Administrador cadastra, lista, vê, altera e remove Eventos na Área Administrativa (`/admin/events`).
Participante não acessa essas telas.

### Propósito e importância no sistema

Evento é o centro do sistema. Sem Evento não há o que divulgar nem onde se inscrever.
Dependem dele:

- Inscrições (4.4): Participante se inscreve num Evento. As vagas (`capacity`) limitam as Inscrições
- Anexos (4.3): cartaz e programação pertencem a um Evento
- lista de Eventos: é o que o Participante consulta para saber o que acontece no câmpus.

Por isso o CRUD protege os dados que dependem do Evento (regras P02 e P03, abaixo).

### Formulário

| Campo | Tipo | Regra |
|---|---|---|
| Título | `text` | obrigatório |
| Descrição | `textarea` | obrigatória |
| Tipo | `select` | Palestra, Oficina, Minicurso ou Semana acadêmica |
| Modalidade | `radio` | Presencial, Online ou Híbrido |
| Público-alvo | `checkbox` | ao menos um: Estudantes, Professores, Servidores, Comunidade externa |
| Data | `date` | data válida, não passada |
| Local | `text` | obrigatório |
| Vagas | `number` | inteiro, no mínimo 1 |

O autor do Evento (`user_id`) é o Administrador logado. Não vem do formulário.

### Validações

De formulário, no servidor (form com `novalidate`):

- mensagem no próprio campo
- valores digitados continuam no formulário
- data não passada vale no cadastro. Na edição, só quando a data muda. Assim um Evento que já aconteceu ainda pode ter o texto corrigido
- fuso `America/Sao_Paulo`, para "hoje" ser o dia de Brasília.

Do domínio:

- P02 - na edição, vagas não podem ficar abaixo do total de Inscrições (Evento 1 do populate: 3 vagas e 3 Inscrições)
- P03 - Evento com Inscrições não é removido. O sistema mostra uma mensagem e o banco também recusa o `DELETE`.

De acesso:

- sem login: vai para `/login`
- Participante: vai para `/dashboard` com "Acesso restrito a administradores".

## Pull Request

- PR principal (avaliada): [#17 [E4.2] feat: CRUD completo de Eventos](https://github.com/VitorThorvi/tsi34d-backend/pull/17) (`epic/crud-eventos → main`).
- PRs internas, na ordem em que foram mescladas em `epic/crud-eventos`:
  1. `feature/events-schema`: [#10](https://github.com/VitorThorvi/tsi34d-backend/pull/10)
  2. `feature/events-model`: [#11](https://github.com/VitorThorvi/tsi34d-backend/pull/11)
  3. `feature/events-crud`: [#12](https://github.com/VitorThorvi/tsi34d-backend/pull/12)
  4. `fix/events-date-rules`: [#13](https://github.com/VitorThorvi/tsi34d-backend/pull/13)
  5. `feature/events-tests`: [#14](https://github.com/VitorThorvi/tsi34d-backend/pull/14)
  6. `fix/events-redirect-show`: [#16](https://github.com/VitorThorvi/tsi34d-backend/pull/16)

## Vídeo

[Entrega 4.2 - CRUD de Eventos](https://www.youtube.com/watch?v=QbfkOb56RA4)

## Instalação e acesso

Download, execução, populate, dados de acesso e dados de demonstração na página
[Instalação e Acesso](Instalação-e-Acesso).

## Conceitos

Referências completas no fim da página.

### CRUD

Create, Read, Update, Delete: as quatro operações básicas sobre os dados de uma tabela.

> "O módulo CRUD, comumente chamado de módulo de cadastro, envolve as ações de incluir, consultar, alterar e excluir dados de tabelas de bancos de dados." (Saraiva e Barreto, p. 157)

Zenker et al., Figura 7 (p. 127), liga Create a POST, Read a GET, Update a PUT e Delete a DELETE.

No projeto: `create`, `index` e `show`, `update` e `destroy` do Evento.

### MVC

Model-View-Controller divide a aplicação em três camadas.

> "O padrão MVC é definido por uma arquitetura de software que realiza a separação da estrutura das aplicações em três camadas que interagem entre si, sendo cada uma delas responsável por determinadas atividades." (Saraiva e Barreto, p. 215)

> "Models manage the data and/or the business logic, views contain the templates for our responses (for example, HTML pages), and controllers orchestrate requests, deciding what data to use and how to render the appropriate template." (Zapata, cap. 6, seção "The MVC pattern")

No projeto:

| Camada | Arquivo |
|---|---|
| Model | [`app/Models/Event.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Models/Event.php): validações, P02, P03 e acesso ao banco |
| View | [`app/views/admin/events/`](https://github.com/VitorThorvi/tsi34d-backend/tree/c3146782a0710ef3817aef98a80ed02581660ce4/app/views/admin/events): `index`, `show`, `new`, `edit` e o formulário `_form` |
| Controller | [`app/Controllers/Admin/EventsController.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php): recebe a requisição, chama o Model e escolhe a View |

### MVC comparado com MVP, MVVM e HMVC

Os três primeiros mantêm Model e View e trocam o mediador. Para Zenker et al. (p. 94), servem para "separar as responsabilidades e organizar o código de interface de usuário, separando o que é modelo, o que é visão e o que é mediador".

- MVP: "nele, o controlador é substituído pelo apresentador" (Zenker et al., p. 98). View passiva: não conhece o Model
- MVVM: "Pode-se dizer que o MVVM é uma especialização do MVP." (Zenker et al., p. 99). O ViewModel substitui o Presenter e liga a View ao Model por *data binding*
- HMVC: nenhum livro do acervo da UTFPR (Minha Biblioteca e EBSCO) trata do tema. A Pearson não faz parte do acervo digital da UTFPR. Descrição sem livro: vários trios MVC aninhados (módulos). Um controller pode chamar outro trio.

| Padrão | Mediador | View | Testes | Fonte |
|---|---|---|---|---|
| MVC | Controller recebe a requisição, aciona o Model e escolhe a View | recebe os dados do Controller | "o controlador dificulta os testes de unidade" | Zenker et al., p. 96-97 e 101; Saraiva e Barreto, p. 215 |
| MVP | Presenter recebe as entradas da View, pede ao Model e atualiza a View | passiva, não conhece o Model | "muito mais fácil testar a unidade e simular a visualização" | Zenker et al., p. 98-99 e 101 |
| MVVM | ViewModel guarda o estado e a lógica da tela | liga-se ao ViewModel por *data binding* | facilita os testes unitários | Zenker et al., p. 99-101 |
| HMVC | trio MVC que chama outro trio | - | - | sem livro |

Zenker et al. comparam os padrões em aplicações com telas (Android). No back-end web, o MVC vem de Saraiva e Barreto e de Zapata.

No projeto: MVC no servidor. A View é um template HTML, sem *data binding*. Não há Presenter, ViewModel nem módulos aninhados.

### Rotas RESTful

A URL nomeia o recurso, no plural e de forma consistente (`/admin/events`, `/admin/events/{id}`). O verbo HTTP define a ação.

> "an endpoint should point to a specific resource (for example, books or tweets), and you should make that clear in your endpoint." (Zapata, cap. 9, "Best practices with REST APIs" > "Consistency in your endpoints")

> "PUT requests either create a resource or update it, but the affected resource is the one defined by the endpoint and nothing else." (Zapata, cap. 9, "The foundations of REST APIs" > "POST and PUT")

> "As with PUT requests, DELETE endpoints should identify the specific resource to be deleted." (Zapata, cap. 9, "The foundations of REST APIs" > "DELETE")

Zenker et al. (p. 126): serviços implementados com REST "são conhecidos como RESTful web services" e são "identificados pelo seu identificador uniforme de recursos (URI)".

No projeto: as rotas `admin.events.*` (seção Rotas).

## Banco de dados

Tabelas da funcionalidade: `users`, `events` e `event_user`. Modelo completo em
[Modelo do Banco de Dados](Modelo-do-Banco-de-Dados).

[`events`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/database/schema.sql#L21-L38):

| Coluna | Tipo | Regra no banco |
|---|---|---|
| `user_id` | `INT` | FK para `users.id` (Administrador autor) |
| `title`, `location` | `VARCHAR(255)` | `NOT NULL` |
| `description` | `TEXT` | `NOT NULL` |
| `kind` | `ENUM('lecture','workshop','short_course','academic_week')` | só os 4 valores |
| `modality` | `ENUM('in_person','online','hybrid')` | só os 3 valores |
| `audience` | `SET('students','professors','staff','community')` | um ou mais, gravados como `students,staff` |
| `starts_on` | `DATE` | `NOT NULL` |
| `capacity` | `INT` | [`CHECK (capacity >= 1)`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/database/schema.sql#L34) |
| `created_at`, `updated_at` | `TIMESTAMP` | automáticos |

[`event_user`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/database/schema.sql#L43-L53) é a Inscrição: liga Participante (`user_id`) e Evento (`event_id`), N:N.
O [índice único `(event_id, user_id)`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/database/schema.sql#L48) impede duas Inscrições iguais.

Chaves estrangeiras, todas `ON DELETE RESTRICT ON UPDATE CASCADE`:

- [`fk_events_user`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/database/schema.sql#L35-L36): `events.user_id` → `users.id`
- [`fk_event_user_event`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/database/schema.sql#L49-L50): `event_user.event_id` → `events.id`. Garante P03 no banco
- [`fk_event_user_user`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/database/schema.sql#L51-L52): `event_user.user_id` → `users.id`.

Vagas restantes não é coluna: é `capacity` menos as linhas de `event_user` ([`Event.php#L137-L140`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Models/Event.php#L137-L140)).

## Código

### Caminho de toda requisição

1. `Request` lê o verbo de `_method`, se existir. Assim um formulário `POST` vira `PUT` ou `DELETE` ([`Request.php#L18`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Http/Request.php#L18)).
2. `Router` usa a primeira rota que combina com verbo e URI ([`Router.php#L109-L120`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Router/Router.php#L109-L120)).
3. Middlewares: `admin` barra o Participante ([`Admin.php#L17-L19`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Middleware/Admin.php#L17-L19)). `auth` barra quem não está logado ([`Authenticate.php#L14-L16`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Middleware/Authenticate.php#L14-L16)).
4. Ação do `EventsController`. Ela chama o Model e faz `render` ou `redirect`.

### Os sete cenários

| Cenário | Fluxo |
|---|---|
| 1. Cadastro com dados incorretos | `POST /admin/events` → `create` copia os campos do form e define o autor ([`EventsController.php#L49-L53`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L49-L53)) → `save()` chama `validates()` ([`Model.php#L139-L141`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L139-L141), [`Event.php#L60-L82`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Models/Event.php#L60-L82)) → há erros, `save()` devolve `false` sem tocar o banco ([`Model.php#L183`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L183)) → flash de erro e `render` do `new` com o mesmo objeto ([`EventsController.php#L58-L61`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L58-L61)) → cada campo mostra o erro ([`_form.phtml#L11-L14`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/views/admin/events/_form.phtml#L11-L14)) |
| 2. Cadastro bem-sucedido | mesmo início → sem erros, `INSERT` com prepared statement e `id` novo via `lastInsertId` ([`Model.php#L143-L159`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L143-L159)) → flash de sucesso e redirect para `admin.events.show` ([`EventsController.php#L55-L57`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L55-L57)) |
| 3. Atualização com dados incorretos | `GET /admin/events/{id}/edit` ([`EventsController.php#L65-L75`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L65-L75)) → form envia `_method=PUT` ([`_form.phtml#L17-L19`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/views/admin/events/_form.phtml#L17-L19)) → `update` faz `findById` e copia o form ([`EventsController.php#L77-L84`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L77-L84)) → validação inclui a data só se mudou ([`Event.php#L88-L99`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Models/Event.php#L88-L99)) e P02 ([`Event.php#L104-L115`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Models/Event.php#L104-L115)) → flash de erro e `render` do `edit` ([`EventsController.php#L89-L92`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L89-L92)) |
| 4. Atualização bem-sucedida | mesmo início → `UPDATE events SET ... WHERE id = :id` ([`Model.php#L160-L179`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L160-L179)) → flash de sucesso e redirect para `admin.events.show` ([`EventsController.php#L86-L88`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L86-L88)) |
| 5. Listagem | `GET /admin/events` → `index` pede a página 1 com 5 por página ([`EventsController.php#L16-L26`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L16-L26)) → `Model::paginate` cria o `Paginator` ([`Model.php#L284-L294`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L284-L294)) → a view mostra título, tipo, data, local e inscritos/vagas ([`index.phtml#L20-L26`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/views/admin/events/index.phtml#L20-L26)) |
| 6. Remoção | botão "Remover" é um form `POST` com `_method=DELETE` ([`index.phtml#L30-L33`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/views/admin/events/index.phtml#L30-L33)) → `destroy` chama `safeDestroy()` ([`EventsController.php#L96-L110`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L96-L110)) → com Inscrições, não remove e guarda a mensagem (P03). Sem Inscrições, `DELETE` ([`Event.php#L151-L173`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Models/Event.php#L151-L173), [`Model.php#L215-L231`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L215-L231)) → flash e redirect para a listagem |
| 7. Paginação | links desenhados por `renderPagesNavigation()` ([`index.phtml#L40`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/views/admin/events/index.phtml#L40)) com a rota `admin.events.paginate` ([`EventsController.php#L21`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Controllers/Admin/EventsController.php#L21)) → `GET /admin/events/page/{page}` cai no mesmo `index` ([`routes.php#L27-L28`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L27-L28)) → `offset = per_page * (page - 1)` ([`Paginator.php#L120`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Paginator.php#L120)). 16 Eventos do populate: 4 páginas |

### Framework

| Peça | O que faz |
|---|---|
| [`save`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L139-L184) | valida. Sem erros, faz `INSERT` se `id` é `null`, senão `UPDATE`. Valores sempre por `bindValue` |
| [`all`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L261-L282) | `SELECT id, colunas FROM tabela`, sem filtro. Devolve um objeto por linha |
| [`findById`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L233-L256) | `SELECT ... WHERE id = :id`. Devolve o objeto ou `null`. Base de `show`, `edit`, `update` e `destroy` |
| [`where`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/core/Database/ActiveRecord/Model.php#L300-L330) | recebe `coluna => valor` e monta `WHERE ... AND ...`. Conta as Inscrições de P02 e P03 ([`Event.php#L131`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/app/Models/Event.php#L131)) |
| [`Validations`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Validations.php) | regra inválida chama `addError(campo, mensagem)` e devolve `false`. Já existia [`notEmpty`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Validations.php#L9-L17) |
| [`Paginator`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Paginator.php#L18-L29) | no construtor, faz [`SELECT COUNT(*)`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Paginator.php#L104-L115) e [`SELECT ... LIMIT :limit OFFSET :offset`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Paginator.php#L117-L145) |

Validações novas no framework, genéricas (servem a qualquer model):

- [`inclusion`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Validations.php#L34-L44): valor dentro da lista (`kind`, `modality`)
- [`inclusionOfAll`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Validations.php#L52-L73): ao menos um item, todos na lista (`audience`)
- [`integerMin`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Validations.php#L78-L94): inteiro maior ou igual ao mínimo (`capacity`)
- [`validDate`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Validations.php#L99-L107): data existe e está em `Y-m-d` (rejeita `2026-02-30`)
- [`notPastDate`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Validations.php#L116-L138): data de hoje em diante, no fuso do PHP ([`Dockerfile#L9-L10`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/Dockerfile#L9-L10)).

Limitação: o `Paginator` não tem `ORDER BY` ([`Paginator.php#L124-L128`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/lib/Paginator.php#L124-L128)). A listagem sai na ordem do `id`.

## Rotas

Grupo `auth` ([`routes.php#L18`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L18)) e, dentro dele, `admin` ([`routes.php#L22`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L22)):

| Verbo | URI | Ação | Nome |
|---|---|---|---|
| GET | `/admin/events` | `index` | [`admin.events.index`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L26) |
| GET | `/admin/events/page/{page}` | `index` | [`admin.events.paginate`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L27-L28) |
| GET | `/admin/events/new` | `new` | [`admin.events.new`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L29) |
| POST | `/admin/events` | `create` | [`admin.events.create`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L30) |
| GET | `/admin/events/{id}` | `show` | [`admin.events.show`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L31) |
| GET | `/admin/events/{id}/edit` | `edit` | [`admin.events.edit`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L32) |
| PUT | `/admin/events/{id}` | `update` | [`admin.events.update`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L33) |
| DELETE | `/admin/events/{id}` | `destroy` | [`admin.events.destroy`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L34-L35) |

Por que é RESTful:

- recurso na URI, ação no verbo. `/admin/events/{id}` com `GET` lê, `PUT` altera e `DELETE` remove
- nomes no padrão `admin.events.<ação>`. Views e controller geram as URLs pelo nome (`route('admin.events.edit', ['id' => $event->id])`)
- `/admin/events/new` vem antes de `/admin/events/{id}` ([`routes.php#L25`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/config/routes.php#L25)). Senão `new` seria lido como `id`.

## Testes automatizados

| Tipo | Ferramenta | Arquivos |
|---|---|---|
| Aceitação (7 cenários) | Codeception | [`tests/Acceptance/admin/events/`](https://github.com/VitorThorvi/tsi34d-backend/tree/c3146782a0710ef3817aef98a80ed02581660ce4/tests/Acceptance/admin/events): `CreateWithInvalidDataCest`, `CreateSuccessfullyCest`, `UpdateWithInvalidDataCest`, `UpdateSuccessfullyCest`, `ListEventsCest`, `DeleteEventCest`, `PaginateEventsCest` |
| Acesso (8 rotas, sem login e Participante) | PHPUnit + Guzzle | [`tests/Integration/Access/EventsAccessTest.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/tests/Integration/Access/EventsAccessTest.php) |
| Controller | PHPUnit | [`tests/Integration/Controllers/Admin/EventsControllerTest.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/tests/Integration/Controllers/Admin/EventsControllerTest.php) |
| Unitários dos models | PHPUnit | [`tests/Unit/Models/Events/EventTest.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/tests/Unit/Models/Events/EventTest.php), [`EnrollmentTest.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/tests/Unit/Models/Events/EnrollmentTest.php) |
| Unitários das validações novas | PHPUnit | [`InclusionValidationsTest.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/tests/Unit/Lib/Validations/InclusionValidationsTest.php), [`NumberAndDateValidationsTest.php`](https://github.com/VitorThorvi/tsi34d-backend/blob/c3146782a0710ef3817aef98a80ed02581660ce4/tests/Unit/Lib/Validations/NumberAndDateValidationsTest.php) |

Totais: 159 unitários, 45 de integração e 23 de aceitação.
Comandos: `./run test tests/Unit`, `./run test tests/Integration`, `./run test:browser`.

## Uso de Inteligência Artificial

| Ferramenta | Finalidade |
|---|---|
| Claude Code | implementação de tarefas independentes em paralelo: banco, models, controller, testes e textos |

Exemplos de prompt, resultado e revisão:

| Prompt (resumido) | Resultado | Revisão da equipe |
|---|---|---|
| "Implemente o model `Event` com `validates()`, as regras P02 e P03 e novas validações em `lib/Validations.php`, com testes unitários." | `Event`, `Enrollment`, 5 validações novas e `safeDestroy()`. CI verde | equipe achou dois erros: fuso UTC e data cobrada na edição. Corrigidos (fuso `America/Sao_Paulo`, data só quando muda) |
| "Implemente o CRUD seguindo o contrato de UI: rotas `admin.events.*`, controller fino, views com formulário compartilhado e testes de controller; confira o fluxo no navegador." | 8 rotas, controller, views e 15 testes de controller | equipe testou as rotas sem login. Aceitou a listagem por `id` (o `Paginator` não tem `ORDER BY`) e pediu redirect para o `show` após salvar |

Análise crítica:

- nenhuma sugestão entrou sem decisão da equipe. A IA propôs, a equipe escolheu
- todo código passa pelo CI (PHPUnit, Codeception, PHPCS e PHPStan) e pela revisão da equipe.

## Referências

- SARAIVA, Maurício O.; BARRETO, Jeanine S. **Desenvolvimento de sistemas com PHP**. Porto Alegre: SAGAH, 2018. E-book. ISBN 9788595023222. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788595023222/>. Acesso em: 23 out. 2026. Usado em CRUD (cap. "Linguagem PHP, MySQL e funções de CRUD", p. 157) e MVC (cap. "Linguagem PHP seguro", seção "Padrão Model View Controller", p. 215).
- ZAPATA, A. L. **Learning PHP 7**. Birmingham: Packt, 2016. Disponível em: <https://research.ebsco.com/linkprocessor/plink?id=d61640aa-6210-307f-83ed-53ded2beaa85>. Acesso em: 23 out. 2026. EPUB sem paginação. Usado em MVC (cap. 6 "Adapting to MVC") e rotas RESTful (cap. 9 "Building REST APIs").
- ZENKER, Aline Maciel et al. **Arquitetura de sistemas**. Porto Alegre: SAGAH, 2019. E-book. ISBN 9788595029767. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788595029767/>. Acesso em: 23 out. 2026. Usado em MVC × MVP × MVVM (cap. "Padrões arquiteturais MVC, MVP e MVVM", p. 93-101), CRUD e REST (cap. "Arquitetura orientada a serviços", p. 126-127).
