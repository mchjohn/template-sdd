# Modo criar

## Abertura

Leia o molde inteiro. Numa rodada, pergunte o autor; os documentos de referência que devem pesar no desenho (especificações, normas, guias) e o LLD, se já existir; e onde gravar, sugerindo `docs/hld.md`. Se o arquivo já existir, ofereça o modo revisão; nunca sobrescreva sem aviso.

## Fontes

Depois da abertura, leia os documentos que ela indicou, antes da primeira seção; do LLD, só as seções que tocam o tema da rodada. Diga de onde veio cada sugestão.

As fontes podem ser de qualquer tipo (brief, PRD, especificação, anotações, README de um sistema que já existe) e costumam misturar requisito com solução. Se trazem soluções (um mecanismo, uma tecnologia, uma peça do sistema), mostre-as numa rodada antes da primeira seção, uma por linha, com a origem, e pergunte se cada uma é imposta ou sugestão. A imposta vai para Restrições, com a origem; a sugestão vira uma decisão a discutir, com alternativas, em Decisões. Sem soluções nas fontes, essa rodada não existe.

## A entrevista

Siga `.claude/skills/_comum/entrevista.md`.

Antes de fechar as Questões em aberto, confira se cada objetivo de arquitetura e os requisitos de maior prioridade são atendidos por alguma decisão, contêiner, fluxo ou conceito transversal; o que faltar vira pendência.

## Gravar

Antes de gravar, mostre numa rodada curta o que só apareceu na montagem (um diagrama, como lista; uma consequência; uma decisão incompleta). Na mesma rodada, mostre as decisões tomadas, uma por linha, marcadas "vira ADR" ou "fica no texto" pelos testes da seção "Decisões e ADRs" do `SKILL.md`, e espere a confirmação; os ADRs são gravados junto com o documento. Tire do documento os comentários e os placeholders do molde. No modo criar, o status é "rascunho"; na revisão, ele se mantém. Grave, resuma (o caminho, as Questões em aberto, a lista "Para o LLD") e diga onde ver os diagramas desenhados: numa pré-visualização que renderize Mermaid, como a do editor ou a do GitHub. Só dê o HLD por pronto quando o usuário disser.
