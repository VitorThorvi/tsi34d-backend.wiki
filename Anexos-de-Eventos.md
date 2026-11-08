# Entrega 4.3: Anexos de Eventos

## Descrição geral

Esta é a "galeria de imagens com relação 1xN" da planilha de avaliação: cada Evento tem
vários Anexos (tabela `event_files`, RF07). O Anexo é uma imagem (JPEG ou PNG, até 2 MB), como o
cartaz do Evento.

O Administrador envia, vê e remove Anexos na página do Evento (`/admin/events/{id}`), na Área
Administrativa. A galeria mostra a miniatura e o nome original de cada Anexo, com o botão "Remover".
Sem Anexos, a página mostra "Nenhum anexo.". Um arquivo por envio. O Participante não vê os
Anexos nesta entrega: a tela pública do Evento nasce na 4.4.

### Propósito e importância no sistema

O Anexo dá cara ao Evento. O cartaz é o que o aluno reconhece quando o Evento é divulgado hoje
em grupos e murais. Com ele guardado no sistema, o cartaz fica no mesmo lugar que a data, o local
e as vagas.

Por ser a relação 1xN do sistema, o Anexo também mostra como o banco protege os dados:

- só existe Anexo de um Evento que existe (chave estrangeira)
- remover o Evento remove os Anexos, no banco e no disco (cascata)
- só entra imagem de verdade: formato, tamanho e conteúdo são conferidos no servidor.

### Validações

No servidor, em `EventFileUpload`. A primeira falha interrompe o envio e nada é gravado:

| Checagem | Exemplo rejeitado |
|---|---|
| erro de upload do PHP | envio sem arquivo, envio incompleto |
| tamanho até 2 MB | imagem de 3 MB |
| extensão do nome em `jpg`, `jpeg` ou `png` | `malicioso.php` (vale só a última extensão: `foto.png.php` é `php`) |
| tipo MIME real, lido do conteúdo do arquivo (`finfo`), em `image/jpeg` ou `image/png` | script renomeado para `falso.png`. O tipo informado pelo navegador é ignorado |
| extensão coerente com o MIME | imagem PNG chamada `foto.jpg` |

A mensagem aparece no flash "Anexo não enviado: ...", e a página do Evento é mostrada de novo.

### Segurança do upload

- o nome gravado é aleatório (`bin2hex(random_bytes(16))`). A extensão vem do MIME verificado, nunca do
  nome enviado. O nome original só é guardado para exibição
- o nginx só serve `css`, `js`, `jpeg`, `png` e `jpg` como arquivo estático. Qualquer outro caminho cai no
  `index.php`, então um `.php` em `uploads/` não executa
- o limite de 2 MB é validado no código. O PHP e o nginx aceitam até 40 MB
- se o registro no banco falhar depois de o arquivo ser movido, o arquivo é apagado
- só o Administrador acessa as rotas: sem login vai para `/login`, e o Participante vai para `/dashboard`
  com "Acesso restrito a administradores".

### Integridade

| Regra | Quem garante |
|---|---|
| Anexo só existe para Evento existente | banco (chave estrangeira): o `INSERT` com `event_id` inexistente falha |
| remover o Evento remove as linhas dos Anexos | banco (`ON DELETE CASCADE`) |
| remover o Evento remove os arquivos e a pasta `uploads/events/{id}/` | aplicação (`Event::safeDestroy`), depois de o `DELETE` dar certo |
| remover o Anexo remove o arquivo | aplicação (`EventFile::destroy`) |
| Evento com Inscrições não é removido (P03) | aplicação e banco (`RESTRICT` em `event_user`) |

A aplicação apaga o disco depois do `DELETE`, para não perder arquivos se o banco recusar a remoção.

## Pull Request

- PR principal (avaliada): branch [`epic/anexos-eventos`](https://github.com/VitorThorvi/tsi34d-backend/tree/epic/anexos-eventos); link da PR adicionado quando ela for aberta <!-- PREENCHER: link da PR final (epic/anexos-eventos → main), no formato [#N [E4.3] feat: Anexos de Eventos (relação 1xN)](URL) -->
- PRs internas, na ordem em que foram mescladas em `epic/anexos-eventos`:
  1. `feature/event-files-model`: tabela, model `EventFile`, relações e cascata no disco ([#18](https://github.com/VitorThorvi/tsi34d-backend/pull/18))
  2. `feature/event-files-upload`: service `EventFileUpload`, validações e fixtures ([#19](https://github.com/VitorThorvi/tsi34d-backend/pull/19))
  3. `feature/event-files-admin`: rotas, controller e galeria na página do Evento ([#20](https://github.com/VitorThorvi/tsi34d-backend/pull/20))

## Vídeo

Link adicionado depois da gravação.

<!-- PREENCHER: link do vídeo da Entrega 4.3, no formato [Entrega 4.3 - Anexos de Eventos](URL) -->

## Instalação e acesso

Download, execução, populate, dados de acesso e dados de demonstração na página
[Instalação e Acesso](Instalação-e-Acesso). O populate não cria Anexos: o envio é feito pela interface.

## Conceitos

Referências completas no fim da página.

### Chave estrangeira (FK)

Atributo de uma tabela cujo valor precisa existir como chave primária em outra tabela. É o que liga as duas.

> "chamado de chave estrangeira (ou *foreign key*) de r₁, referenciando r₂" (Silberschatz, Korth e Sudarshan, p. 26)

Date (p. 235-236) generaliza: o valor também pode coincidir com o de uma chave candidata, e o contrário não vale (Evento sem Anexos é possível).

No projeto: `event_files.event_id` aponta para `events.id` (`fk_event_files_event`), `NOT NULL`. Como a chave fica
do lado dos Anexos, vários Anexos apontam para o mesmo Evento: é a relação 1xN. No framework, a mesma ligação é
`EventFile::event()` (`BelongsTo`) e `Event::files()` (`HasMany`).

### Integridade referencial

Garantia de que nenhuma chave estrangeira aponta para um registro que não existe.

> "o banco de dados não pode conter quaisquer valores de chaves estrangeiras não correspondentes" (Date, p. 237)

Para Silberschatz, Korth e Sudarshan (p. 27), a chave estrangeira é o mecanismo, e a integridade referencial é a regra.

No projeto: um `INSERT` em `event_files` com `event_id` inexistente é recusado pelo banco, e o PDO lança
`PDOException`. É o teste `test_event_file_with_unknown_event_should_be_rejected_by_the_foreign_key`.

### CASCADE, SET NULL e RESTRICT

Ações referenciais: o que o banco faz com as linhas filhas quando o pai é excluído. Declaram-se na chave
estrangeira, com `ON DELETE` e `ON UPDATE`.

| Ação | Ao excluir o pai |
|---|---|
| `RESTRICT` | a exclusão é recusada enquanto houver filhas |
| `CASCADE` | as filhas são excluídas junto |
| `SET NULL` | as filhas ficam, com a chave estrangeira em `NULL` |

> "atribuição de nulo não é permitida se a chave estrangeira não permite valores nulos" (Mannino, p. 55)

Machado (p. 56) alerta que a cascata é arriscada, porque pode apagar muitos dados.

No projeto: `fk_event_files_event` usa `ON DELETE CASCADE ON UPDATE CASCADE`.

- `SET NULL` não vale: `event_id` é `NOT NULL`, e sobraria um arquivo sem dono
- `RESTRICT` obrigaria remover os Anexos um a um antes do Evento. O Anexo só existe como parte do Evento
- o `RESTRICT` do projeto fica em `event_user.event_id`: a Inscrição é registro de um Participante, e P03 impede
  remover Evento com Inscrições. O risco apontado por Machado fica contido: a cascata só alcança os Anexos do
  próprio Evento, e só depois dessa verificação.

O banco não conhece o disco. Por isso a aplicação apaga os arquivos (seção Integridade).

### `multipart/form-data`

Tipo de codificação que o formulário declara no atributo `enctype` para enviar arquivos, junto com `method="POST"`.
No PHP, o arquivo chega em `$_FILES`, na chave igual ao `name` do `<input type="file">`.

> "É esse comando que vai informar ao navegador que está sendo enviado um arquivo" (Saraiva e Barreto, p. 186)

> o `enctype` especifica "o tipo de codificação que o navegador deve usar para enviar os dados" (Duckett, p. 92)

Duckett (p. 92) avisa que o atributo `accept` só facilita a escolha do arquivo e que o tipo deve ser validado
também no servidor. A estrutura em partes do corpo da requisição (o `boundary`) está descrita na RFC 7578.

No projeto: o formulário da seção "Anexos" tem `enctype="multipart/form-data"`, envia por POST para
`/admin/events/{id}/files` e tem `<input type="file" name="file" accept="image/jpeg,image/png">`. O arquivo chega
em `$_FILES['file']`, e `EventFileUpload` o valida.

### MIME type

Rótulo padronizado `tipo/subtipo` (como `image/png`) que identifica a natureza de um conteúdo.

> "o tipo MIME reconhece o arquivo pelo seu conteúdo" (Saraiva e Barreto, p. 193)

Os autores usam a validação contra quem tenta burlar o sistema trocando a extensão. Forouzan (p. 833) descreve o
cabeçalho `Content-Type`, com tipo e subtipo separados por barra.

No projeto: o `EventFileUpload` lê o conteúdo com `finfo` e aceita só `image/jpeg` e `image/png`
(`EventFile::MIME_TYPES`). Não confia no nome nem no `type` enviado pelo navegador, que em `$_FILES` só existe se
o navegador o fornecer. O exemplo do livro lê esse `type`; a verificação por `finfo` é decisão do projeto. A
extensão gravada vem do MIME verificado, então um `script.php` renomeado para `.png` é rejeitado.

## Banco de dados

Tabelas da funcionalidade: `events` e `event_files`. Modelo completo em
[Modelo do Banco de Dados](Modelo-do-Banco-de-Dados).

`event_files` (`database/schema.sql:56-67`):

| Coluna | Tipo | Regra no banco |
|---|---|---|
| `id` | `INT AUTO_INCREMENT` | chave primária |
| `event_id` | `INT` | `NOT NULL`, FK para `events.id` |
| `name` | `VARCHAR(255)` | `NOT NULL`. Nome original enviado (`cartaz.png`), só para exibição |
| `path` | `VARCHAR(255)` | `NOT NULL`. Caminho público: `/assets/uploads/events/{event_id}/{nome gerado}.png` |
| `mime_type` | `VARCHAR(100)` | `NOT NULL`. `image/jpeg` ou `image/png`, verificado pelo conteúdo |
| `created_at` | `TIMESTAMP` | automático |

```sql
CONSTRAINT fk_event_files_event FOREIGN KEY (event_id) REFERENCES events (id)
    ON DELETE CASCADE ON UPDATE CASCADE
```

A ordem dos `DROP TABLE` é `event_user`, `event_files`, `events`, `users`: quem tem a chave estrangeira é apagado
antes de quem é referenciado.

Demonstração no `./run db:console`:

```sql
-- Anexo para Evento inexistente falha
INSERT INTO event_files (event_id, name, path, mime_type)
VALUES (999999, 'x.png', '/assets/uploads/events/999999/x.png', 'image/png');
-- ERROR 1452: Cannot add or update a child row: a foreign key constraint fails

-- Cascata (Evento sem Inscrições)
SELECT id, event_id, name, path FROM event_files WHERE event_id = <ID>;
DELETE FROM events WHERE id = <ID>;
SELECT COUNT(*) FROM event_files WHERE event_id = <ID>;  -- 0
```

## Código

As referências `arquivo:linha` desta página foram conferidas na branch
`epic/anexos-eventos` (commit `2f4f87e`).

### Os quatro fluxos

O controller é fino: lê a requisição, chama o service ou o Model e redireciona com flash. Toda decisão sobre o
arquivo está no `EventFileUpload`, e as regras de integridade estão no banco e nos Models. Middlewares, `render` e
flash são os mesmos da [Entrega 4.2](CRUD-de-Eventos).

| Fluxo | Caminho |
|---|---|
| Registro | `GET /admin/events/{id}` mostra o formulário (`app/views/admin/events/show.phtml:45-49`) → `POST /admin/events/{id}/files` → `EventFilesController::create` busca o Evento e chama `EventFileUpload::upload($_FILES['file'])` (`app/Controllers/Admin/EventFilesController.php:14-31`) → o service valida (`app/Services/EventFileUpload.php:85-117`), gera o nome, cria a pasta, move o arquivo e faz `save()` do `EventFile` (`EventFileUpload.php:147-180`) → flash "Anexo enviado com sucesso!" e redirect para `admin.events.show` |
| Visualização | `EventsController::show` lê `$event->files`. O `__get` do Model reconhece `files()` (`HasMany`) e chama `get()`, um `SELECT ... FROM event_files WHERE event_id = :event_id` (`core/Database/ActiveRecord/Model.php:45-70`, `HasMany.php:19-22`) → a view desenha a grade de miniaturas, com `htmlspecialchars` no caminho e no nome (`show.phtml:59-81`) |
| Remoção do Anexo | botão "Remover": formulário `POST` com `_method=DELETE` (`show.phtml:72-76`) → `EventFilesController::destroy` busca o Anexo dentro do Evento, por `HasMany::findById` (`EventFilesController.php:36-52`, `HasMany.php:34-42`). Um Anexo de outro Evento não é achado → `EventFile::destroy()` apaga a linha e depois o arquivo (`app/Models/EventFile.php:57-66`) |
| Remoção do Evento | `Event::safeDestroy()` recusa se há Inscrições. Senão faz o `DELETE`, a chave estrangeira apaga as linhas dos Anexos, e só então `removeUploadsFromDisk()` apaga os arquivos e a pasta (`app/Models/Event.php:144-157` e `189-218`) |

### Framework

| Peça | O que faz |
|---|---|
| `BelongsTo` (`EventFile::event()`) | `Event::findBy(['id' => $anexo->event_id])`. Fica no lado N, onde está a chave (`EventFile.php:41-44`, `BelongsTo.php:14-18`) |
| `HasMany` (`Event::files()`) | `EventFile::where(['event_id' => $evento->id])` (`Event.php:128-131`, `HasMany.php:19-22`). `HasMany::findById` filtra por chave estrangeira e `id` ao mesmo tempo |
| `EventFileUpload` | service equivalente ao `ProfileAvatar` do projeto de referência do professor, generalizado: vários Anexos por Evento em vez de um avatar por usuário. `upload()` devolve o Anexo salvo ou `null`, e `errors()` traz a mensagem (`app/Services/EventFileUpload.php`) |
| `moveFile()` protegido | o teste unitário o substitui por `copy`, porque `move_uploaded_file` só aceita upload HTTP real (`EventFileUpload.php:76-79`) |
| `EventFile` | `validates()` exige `event_id`, `name`, `path` e `mime_type` dentro de `MIME_TYPES`. `absolutePath()` junta a raiz de `public` com o caminho (`EventFile.php:23-52`) |

Extra do framework (bônus): validações de arquivo genéricas em `lib/Validations.php`. Servem a qualquer Model, sem
conhecer Evento nem imagem:

- `fileMaxSize`: tamanho do arquivo até o limite, em bytes (`Validations.php:147-157`)
- `fileExtension`: extensão do nome dentro da lista (`Validations.php:167-178`).

Limitações:

- a galeria não mostra a data do Anexo: o `ActiveRecord` só carrega as colunas listadas em `$columns`, e
  `created_at` não está entre elas
- um arquivo por envio, só JPEG e PNG
- se o PHP morrer entre o `DELETE` e a limpeza do disco, o arquivo fica órfão. É o preço de nunca perder arquivo
  com o banco recusando a remoção.

## Rotas

Dentro dos grupos `auth` e `admin` (`config/routes.php:19` e `23`):

| Verbo | URI | Ação | Nome |
|---|---|---|---|
| GET | `/admin/events/{id}` | `EventsController::show` (lista os Anexos) | `admin.events.show` |
| POST | `/admin/events/{id}/files` | `EventFilesController::create` | `admin.events.files.create` (`routes.php:39-40`) |
| DELETE | `/admin/events/{id}/files/{file_id}` | `EventFilesController::destroy` | `admin.events.files.destroy` (`routes.php:41-42`) |

Não há rota própria de listagem: a galeria é desenhada pela `show` do Evento. O `Router` aceita vários `{param}`
por rota (`core/Router/Route.php:89-92`). O formulário `POST` vira `DELETE` pelo campo `_method`.

## Testes automatizados

| Tipo | Ferramenta | Arquivos (em `tests/`) |
|---|---|---|
| Aceitação | Codeception | `Acceptance/admin/events/files/`: `UploadEventFileCest` (upload e arquivo no disco), `UploadInvalidEventFileCest` (script renomeado e envio vazio), `ViewEventFilesCest` (vazio e miniaturas), `DeleteEventFileCest` (linha e arquivo somem) |
| Acesso (2 rotas: sem login e Participante barrados; Administrador remove) | PHPUnit + Guzzle | `Integration/Access/EventFilesAccessTest.php` |
| Controller | PHPUnit | `Integration/Controllers/Admin/EventFilesControllerTest.php` |
| Unitários dos Models | PHPUnit | `Unit/Models/EventFiles/EventFileTest.php` e `Unit/Models/Events/EventTest.php` (`files()`, `safeDestroy`, cascata do banco, FK recusa Evento inexistente) |
| Unitários do service de upload | PHPUnit | `Unit/Services/EventFileUploadTest.php`: PNG e JPEG válidos, extensão fora da lista, `.php`, script renomeado para `.png`, `type` do cliente ignorado, extensão que não combina com o conteúdo, 2 MB e acima, erros do PHP, falha ao mover |
| Unitários das validações novas | PHPUnit | `Unit/Lib/Validations/FileValidationsTest.php` |

Arquivos de apoio em `tests/files/`: `anexo_valido.png`, `anexo_valido.jpg`, `malicioso.php` e `falso.png`.

Totais: 207 unitários, 61 de integração e 29 de aceitação.
Comandos: `./run test tests/Unit`, `./run test tests/Integration`, `./run test:browser`.

## Uso de Inteligência Artificial

| Ferramenta | Finalidade |
|---|---|
| Claude Code | implementação de tarefas independentes em paralelo: banco, model, service, controller e testes |

Exemplos de prompt, resultado e revisão:

| Prompt (resumido) | Resultado | Revisão da equipe |
|---|---|---|
| "Crie a tabela `event_files` com chave estrangeira em cascata, o model `EventFile` e `Event::files()`, apagando os arquivos do disco ao remover o Evento, com testes unitários." | `event_files`, `EventFile`, `Event::files()` e `safeDestroy()`. CI verde | equipe definiu a cascata no banco e no disco. A especificação apagava o disco antes do `DELETE`; ficou depois, para o banco poder recusar sem perder arquivos |
| "Crie o service `EventFileUpload` (2 MB, extensão, MIME real por `finfo`, nome aleatório) e validações de arquivo em `lib/Validations.php`, com testes unitários." | `EventFileUpload`, 2 validações novas e 29 testes unitários. CI verde | equipe restringiu o Anexo a JPEG e PNG, até 2 MB, e tirou o PDF |
| "Crie as rotas, o controller e a galeria de Anexos na página do Evento, com testes de acesso, de controller e de aceitação; confira o fluxo no navegador." | 2 rotas, `EventFilesController`, galeria e 22 testes novos (16 de integração e 6 de aceitação). CI verde e fluxo conferido no navegador | equipe escolheu a galeria na página do Evento e um arquivo por envio. A data do Anexo ficou de fora: o `ActiveRecord` não carrega `created_at` |

Análise crítica:

- as decisões de escopo foram da equipe: Anexo só com imagens, cascata, galeria na página do Evento e divisão das PRs. A IA implementou e propôs ajustes
- todo código passa pelo CI (PHPUnit, Codeception, PHPCS e PHPStan)

## Retificação das páginas anteriores

Em 08/11/2026, junto com esta entrega, o Anexo passou a aceitar apenas imagens (JPG ou PNG, até 2 MB). O PDF foi
retirado. Duas páginas foram retificadas, cada uma com a linha "Retificado em 08/11/2026":

- [Descrição do Projeto](Descrição-do-Projeto): o RF07 passa a dizer "imagens JPG ou PNG, como o cartaz, com até 2 MB"
- [Modelo do Banco de Dados](Modelo-do-Banco-de-Dados): a galeria de `event_files` guarda só `image/jpeg` e
  `image/png`, verificados pelo conteúdo.

## Referências

- DATE, C. J. **Introdução a sistemas de banco de dados**. Tradução de Daniel Vieira. 1. ed. Rio de Janeiro: LTC, 2023. E-book. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788595154322/>. Acesso em: 8 nov. 2026. Usado em chave estrangeira (cap. 9, p. 235-236) e integridade referencial (cap. 9, p. 236-238).
- DUCKETT, Jon. **PHP&MYSQL**: desenvolvimento web no lado do servidor. Tradução de Eveline Vieira Machado. 1. ed. Rio de Janeiro: Alta Books, 2024. E-book. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9786555205930/>. Acesso em: 8 nov. 2026. Usado em `multipart/form-data` (cap. 7, p. 92 no leitor do e-book).
- FOROUZAN, Behrouz A. **Comunicação de dados e redes de computadores**. 4. ed. Porto Alegre: AMGH, 2010. E-book. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788563308474/>. Acesso em: 8 nov. 2026. Usado em MIME type (cap. 26, seção 26.2, p. 831-833).
- MACHADO, Felipe Nery Rodrigues. **Banco de dados**: projeto e implementação. 4. ed. São Paulo: Érica, 2020. E-book. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788536532707/>. Acesso em: 8 nov. 2026. Usado em CASCADE, SET NULL e RESTRICT (cap. 3, seção 3.7.1, p. 56).
- MANNINO, Michael V. **Projeto, desenvolvimento de aplicações e administração de banco de dados**. 3. ed. Porto Alegre: AMGH, 2014. E-book. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788580553635/>. Acesso em: 8 nov. 2026. Usado em CASCADE, SET NULL e RESTRICT (cap. 3, seção 3.3, p. 55).
- SARAIVA, Maurício de Oliveira; BARRETO, Jeanine dos Santos. **Desenvolvimento de sistemas com PHP**. Porto Alegre: SAGAH, 2018. E-book. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788595023222/>. Acesso em: 8 nov. 2026. Usado em `multipart/form-data` (cap. "Linguagem PHP com upload de arquivos", p. 186-187) e MIME type (mesmo capítulo, p. 190 e 193).
- SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. **Sistema de banco de dados**. 7. ed. Rio de Janeiro: LTC, 2025. E-book. Disponível em: <https://integrada.minhabiblioteca.com.br/#/books/9788595157552/>. Acesso em: 8 nov. 2026. Usado em chave estrangeira (cap. 2, seção 2.3, p. 26) e integridade referencial (p. 27).
- MASINTER, L. **RFC 7578**: Returning Values from Forms: multipart/form-data. IETF, jul. 2015. Disponível em: <https://www.rfc-editor.org/rfc/rfc7578>. Usado em `multipart/form-data` (estrutura em partes e `boundary`).
