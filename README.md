# Atividade comercial no Power BI

**Business Intelligence · Modelagem dimensional · Qualidade de dados**

Como comparar receita e metas comerciais quando as planilhas têm granularidades diferentes? Este estudo usa dados anonimizados de pedidos, usuários, produtos e metas. O repositório inclui o [relatório para Power BI Desktop](./Main.pbix) e as quatro planilhas de origem.

## Resultado verificável

| Verificação nas planilhas | Resultado |
| --- | ---: |
| Pedidos únicos, de 2 jan. a 10 nov. de 2024 | 1.660 |
| Linhas após um join direto de pedidos e itens pelo ID de produto | 2.691 |
| Registros de item / IDs de item distintos | 413 / 314 |
| Registros de item sem categoria | 5 |

O join ampliou a contagem de linhas em **62,1%**, com os mesmos 1.660 pedidos distintos. Isso cria risco de somar receita mais de uma vez. A auditoria encontrou 99 IDs de item repetidos e nenhum com mais de uma categoria preenchida distinta.

## Decisões e indicadores

- Manter a receita na granularidade do pedido e validar a consolidação dos itens por ID antes do relacionamento.
- Padronizar SP/São Paulo e RJ/Rio de Janeiro e identificar registros sem cidade.
- Validar unidade e vigência antes de calcular atingimento. A planilha tem uma meta mensal por usuário, sem coluna de competência.
- Indicadores de referência no Power BI incluem receita, total de pedidos, ticket médio e atingimento após a validação das metas.

## Arquivos

| Arquivo | Conteúdo |
| --- | --- |
| [Main.pbix](./Main.pbix) | Relatório Power BI Desktop |
| [PBI_orders.xlsx](./PBI_orders.xlsx) | Pedidos, receita, produto, usuário e data |
| [PBI_users.xlsx](./PBI_users.xlsx) | Usuários, cidades e categorias |
| [PBI_items.xlsx](./data/PBI_items.xlsx) | Itens e categorias |
| [PBI_targets.xlsx](./PBI_targets.xlsx) | Metas, usuário, cidade e categoria |

## Reproduzir a auditoria em SQL

Importe as planilhas de pedidos e itens em SQLite como `orders` e `items`, mantendo os nomes das colunas e representando categorias vazias por `NULL`.

```sql
SELECT COUNT(*) AS linhas_origem, COUNT(DISTINCT order_id) AS pedidos_unicos
FROM orders;

SELECT COUNT(*) AS registros, COUNT(DISTINCT item_id) AS ids_distintos,
       COUNT(*) - COUNT(category) AS categorias_vazias
FROM items;

SELECT COUNT(*) AS linhas_apos_join, COUNT(DISTINCT o.order_id) AS pedidos_unicos
FROM orders AS o
LEFT JOIN items AS i ON o.product_id = i.item_id;

SELECT item_id
FROM items
GROUP BY item_id
HAVING COUNT(DISTINCT category) > 1;
```

Para reconstruir no Power BI Desktop, importe as quatro planilhas pelo Power Query, confira tipos e chaves, valide os relacionamentos e só então adicione as medidas DAX. Os identificadores foram remapeados e o nome da organização foi removido. Consulte a [licença do código](./LICENSE) e os termos da fonte antes de reutilizar os dados.

[Portfólio de João Victor Oliveira](https://github.com/jvoliveirafinancasdados)
