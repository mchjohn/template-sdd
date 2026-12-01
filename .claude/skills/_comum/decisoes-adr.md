# Decisões e ADRs (comum a `hld` e `lld`)

Uma decisão vira ADR só quando passa nos três testes:

1. Difícil de reverter: mudar de ideia depois custa caro.
2. Alguém sem o contexto perguntaria por quê, ou proporia o contrário.
3. Houve uma escolha real: alternativas sérias, e um motivo para a escolhida.

A que não passa fica só no texto da seção em que se aplica. O ADR fica em `docs/adr/NNNN-slug.md` (crie a pasta se não existir), a partir do molde `.claude/skills/_comum/adr.md`. A numeração é uma só para o HLD e o LLD: o próximo número é o maior da pasta mais um. A seção Decisões do documento é o índice dos ADRs dele. Uma decisão trocada não se edita: o ADR antigo passa a `status: substituída por NNNN`, e o novo entra com número novo. Um porquê ou um custo que falta fica "a definir" no ADR, com a pendência em Questões em aberto.
