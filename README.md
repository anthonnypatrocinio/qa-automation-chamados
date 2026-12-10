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

1. Suba o sistema testado: **TODO** (qual comando, em qual pasta?)
2. Rode a coleção da API: **TODO** (preencha depois do B3)

## Casos de teste

| ID | O que verifica | Passos | Resultado esperado |
| --- | --- | --- | --- |
| API-01 | **TODO** | **TODO** | **TODO** |

## Achados

Problemas reais encontrados pelos testes no `ticket-system`:

POST /novoticket com corpo vazio devolve 500; o esperado seria 400 com mensagem de validação.

Os testes dependem do estado do banco. O teste "pelo menos um ticket" só passa porque a requisição anterior cria um. O teste "1 mensagem" assume que o ticket mais novo. Isso funciona no CI com banco limpo, mas é frágil se duas execuções rodarem juntas.

A API devolve texto puro no POST /novoticket, sem o id do ticket criado. Por isso a coleção precisa do /tickets[0]. O ideal é a API devolver o id.

## Como usei IA

Utilizando o Claude code, a IA gerou a estrutura inicial do projeto, backlog e README com lacunas á serem preenchidas.
Elaborei as requisições, testes e enviroment no postman e exportei para o projeto, executei os testes, IA analisou e sugeriu correções.
Os o workflow de testes da api para o github foi criado completo mas com lacunas pela IA e preenchido por mim, o que ajuda na fixação de aprendizado e economiza tempo de código escrito á mão.
