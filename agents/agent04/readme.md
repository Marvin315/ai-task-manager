# AI Task Manager — Agente de Gerenciamento de Tarefas

Agente de Inteligência Artificial desenvolvido em Python com **Google ADK e Gemini**, integrado à API do Trello para gerenciamento de tarefas por meio de linguagem natural.

## Funcionalidades

- Criar tarefas no Trello.
- Listar tarefas e consultar seus status.
- Alterar o status das tarefas.
- Arquivar tarefas.
- Obter contexto temporal (data e hora atual).

## Tecnologias

- Python
- Google ADK
- Gemini
- Trello API
- Py-Trello
- python-dotenv

## Execução

1. Instale as dependências:

   ```bash
   pip install -r requirements.txt
   ```

2. Configure as credenciais no arquivo `.env`, utilizando o `.env.exemplo` como referência.

3. Na pasta `agent04`, execute:

   ```bash
   adk web
   ```

4. Acesse `http://127.0.0.1:8000/dev-ui/` e selecione o agente `agenttaskmanager`.

## Autor

Projeto desenvolvido como parte dos estudos práticos de Agentes de Inteligência Artificial na DIO.s


## Créditos e origem

Projeto desenvolvido como parte de um desafio prático da
[Digital Innovation One (DIO)](https://www.dio.me/).

O desenvolvimento partiu do repositório-base disponibilizado pela DIO:
https://github.com/digitalinnovationone/agent-carbon-footprint

Foram realizadas adaptações e implementações próprias, incluindo
as funcionalidades de gerenciamento de tarefas integradas ao Trello.