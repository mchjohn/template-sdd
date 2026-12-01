# Na conversa (comum a `hld` e `lld`)

Vale em todos os modos e também fora deles, quando o usuário pergunta sobre o documento. O terminal quebra tabelas largas e mostra o Mermaid como código, então a forma do arquivo fica no arquivo, e a conversa usa o que se lê no terminal:

- Alternativas nunca vão em tabela. Cada uma é um item de lista: a letra e o nome numa linha, "Prós:" e "Contras:" nas linhas de baixo.
- Uma tabela só aparece para o conteúdo que vai para o documento, e só se couber na largura do terminal (poucas colunas, células curtas). Se não couber, cada linha dela vira um item de lista ("1. API: monólito modular · descartada: vários serviços").
- Diagramas não vão como código Mermaid: viram lista, uma seta, transição ou relação por linha, com o rótulo ("Usuário → API: pedido de login"; "pendente → pago: pagamento confirmado"). O Mermaid é montado da lista confirmada e só vai para o arquivo. Numa mudança, mostre só as linhas que mudam, com o antes e o depois.
