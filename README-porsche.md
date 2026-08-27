# Dashboard de Vendas — Concessionária Porsche

Desafio de projeto da trilha de Excel da **DIO**. A base traz 100 vendas de veículos com os campos crus ao lado dos já sanitizados — o trabalho foi transformar isso em um painel que responde tanto pelo comercial quanto pela operação.

![Preview do dashboard](preview-porsche.png)

## Base de dados

100 vendas, 40 modelos, 33 estados americanos. Cada registro traz data, cliente, modelo, ano do modelo, preço, quilometragem, forma de pagamento, cidade/estado, vendedor e status de entrega — cada um em duas versões, a original e a sanitizada.

## Estrutura da pasta de trabalho

| Aba | Conteúdo |
|---|---|
| **Bases** | Dados originais, com as colunas sanitizadas destacadas |
| **Tratamento** | Parâmetros da limpeza: correção de datas, de-para de vendedores e status, faixas de preço e de quilometragem. Células azuis são entrada manual |
| **Base Tratada** | As 100 linhas reconstruídas 100% por fórmula a partir de Bases + Tratamento |
| **Cálculos** | 11 blocos de apoio, além das tabelas auxiliares de ranking |
| **Dashboard** | 6 KPIs e 8 gráficos, divididos em Desempenho Comercial e Operação e Entregas |

Nenhum número foi digitado no painel. Mudando um parâmetro na aba Tratamento — uma faixa de preço, um agrupamento de status — a base tratada, os cálculos e o dashboard se ajustam sozinhos.

## Decisões de tratamento

**Datas.** 24 registros vinham como `INVALID`, todos dias inexistentes (30 de fevereiro, 31 de abril, dia 40). Três eram apenas ano/dia/mês invertido (`2024/15/07`, `2025/18/11`, `2027/15/04`) e foram recuperados na tabela de correção. Os outros 21 ficaram sem data: saem da linha do tempo, mas continuam nos totais de receita. O painel mostra essa perda como KPI — 79% da base tem data utilizável.

**Vendedores.** Era o único campo não sanitizado: 100 vendas com 70 grafias diferentes (`kevin`, `LISA ray`, `AMANDA scott`). Aplicamos Title Case por fórmula e agrupamos os três registros que traziam só o primeiro nome e tinham um único nome completo compatível na base. `Natalie` não tinha correspondência e ficou como está. Resultado: 67 vendedores.

**Status de entrega.** Os 10 status sanitizados (`Pending`, `Pending Approval`, `Pending Review`, `Awaiting Review`…) foram reunidos em 5 situações de acompanhamento: Entregue, Em trânsito, Aguardando retirada, Pendente e Cancelada.

**Conversões.** Preço e quilometragem vinham como texto; a conversão para número é feita por fórmula que não depende da configuração regional do Excel. O nome do cliente teve hífen trocado por espaço e Title Case aplicado. A família do modelo (911, 718, Macan, Cayenne, Taycan, Panamera) é extraída da primeira palavra.

## Principais achados

- **O 911 é a linha que sustenta a loja.** São 23 das 100 unidades, mas **33% de toda a receita** (US$ 4,27 milhões), com ticket médio de US$ 185.770 — mais que o dobro da média geral. Os três modelos mais rentáveis da base são todos 911.
- **O Macan é o oposto:** 17 unidades vendidas, terceiro maior volume, e apenas 10% da receita. Ticket médio de US$ 78.726, o menor entre as famílias.
- **Mais da metade da receita ainda não foi entregue.** Só 41% dos pedidos estão como entregues; **US$ 7,12 milhões seguem em aberto** entre pendentes, em trânsito e aguardando retirada. Outros US$ 625 mil foram cancelados.
- **Seminovo não é sinônimo de barato.** Carros com até 5 mil milhas têm ticket médio de US$ 181.914 — acima até dos zero km (US$ 129.375). Quem compra seminovo aqui está comprando modelo mais caro, não modelo mais barato.
- **Texas e Califórnia respondem por 31% da receita** (US$ 4 milhões dos US$ 12,8 milhões), sozinhos entre 33 estados.
- **Wire transfer domina o alto valor:** 26 pedidos e US$ 3,98 milhões, com ticket médio de US$ 153 mil. Pagamento em cripto aparece pouco (6 pedidos), mas com o maior ticket médio da base: US$ 180.500.
- **Ranking de vendedor tem pouca massa:** 67 vendedores para 100 vendas, média de 1,5 venda cada. O Top 5 está no painel, mas com esse volume ele diz mais sobre o carro vendido do que sobre o vendedor.

## Observações sobre a base

As datas vão de março de 2024 a outubro de 2027, ou seja, boa parte está no futuro — é uma base sintética de exercício. A linha do tempo por trimestre foi mantida como está, sem separar realizado de previsto.

## Como reproduzir

Substitua as linhas da aba **Bases** mantendo os mesmos cabeçalhos. As fórmulas cobrem as linhas 2 a 101; para uma base maior, estenda esse intervalo na aba Base Tratada e nas tabelas da aba Cálculos.
