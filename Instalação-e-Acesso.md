# Instalação e Acesso

Instruções para download, execução, populate e dados de acesso do Eventos do
Câmpus.

## Requisitos

Docker e Docker Compose. Nada mais precisa ser instalado.

## Download

```bash
git clone git@github.com:VitorThorvi/tsi34d-backend.git
cd tsi34d-backend
```

## Execução

```bash
cp .env.example .env
./run composer install
./run up -d
```

Aplicação em <http://localhost>.

## Populate

Recria as tabelas a partir de `database/schema.sql` e cria os dois usuários abaixo:

```bash
./run db:populate
```

## Dados de acesso

| Perfil | E-mail | Senha |
|---|---|---|
| Administrador | admin@example.com | 123456 |
| Participante | user@example.com | 123456 |

Áreas: `/dashboard` (qualquer usuário autenticado) e `/admin` (somente
administrador).

## Testes

```bash
./run test tests/Unit
./run test tests/Integration
./run test:browser
```
