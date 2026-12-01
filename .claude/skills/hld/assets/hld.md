# HLD — <Nome do produto>

AAAA-MM-DD · <Autor> · Status: rascunho · LLD: [<lld>](<caminho do LLD>)

## 1. Contexto e objetivos

<!--
Um parágrafo factual: que sistema é, para quem, em que fase. Depois, as
funcionalidades que mais pesam no desenho (estado, arquivos grandes, pagamento,
integração externa, concorrência), em uma ou duas frases cada.

Objetivos de arquitetura: poucos, em lista curta, sem número e sem mecanismo ("o
núcleo continua funcionando quando um serviço externo cai"). Cada um passa em dois
testes: alguém razoável poderia escolher o contrário, e alguma decisão do documento
existe por causa dele. Requisito copiado não é objetivo (vai na seção 3); o que veio
imposto é restrição (seção 2).

Para propor, procure nas fontes as forças do desenho (maiores riscos, núcleo do
produto, fases seguintes, restrições) e ofereça mais candidatos do que o documento
vai levar. Se as fontes não trazem, pergunte.

Não objetivos: o que alguém esperaria e foi deixado de fora de propósito
(multirregião, microsserviços).

Stakeholders (opcional): vale quando mais de um papel lê ou decide a arquitetura.
-->

**Objetivos de arquitetura**

-

**Não objetivos**

-

### Stakeholders (opcional)

| Papel | O que precisa da arquitetura | Onde encontra |
| --- | --- | --- |
|  |  |  |

## 2. Restrições

<!--
O que limita o desenho e não foi decidido aqui: nuvem ou região impostas, lei
(LGPD), tecnologias fixadas, equipe, prazo, orçamento. Restrição não é requisito de
qualidade ("dados no Brasil" é restrição; "99,5% de disponibilidade" é requisito).
Diga a origem de cada uma, para saber se dá para renegociar.
-->

| Tipo | Restrição | Origem |
| --- | --- | --- |
|  |  |  |

## 3. Requisitos de qualidade

<!--
Atributos de qualidade que moldam a arquitetura, em ordem de prioridade (a primeira
linha ganha num conflito). Cada um com critério conferível: número, prazo ou
cenário. Mecanismo ("TLS em trânsito") não é critério: vai para "Conceitos
transversais". Sem dado, escreva "A definir". Inclua as hipóteses de
dimensionamento, marcadas como hipótese quando não há dado real, e o que faria o
desenho ser revisto.
-->

| Prioridade | Atributo | Critério |
| --- | --- | --- |
| 1 |  |  |

## 4. Contexto do sistema

<!--
O sistema como uma caixa só, com as pessoas que o usam e os sistemas externos
(pagamento, e-mail, identidade). Sem tecnologia interna. `flowchart` com título,
legenda e setas rotuladas, seguido da tabela de integrações.
-->

| Sistema externo | Para que | Como | Quem inicia |
| --- | --- | --- | --- |
|  |  |  |  |

## 5. Arquitetura

<!--
Estratégia em uma ou duas frases: estilo (monólito modular, serviços), onde roda,
ideia central. Depois o diagrama de contêineres (unidades que rodam ou guardam
dados), cada um com a tecnologia e setas rotuladas com o que trafega e o protocolo.
Em seguida, a responsabilidade de cada contêiner. Se a API tem vários consumidores,
diga o estilo dela em um parágrafo (REST, versão, autenticação); o contrato é do
LLD. Módulos internos só por nome e responsabilidade, se ajudarem nos fluxos.
-->

| Contêiner | Responsabilidade | Tecnologia |
| --- | --- | --- |
|  |  |  |

## 6. Fluxos principais

<!--
De 3 a 7 fluxos que pesam no desenho: atravessam vários contêineres, mudam estado
de forma delicada ou dependem de integração externa. Um por subseção, em poucas
frases: quem começa, por onde passa, o que muda de estado, o que dispara de forma
assíncrona e o que acontece na falha principal. `sequenceDiagram` só quando não
cabe em 3 ou 4 frases. Status HTTP e campos são do LLD.
-->

### 6.1

## 7. Dados

<!--
Entidades principais, como se relacionam e onde cada tipo de dado mora (relacional,
objetos, cache). As regras que pesam no desenho: o que é apagado e quando, o que
conta para cota ou cobrança, o que exige consistência transacional. Sem colunas,
tipos nem índices (são do LLD).
-->

## 8. Conceitos transversais

<!--
Práticas que atravessam contêineres e fluxos, cada uma em poucas linhas: a regra e
o mecanismo, apontando para o LLD no detalhe. As quatro abaixo são o padrão;
acrescente outra só se pesar no desenho. A seção nunca é apagada.
-->

### Segurança e privacidade

### Observabilidade

### Erros, novas tentativas e idempotência

### Configuração e segredos

## 9. Implantação e ambientes

<!--
Ambientes (local, staging, produção) e o que cada um serve. Em produção: onde cada
contêiner roda, quantas instâncias, a rede, o que garante a disponibilidade. Em
staging: no que difere da produção e o que impede a divergência. No local: o que
substitui cada serviço de produção e o que o substituto não reproduz. A entrega do
código e das migrações, em poucas frases. Sem comandos, variáveis, versões nem
passo a passo (são do LLD ou do README).
-->

| Ambiente | Para que serve | Onde roda |
| --- | --- | --- |
|  |  |  |

## 10. Decisões

<!--
Índice dos ADRs do documento: número linkado, título e status. Um ADR responde a
uma pergunta só; alternativas que respondem a perguntas diferentes são duas
decisões.
-->

| ADR | Decisão | Status |
| --- | --- | --- |
|  |  |  |

## 11. Riscos e dívida técnica

<!--
Riscos técnicos e dívidas conhecidas, em ordem de prioridade, com impacto e
mitigação ou plano. Riscos de negócio não entram, mas o custo de infraestrutura que
o desenho causa entra. Uma questão em aberto que gera custo ou exposição também
entra, apontando para a questão.
-->

| Risco ou dívida | Impacto | Mitigação ou plano |
| --- | --- | --- |
|  |  |  |

## 12. Questões em aberto

<!--
Tudo que ficou "a definir", uma linha por pendência, com o que decidir ou pesquisar.
Só questões de arquitetura; as de implementação vão para o LLD. O HLD só vira
"aprovado" quando as que travam o LLD estiverem resolvidas.
-->

- [ ]
