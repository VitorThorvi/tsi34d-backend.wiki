# Entrega 4.1: Autenticação e Área Restrita

## Descrição geral

Primeira etapa da Entrega 4 (Sistema): gerenciamento de acesso, com login e
logout, uma área do usuário (`/dashboard`) e uma área administrativa (`/admin`).

A área restrita permite acesso exclusivo a usuários previamente autenticados
mediante credenciais válidas (RF02). O módulo administrativo é protegido e
acessível estritamente por usuários com privilégios de administrador (RF03).

### Propósito e importância no sistema

Todo o restante do Eventos do Câmpus depende de saber quem está usando o sistema:
quem cadastra e divulga um evento (DA01, DA02), quem se inscreve (DA03) e quem
administra. Sem autenticação, nenhuma dessas ações tem dono. Esta etapa cria a
base: entrar, sair e duas áreas restritas, uma para cada perfil.

### Diferenças de ações entre os tipos de usuários

| Ação | Administrador | Participante |
|---|---|---|
| Login e logout | Sim | Sim |
| Acesso à Área do Usuário (`/dashboard`) | Sim | Sim |
| Acesso à Área Administrativa (`/admin`) | Sim | Não: redirecionado ao `/dashboard` com aviso |

O perfil fica na coluna `users.role` (`admin` ou `participant`), conforme o
[Modelo do Banco de Dados](Modelo-do-Banco-de-Dados). O middleware `Authenticate`
barra quem não está logado (redireciona ao `/login`); o middleware `Admin` barra
quem está logado sem perfil de administrador.

## Pull Request

- PR principal (avaliada): [#8 [E4.1] feat: Autenticação: área administrativa e área do usuário](https://github.com/VitorThorvi/tsi34d-backend/pull/8) (`epic/auth → main`).
- PRs internas, na ordem em que foram mescladas em `epic/auth`:
  1. [#3 feat: Login e logout](https://github.com/VitorThorvi/tsi34d-backend/pull/3)
  2. [#4 feat: Área do usuário autenticado](https://github.com/VitorThorvi/tsi34d-backend/pull/4)
  3. [#5 feat: Área administrativa e perfil de usuário](https://github.com/VitorThorvi/tsi34d-backend/pull/5)
  4. [#6 feat: Populate com usuários iniciais](https://github.com/VitorThorvi/tsi34d-backend/pull/6)
  5. [#7 fix: Alinhar tabela users ao modelo do banco de dados](https://github.com/VitorThorvi/tsi34d-backend/pull/7)

## Instalação e acesso

Instruções para download, execução, populate e dados de acesso na página
[Instalação e Acesso](Instalação-e-Acesso).

## Testes automatizados

| Tipo | Ferramenta | Arquivos |
|---|---|---|
| Aceitação | Codeception | `tests/Acceptance/authentications/LoginCest.php`, `tests/Acceptance/dashboard/DashboardCest.php`, `tests/Acceptance/admin/AdminDashboardCest.php` |
| Acesso a rotas | PHPUnit + Guzzle | `tests/Integration/Access/DashboardAccessTest.php`, `tests/Integration/Access/HomeAccessTest.php` |
| Unitários | PHPUnit | `tests/Unit/Models/Users/UserTest.php`, `tests/Unit/Lib/Authentication/AuthTest.php`, `tests/Unit/Lib/FlashMessageTest.php` |

Comandos: `./run test tests/Unit`, `./run test tests/Integration`,
`./run test:browser`.

## Vídeo

[Entrega 4.1 - Autenticação e Área Restrita](https://www.youtube.com/watch?v=BhBYBMXadL0)

## Uso de Inteligência Artificial

| Ferramenta | Finalidade |
|---|---|
| Claude Code | Rascunho dos textos das PRs, das páginas desta wiki; revisão da tabela `users` contra o Modelo do Banco de Dados da Entrega 3. |
| Codex | Segunda opinião sobre diagnósticos e trechos de código durante o desenvolvimento. |

Exemplo de prompt: "Verifique as diferenças entre a tabela `users` implementada e
o Modelo do Banco de Dados da Entrega 3". Resultado: lista de não conformidades
(`role` com valores `user`/`admin` em vez de `admin`/`participant`, `email`
VARCHAR(50), ausência de `last_login_at`, `created_at` e `updated_at`), que
originou a PR #7.

Revisão da equipe: todo texto e código sugerido foi lido e testado antes de
entrar nas PRs. O CI (PHPUnit, Codeception, PHPCS e PHPStan) roda em cada PR.
