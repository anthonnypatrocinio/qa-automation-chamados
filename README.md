# qa-automation-chamados

Testes automatizados do [ticket-system](https://github.com/anthonnypatrocinio/ticket-system), um sistema de chamados de TI. O repositório testa a aplicação por fora, como um QA faria: pela **API** (Postman e newman) e, em seguida, pela **tela** (Selenium), tudo rodando num pipeline.

> Projeto de estudo (dezembro de 2026). O andamento está no [BACKLOG.md](BACKLOG.md).

## Estrutura

```text
qa-automation-chamados/
├── api-tests/     # coleção do Postman, environment e relatórios da API
├── ui-tests/      # testes de tela (Selenium e pytest)
├── BACKLOG.md     # marcos e itens
└── README.md
```

## Como rodar

**Pré-requisitos:** Docker Desktop, Node.js e o `ticket-system` clonado.

1. Na pasta do `ticket-system`, copie `.env.example` para `.env` e suba o sistema:
   `docker compose up -d --build`
2. Na raiz deste repositório, rode a coleção:
   `npx newman run api-tests/collection.json -e api-tests/local.environment.json -r cli,junit --reporter-junit-export results/newman.xml`

## Casos de teste

| ID     | O que verifica                                | Passos                                 | Resultado esperado                                  |
| --- | --- | --- | --- |
| API-01 | Se a API está no ar                           | GET /health                            | Status 200 e mensagem "ok"                          |
| API-02 | Se a rota /novoticket recebe requisições POST | POST /novoticket                       | Status 201                                          |
| API-03 | Se a rota /novoticket retorna status 500      | POST /novoticket c/ sem campo assunto  | Status 500                                          |
| API-04 | O status da rota /tickets                     | GET /tickets                           | Status 200, array, tickets >= 1, guarda o ticketID  |
| API-05 | Campos e status da respostas de /ticket/:id   | GET /ticket/:id                        | Status 200, mensagens = 1, campos obrigatórios      |

## Achados

Problemas reais encontrados pelos testes no `ticket-system`:

POST /novoticket sem o campo assunto devolve 500; o esperado seria 400 com mensagem de validação.

Os testes dependem do estado do banco. O teste "pelo menos um ticket" só passa porque a requisição anterior cria um. O teste "1 mensagem" assume que o ticket mais novo tinha apenas uma mensagem. Isso funciona no CI com banco limpo, mas é frágil se duas execuções rodarem juntas.

A API devolve texto puro no POST /novoticket, sem o id do ticket criado. Por isso a coleção precisa do /tickets[0]. O ideal é a API devolver o id.

## Como usei IA

Utilizando o Claude code, a IA gerou a estrutura inicial do projeto, backlog e README com lacunas a serem preenchidas.
Elaborei as requisições, testes e environment no postman e exportei para o projeto, executei os testes, IA analisou e sugeriu correções.
O workflow de testes da api para o github foi criado completo mas com lacunas pela IA e preenchido por mim, o que ajuda na fixação de aprendizado e economiza tempo de código escrito à mão.
