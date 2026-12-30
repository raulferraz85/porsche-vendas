# Porsche | Vendas nos Estados Unidos

**[Abrir a dashboard no GitHub Pages](https://raulferraz85.github.io/porsche-vendas/)** · Desafio DIO · Raul Ferraz

A família 911 representa 34,2% do valor vendido na base didática. Das 93 vendas não canceladas, 41 têm entrega confirmada. O painel permite comparar esses resultados por família, modelo, estado, ano do modelo e pagamento.

![Visão geral com os 100 registros e sete cancelamentos](painel.png)

## Três perguntas de negócio

| Pergunta | Por que importa | Como ler |
| --- | --- | --- |
| Qual família gera mais receita? | Ajuda a identificar a concentração do valor vendido entre linhas de veículos. | As barras somam os preços em USD. O filtro de modelo permite investigar uma versão específica. |
| Como os clientes pagam? | Mostra quais formas de pagamento concentram mais pedidos e merecem atenção operacional. | Cada venda conta uma vez. A transferência wire lidera com 26 pedidos. |
| Quanto já foi entregue? | Distingue pedidos concluídos dos que ainda exigem acompanhamento. | O gráfico divide as vendas em 41 entregues, 19 enviadas ou em transporte e 33 com outras pendências. |

## Teste com a família 911

Selecione **911** em **Família**. A lista de modelos passa a mostrar somente versões dessa linha. Abra **Detalhes dos registros** para conferir as linhas e use **Limpar filtros** para voltar à visão inicial.

| Indicador | Todas as famílias | 911 |
| --- | ---: | ---: |
| Registros | 100 | 23 |
| Cancelamentos | 7 | 1 |
| Vendas | 93 | 22 |
| Valor vendido | US$ 12.202.550,50 | US$ 4.168.100,00 |
| Ticket médio | US$ 131.210,22 | US$ 189.459,09 |
| Entregas confirmadas | 44,1% | 50% |

![Filtro da família 911 aplicado no navegador](911.png)

## Preparação dos dados

A [planilha sanitizada da DIO](https://hermes.dio.me/files/assets/8683bed0-cc33-4e06-bca9-04db9c31f9e2.xlsx) contém 100 registros. O HTML inclui apenas os valores das colunas PorscheModelSanitized, ModelYearSanitized, SalesPriceSanitized, PayMethodSanitized, StateSanitized e DeliveryStatusSanitized, nessa ordem. Os nomes dos clientes, vendedores e identificadores ficaram fora do projeto.

1. Converter ano do modelo e preço em números. Somar os preços em centavos para evitar erros de arredondamento.
2. Agrupar as 40 versões pelo primeiro termo do modelo, formando as famílias 718, 911, Cayenne, Macan, Panamera e Taycan.
3. Preservar os registros com data inválida. Há 24 entradas INVALID na data de venda, por isso o ano filtra o veículo e não indica quando a venda ocorreu.
4. Contabilizar Cancelled separadamente. O valor vendido soma os demais pedidos, inclusive os pendentes, e não mede dinheiro recebido. O ticket médio divide essa soma pela quantidade de vendas não canceladas.
5. Contar Delivered como entrega confirmada. Agrupar Shipped e In Transit em transporte e os demais estados não cancelados em pendências.

## Processo e prompt

Usei o agente Codex no ChatGPT para analisar a planilha, escrever o HTML e testar a interface no Chromium. O fluxo foi direto, sem Canvas e sem uma skill personalizada. A [referência da DIO](https://digitalinnovationone.github.io/dashboard_porsche_sales/) orientou a escolha de perguntas ligadas a decisões comerciais.

O ponto de partida foi o enunciado do desafio, incluindo este trecho do prompt original:

> Uma dashboard em HTML, arquivo único, que responda perguntas de negócio sobre as vendas e fique no ar com link próprio.

Após a leitura da base, o escopo passou a distinguir o ano do veículo da data da venda, separar cancelamentos e agrupar modelos por família. A versão reproduzível do pedido abaixo reúne essas decisões. Ela sintetiza o processo, sem simular uma segunda conversa.

> Crie um index.html responsivo em português com os 100 registros sanitizados da Porsche, sem dados pessoais ou dependências externas. Mostre valor vendido em USD, vendas, ticket médio e cancelamentos. Exclua cancelamentos dos demais indicadores e gráficos. Compare receita por família, frequência dos pagamentos e proporção de entregas confirmadas. Combine filtros de família, modelo, estado, ano do modelo e pagamento. Inclua detalhes, opção de limpar filtros e aviso para seleções vazias. Use grafite, vermelho e branco, tipografia Arial e uma silhueta esportiva em SVG.

## Execução e publicação

Baixe [index.html](index.html) e abra no navegador. HTML, CSS, JavaScript, SVG e dados ficam no mesmo arquivo. As capturas servem apenas à documentação.

Para reproduzir a publicação, coloque o arquivo na raiz da branch main. Em **Settings → Pages**, selecione **Deploy from a branch**, escolha **main** e **/(root)** e salve.
