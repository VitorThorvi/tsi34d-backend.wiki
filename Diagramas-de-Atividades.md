# Entrega 2: Diagramas de Atividades

## Apresentação

Será apresentada ao vivo em aula.

## Sobre os diagramas

Três processos:

- cadastrar e divulgar um evento
- alterar ou remover um evento
- inscrever um participante em um evento

Abaixo está o diagrama de atividades conforme a seção 2.4 de Wazlawick:
- raias por papel (Administrador, Sistema Eventos do Campus e Participante)
- ações humanas e do sistema 
- decisões com a pergunta dentro do losango
- e condições entre colchetes.

### DA01: Cadastrar e divulgar evento

Administrador cadastra um evento. Depois da conferência dos dados, o evento fica
disponível para consulta pelos Participantes.

![DA01: Cadastrar e divulgar evento](diagramas/da01-cadastrar-divulgar-evento.png)

### DA02: Alterar ou remover evento

Administrador altera ou remove um evento cadastrado. Remoção exige confirmação
e não é permitida quando o evento já possui inscrições.

![DA02: Alterar ou remover evento](diagramas/da02-alterar-remover-evento.png)

### DA03: Inscrever participante em evento

Participante escolhe um evento e tenta se inscrever. O sistema impede a
inscrição duplicada e respeita o limite de vagas.

![DA03: Inscrever participante em evento](diagramas/da03-inscrever-participante.png)

## Uso de Inteligência Artificial

Não foi usado.

