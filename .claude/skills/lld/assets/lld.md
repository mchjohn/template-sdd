# LLD — <Nome do produto>

AAAA-MM-DD · <Autor> · Status: rascunho · HLD: [<hld>](<caminho do HLD>)

**Onde mora cada fato**

<!--
Mapa dos donos, para o leitor saber onde procurar. Uma linha por tipo de fato com
dono fora deste documento: contrato da API, schema do banco, schema das variáveis,
comandos e práticas, linguagem visual, glossário, arquitetura (HLD), ADRs
(`docs/adr/`), escopo (documento de produto). Dono que não vai existir não entra; se
o tema importa, uma linha diz quem o cobre. Dono que ainda não existe entra com o
caminho futuro e "(planejado)".
-->

| Fato | Dono |
| --- | --- |
|  |  |

## 1. Estrutura do código

<!--
Repositório único ou vários, projetos com implantação própria, pacotes
compartilhados. Árvore de pastas curta, até o nível que diz a responsabilidade de
cada uma; o que ainda não existe leva `planejada`.

Depois, a tabela das bibliotecas e frameworks que pesam no código, pelo papel. A
versão só entra quando é decisão. "Por quê": o motivo numa linha, o ADR (quando
passou nos testes) ou a seção do HLD (quando a escolha é de lá).
-->

| Papel | Escolha | Por quê |
| --- | --- | --- |
|  |  |  |

## 2. Componentes e dependências

<!--
Os tipos de peça do código (controller, service, repository, integração, tarefa) e o
que cada um pode chamar. Dependências permitidas num `flowchart` com título,
legenda e setas rotuladas: sem seta, não é permitido. Diga o que impede ciclos e o
que uma peça nunca importa.

Cada interface de integração externa é uma caixa-preta: tabela das operações, com o
que recebe, devolve e garante, sem assinatura de código. Módulos de domínio entram
pelo nome e responsabilidade, com a Situação.
-->

## 3. Conceitos transversais de implementação

<!--
Mecanismos que se repetem, escritos uma vez aqui; as outras seções apontam para eles.
A regra de alto nível é do HLD; aqui fica como é feita. Cada subseção em poucas
linhas. Acrescente outra só se pesar no código. A seção nunca é apagada.

- Segurança: onde e como a permissão é conferida, origem do IP, CORS, limite de
  tentativas, o que é segredo.
- Concorrência e idempotência: locks, atualização condicional, inserção que tolera
  conflito, repetição sem efeito duplicado.
- Transações: o que é atômico e onde começa.
- Erros: formato, catálogo de códigos e quem traduz exceção em resposta.
- Logs: o que vai, com que nível e o que nunca vai.
- Configuração: como o código lê e o que acontece quando falta uma variável.
-->

### Segurança

### Concorrência e idempotência

### Transações

### Erros

### Logs

### Configuração

## 4. Dados

<!--
Convenções de todas as tabelas (nomes, tipo de id, datas, exclusão) e um `erDiagram`
só com entidades e relações. Tabela que existe aponta para o schema, sem colunas. A
forma completa (Coluna | Tipo | Observação) só entra para tabela `planejada` com
base, até o schema recebê-la; sem base, a tabela entra pelo nome, com Situação
`a detalhar`. Regras que o schema não mostra ficam em "Estados e regras" ou
"Conceitos transversais"; aqui, só o ponteiro.
-->

## 5. Interfaces

<!--
O contrato que o sistema oferece (API HTTP, eventos, fila). Primeiro, as convenções
de todas as rotas: prefixo e versão, autenticação, paginação, formato do erro (ou
ponteiro para "Conceitos transversais"), nomes de campos. Depois, o índice das rotas
por domínio, uma subseção cada.

Rota `existe`: a forma está no snapshot do contrato; aqui ficam método, caminho,
Situação e o comportamento que o snapshot não diz. Rota `planejada` com base traz a
forma completa (colunas Entrada, Saída e status, Erros) até o snapshot recebê-la;
sem base, fica `a detalhar`, só com o comportamento. Mudança planejada numa rota que
existe: linha "Alteração `planejada`" só com a forma da mudança.
-->

| Método e caminho | Situação | Comportamento |
| --- | --- | --- |
|  |  |  |

## 6. Estados e regras

<!--
Uma subseção por entidade com estado ou regra que cruza várias rotas. Em cada:
- `stateDiagram-v2` quando há mais de dois estados, com o evento em cada transição;
- regras, uma por item, com condição, resultado, caso de borda e o porquê quando
  não for óbvio;
- o algoritmo, se não for óbvio, em prosa ou pseudocódigo curto.
Status HTTP e erros citam o catálogo; valores citam a tabela de "Valores e
configuração" pelo nome.
-->

### 6.1

## 7. Processos de segundo plano

<!--
Tarefas fora de uma requisição (fila, rotina, worker): uma linha por tarefa, com o
disparo, o que faz, como é idempotente e o que acontece na falha.
-->

| Tarefa | Disparo | O que faz | Na falha | Situação |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 8. Cliente (opcional)

<!--
Vale quando há interface (web, app). Comportamento, e não aparência: mapa de rotas e
telas, sessão no cliente (onde fica, como renova, o que protege cada rota), fluxos
com regra própria (envio de arquivo, retomada, espera entre tentativas) e a reação a
cada erro da API. Cores, componentes e textos são do design system.
-->

| Rota | Acesso | Lê | Ações | Situação |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |

## 9. Valores e configuração

<!--
Tabela dona dos valores de regra: limites, prazos, tamanhos, intervalos. Cada um com
nome, valor, onde vale e se é constante ou variável de ambiente (qual). As outras
seções citam pelo nome. Se vem de variável com padrão no schema, o valor de
produção é decidido aqui e o padrão tem de ser igual.

Valor de regra é um número que o sistema escolhe e poderia mudar sem redesenho.
Limite imposto por fornecedor, prazo fixado por lei e número de exemplo ficam na
regra que os usa, com a fonte.

Depois, as variáveis de ambiente: nome, projeto, significado, origem em produção.
Tipo, obrigatoriedade e padrão são do schema das variáveis: aponte para ele. Variável
que nenhum schema confere tem o LLD como dono (padrão e obrigatoriedade no
"Significado"), e a falta do schema vira linha em "Questões em aberto".
-->

**Valores de regra**

| Nome | Valor | Onde vale | Constante ou variável |
| --- | --- | --- | --- |
|  |  |  |  |

**Variáveis de ambiente**

| Variável | Projeto | Significado | Origem em produção |
| --- | --- | --- | --- |
|  |  |  |  |

## 10. Ambiente de desenvolvimento (opcional)

<!--
Vale quando o ambiente local muda o código ou os testes (serviço emulado que se
comporta diferente, endereço que muda dentro e fora do contêiner, banco de testes
separado). Diga o que muda no código e como os testes cobrem a diferença. A lista de
substitutos é do HLD (implantação); comandos são do README.
-->

## 11. Decisões

<!--
Índice dos ADRs de implementação: número linkado, título e status. Viram ADR as
escolhas que passam nos testes (biblioteca difícil de trocar, mecanismo de
concorrência, formato, modo de testar); detalhe sem alternativa séria fica na seção
dele. Um ADR responde a uma pergunta só. Decisão que muda o desenho é do HLD: aqui,
só o ponteiro.
-->

| ADR | Decisão | Status |
| --- | --- | --- |
|  |  |  |

## 12. Questões em aberto

<!--
Tudo que ficou "a definir", uma linha por pendência; decisões com porquê ou
consequência a definir entram numa linha só, com os números. Só questões de
implementação; as de arquitetura vão para o HLD, as de escopo para o documento de
produto. Numa revisão, questão de outro documento que ele ainda não tem fica aqui,
marcada "(para o <destino>)".
-->

- [ ]
