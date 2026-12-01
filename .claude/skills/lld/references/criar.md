# Modo criar

## Abertura

Leia o molde inteiro e faça a busca de "Fontes". Numa rodada, pergunte o autor; confirme o HLD, os documentos de referência e os artefatos donos que a busca achou, um dono por tipo de fato, com o caminho futuro dos que ainda não existem; pergunte se as questões em aberto do HLD que travam o LLD seguem como "A definir", e onde gravar, sugerindo `docs/lld.md`. A abertura pode passar de quatro perguntas. Se o arquivo já existir, ofereça o modo revisão; nunca sobrescreva sem aviso.

## Fontes

Antes da abertura, procure o que ela vai confirmar: o HLD, os documentos de referência e os artefatos donos (seção "Artefatos donos" do `SKILL.md`); e leia o HLD. Do código, leia, conforme a entrevista avança, o que sustenta cada seção. Diga de onde veio cada sugestão ("do HLD", "tirado do código"); o código diz o que é, e não o porquê, que vem do usuário.

## A entrevista

Siga `.claude/skills/_comum/entrevista.md`. Para números e para a forma de um item planejado, aplique também a seção "Quanto detalhar" do `SKILL.md`.

Antes de fechar as Questões em aberto, confira se cada contêiner, integração externa e fluxo do HLD tem onde morar neste LLD; o que faltar vira pendência.

## Gravar

Antes de gravar, mostre numa rodada curta o que só apareceu na montagem (uma coluna que uma decisão exige; um diagrama, como lista; uma decisão incompleta). Na mesma rodada, mostre as decisões tomadas, uma por linha, marcadas "vira ADR" ou "fica no texto" pelos testes da seção "Decisões e ADRs" do `SKILL.md`, e espere a confirmação; os ADRs são gravados junto com o documento. Tire do documento os comentários e os placeholders do molde. Preencha o mapa "Onde mora cada fato" com os artefatos donos combinados. No modo criar, o status é "rascunho"; na revisão, ele se mantém. Grave, resuma (o caminho, as Questões em aberto, as listas "Para o HLD" e "Para outros documentos", as divergências entre o código e os artefatos donos) e diga onde ver os diagramas desenhados: numa pré-visualização que renderize Mermaid, como a do editor ou a do GitHub. Só dê o LLD por pronto quando o usuário disser.
