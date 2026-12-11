# Backlog

Sistema testado: [ticket-system](https://github.com/anthonnypatrocinio/ticket-system).
Cada item é marcado aqui quando termina. Um PR por marco; os commits citam o item (ex.: `B2: casos do Postman`).

## Marco B: testes automatizados

- [x] **B1** Estrutura do repositório
- [x] **B2** Coleção Postman com 5 requisições (`/health`, criar, listar, detalhe, entrada inválida)
- [x] **B3** Rodar a coleção com newman e gerar relatório JUnit XML
- [ ] **B4** Teste de tela com Selenium e pytest (headless) — *se couber no prazo*
- [x] **B5** Pipeline de testes no GitHub Actions
- [ ] **B6** Análise de falhas com LLM — *Marco E*
- [x] **B7** README com casos de teste e "como usei IA"

## Marco E: depois do prazo

- [ ] Validação de entrada no `ticket-system` (hoje uma entrada inválida devolve 500, o ideal é 400)
- [ ] Teste de carga simples
- [ ] Relatório HTML dos testes
