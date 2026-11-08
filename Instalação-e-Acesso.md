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
./run up -d --build
```

Aplicação em <http://localhost>.

No Linux, dê permissão à pasta de uploads uma vez, para o envio de Anexos funcionar:

```bash
sudo chown www-data:www-data public/assets/uploads
```

O `--build` reconstrói a imagem do PHP com o fuso `America/Sao_Paulo`. A data dos
Eventos é validada nesse fuso. Quem já rodou o projeto antes da Entrega 4.2 precisa
dele uma vez.

## Populate

```bash
./run db:populate
```

Recria as tabelas a partir de `database/schema.sql` e cria:

- os cinco usuários abaixo
- 16 Eventos, cadastrados pelo Administrador, com datas a partir de 14 dias depois de hoje
- 14 Inscrições, em seis Eventos.

## Dados de acesso

Senha de todos: `123456`.

| Perfil | Nome | E-mail |
|---|---|---|
| Administrador | Administrador | admin@example.com |
| Participante | Usuário | user@example.com |
| Participante | Mariana Souza | mariana@example.com |
| Participante | Carlos Pereira | carlos@example.com |
| Participante | Fernanda Lima | fernanda@example.com |

Áreas: `/dashboard` (qualquer usuário autenticado), `/admin` e `/admin/events`
(somente administrador).

## Dados de demonstração de Eventos

- 16 Eventos, 5 por página: 4 páginas
- Evento 1 ("Semana Acadêmica de Informática 2026"): 3 vagas e 3 Inscrições. Não aceita menos de 3 vagas
- Eventos com Inscrições, que não podem ser removidos: 1, 2, 3, 4, 6 e 9
- Eventos sem Inscrições, que podem ser removidos: 5, 7, 8 e 10 a 16.

## Testes

```bash
./run test tests/Unit
./run test tests/Integration
./run test:browser
```
