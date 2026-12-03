# Banco de Dados do JEMP

Esta página descreve a implementação da branch [develop, revisão dea6ca9](https://github.com/jerfersonfs/jemp/tree/dea6ca994ce1263b495b70fc2f45bccc18d7a99e), conferida em 03/12/2026. A exportação do MySQL do Railway de 26/11/2026 contém **10 views, 2 procedures, 1 function e 2 triggers**. A presença de um objeto no backup e o uso dele por uma tela são verificações distintas.

## Modelo de dados

O Laravel consulta o MySQL por Eloquent e Query Builder. As páginas Blade recebem dados dos controladores. As views SQL concentram consultas de leitura, e as operações de cadastro e movimentação gravam nas tabelas.

| Tabela | Papel e relacionamentos |
| --- | --- |
| `users` | Autenticação e identificação do usuário responsável por uma movimentação ou solicitação de armazém. |
| `products` | Catálogo. `product_id` é a chave interna e `sku` é o código comercial único, informado no cadastro como texto para preservar zeros iniciais. |
| `warehouses` | Armazéns, situação, autor da solicitação e justificativas. Os armazéns ativos estão disponíveis nas operações de estoque. |
| `inventory` | Saldo teórico por **produto, armazém e condição**. A combinação é a chave primária. |
| `stock_movements` | Histórico identificado por `sm_id`. Vincula produto, condição, autor, origem/destino e, quando fiscal, a nota. |
| `customers` | Cadastro vinculado às notas pelo identificador interno. O documento também identifica o destinatário do XML. |
| `invoices` e `invoice_items` | Cabeçalho fiscal, valor da venda e itens vinculados a produtos. A importação usa chave de acesso única e identidade por emitente, número e série. |
| `payments` | Registro financeiro vinculado à nota. Guarda prazo, vencimento, número de parcelas, forma e data de recebimento. A situação decorre do vencimento, do recebimento e do cancelamento da nota. |
| `company_settings` e `stock_condition_settings` | Limite de estoque baixo e condições de produto habilitadas para venda. |
| `product_xml_mappings` | Vínculo persistido entre documento do emitente, código externo e produto. A correspondência exigida pelo importador atual é `cProd` do XML igual ao SKU do catálogo. |

O parcelamento exibe a divisão do valor total. O registro de recebimento é feito para a venda como um todo, com um registro em `payments` por nota.

## Views e consumo na aplicação

| View | O que entrega | Uso em `develop` |
| --- | --- | --- |
| `vw_estoque` | Produto, armazém, condição e saldo em cada posição. | Base de `vw_estoque_atual`. |
| `vw_estoque_atual` | Estoque com unidade e classificação `Normal`, `Estoque baixo`, `Zerado` ou `Fora de venda`. | Detalhes de **Produtos** e abas **Visão Geral** e **Estoque** em **Relatórios**. |
| `vw_estoque_baixo` | Posições zeradas ou abaixo/iguais ao limite configurável, entre condições de venda. | **Home**, filtro de estoque baixo em **Produtos** e contagem da `vw_visao_geral`. |
| `vw_visao_geral` | Contagens de produtos, estoque e notas, além do total de movimentações no mês. | Indicadores de **Relatórios → Visão Geral**. |
| `vw_historico_movimentacoes` | Histórico com tipo, data, produto, condição, origem, destino, usuário e justificativa. | **Relatórios → Movimentações**. |
| `vw_movimentacoes` | Movimentações enriquecidas com o documento associado no formato número/série. | Complementa o histórico em **Relatórios → Movimentações** pelo `sm_id`. |
| `vw_auditoria` | Histórico de ações de estoque com responsável e descrição da operação. | **Relatórios → Auditoria**. |
| `vw_notas_fiscais` | Notas, clientes e pagamentos com situação calculada. | Consulta SQL disponível no banco e base de `vw_notas_vencidas`. A tela **Consulta NF-e** e a aba financeira de **Relatórios** consultam os modelos Eloquent. |
| `vw_notas_vencidas` | Subconjunto de notas com situação vencida. | Consulta SQL disponível no banco. O filtro de vencidas das telas usa a situação calculada pelos modelos. |
| `vw_vendas_por_produto_90_dias` | Quantidade vendida, receita bruta, saldo consolidado e data da última venda por produto. | Seção de vendas por produto em **Relatórios**. |

A **view complexa** `vw_vendas_por_produto_90_dias` agrega vendas por produto numa janela de 90 dias e soma o saldo atual em outra subconsulta. Com `LEFT JOIN` e `COALESCE`, preserva produtos sem vendas no período. Uma subconsulta calcula a última venda mesmo quando ela é anterior à janela. A receita é a soma de quantidade × preço unitário dos itens na janela.

Código: [Views de relatórios](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/migrations/2026_11_07_000000_create_reporting_views.php), [view de vendas em 90 dias](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/migrations/2026_10_25_194600_create_vw_vendas_por_produto_90_dias.php), [limite de estoque](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/migrations/2026_11_21_185034_use_company_settings_in_stock_reporting_views.php) e [condições de venda](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/alterations/2026_11_22_164231_apply_saleable_conditions_to_stock_view.php).

## Procedures e função armazenada

| Objeto | Parâmetros e comportamento | Onde é usado |
| --- | --- | --- |
| `sp_registrar_pagamento_nota` | Recebe ID da nota, prazo em dias, número de parcelas, meio e data do recebimento. Valida a nota, o prazo e o parcelamento, calcula emissão + prazo e insere em `payments`. | `SalePayment::record()` ao cadastrar uma nota manual ou confirmar um XML em **Consulta NF-e**. Registrar recebimento depois é outra operação, tratada por `SalePayment::receive()`. |
| `sp_relatorio_vendas_periodo` | Recebe data inicial e final, valida o intervalo e agrega por produto a quantidade de notas, unidades, receita bruta e estoque atual. | Disponível via `CALL` no banco e chamada por `SaleController::index()`. Esse método está associado à tela antiga de **Vendas**, hoje sem rota ativa. A tela atual de **Relatórios** usa a view de 90 dias. |
| `fn_total_item_nota` | Função determinística. Recebe quantidade e preço unitário, retorna o produto em decimal. | `InvoiceItem::totalExpression()` usa a função no MySQL/MariaDB quando soma os itens pelo banco. O recálculo grava o valor em `invoices.amount`. Home e consultas financeiras exibem o valor gravado. Na importação, o valor vem do XML e sua consistência é conferida pela soma dos itens. |

Código: [pagamentos e procedure de registro](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/alterations/2026_11_22_224703_separate_invoice_payments.php), [procedure por período](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/migrations/2026_10_25_194700_create_sp_relatorio_vendas_periodo.php), [função de total](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/migrations/2026_11_21_182519_create_invoice_item_total_function.php) e [serviço de pagamento](https://github.com/jerfersonfs/jemp/blob/dea6ca9/app/SalePayment.php).

## Triggers de movimentação

Os dois gatilhos atuam na inserção de uma linha em `stock_movements`.

1. **`trg_prepara_estoque_antes_movimento` (`BEFORE INSERT`)** confere quantidade, tipo, origem e destino. Bloqueia baixas sem saldo e cria, se necessário, a posição de inventário de destino com saldo inicial zero para satisfazer a chave estrangeira.
2. **`trg_atualiza_estoque_apos_movimento` (`AFTER INSERT`)** soma a quantidade no destino de uma entrada, subtrai da origem numa saída e faz as duas atualizações na transferência. Valida o limite do saldo de destino.

No MySQL, a aplicação centraliza o registro em `StockLedger::record()` e os gatilhos fazem a atualização do saldo. No SQLite dos testes, o serviço calcula o saldo em PHP. Ao confirmar XML, a nota, os itens, o pagamento e as saídas ficam na mesma transação. Se uma baixa falhar, o conjunto é revertido.

Exemplo: uma transferência de 4 unidades com saldo 10 na origem e 0 no destino termina com 6 e 4. O histórico registra uma transferência de 4 unidades para aquela condição.

Código: [migration dos gatilhos](https://github.com/jerfersonfs/jemp/blob/dea6ca9/database/alterations/2026_11_21_182508_create_stock_movement_inventory_triggers.php) e [serviço de movimentação](https://github.com/jerfersonfs/jemp/blob/dea6ca9/app/StockLedger.php).

## Interfaces conectadas

| Interface | Fluxo no banco |
| --- | --- |
| **Login** (`/login`) | Autenticação de usuários e sessão Laravel. As páginas operacionais usam o middleware de autenticação. |
| **Home** (`/`) | Indicadores de recebido, a receber e vencido a partir de `payments` e `invoices`, além de até cinco contas a receber e cinco posições críticas de estoque. |
| **Produtos** (`/produtos`) | Catálogo, código manual, consulta de saldo por armazém e condição e filtro de estoque baixo. |
| **Clientes** (`/clientes`) | Cadastro, edição e consulta. A exclusão é bloqueada quando há nota vinculada. |
| **Armazéns** (`/armazens`) | Consulta e solicitação de armazém com justificativa e usuário solicitante. O JEMP disponibiliza apenas armazéns ativos nas operações de estoque. |
| **Parametrização** (`/parametrizacao`) | Ajuste do limite de estoque baixo e das condições liberadas para venda. |
| **Entradas** (`/entradas`) e **Internas** (`/internas`) | Consulta de saldo e registro de entrada ou transferência. Os gatilhos atualizam as posições do inventário. |
| **Consulta NF-e** (`/consulta-nfe`) | Consulta de notas, itens e pagamento, cadastro manual, prévia/confirmação do XML e registro de recebimento. A confirmação do XML cria a saída fiscal. A antiga rota `/saidas` redireciona para esta tela. |
| **Relatórios** (`/relatorios`) | Destino das views operacionais. Exibe visão geral, notas fiscais, vendas por produto, estoque, movimentações e auditoria. |

Na importação, o CPF/CNPJ do destinatário deve bater com um cliente, o `cProd` com o SKU e a origem deve ter saldo na condição vendável selecionada. Código ausente bloqueia a confirmação. Descrição diferente gera aviso quando o código coincide. O sistema lê o XML de saída e registra a venda e a baixa de estoque. A importação local não emite NF-e nem consulta a SEFAZ.

Código: [rotas web](https://github.com/jerfersonfs/jemp/blob/dea6ca9/routes/web.php), [importador XML](https://github.com/jerfersonfs/jemp/blob/dea6ca9/app/InvoiceXmlImporter.php) e [controlador de Relatórios](https://github.com/jerfersonfs/jemp/blob/dea6ca9/app/Http/Controllers/ReportController.php).

## Demonstração para a entrega

1. Em **Parametrização**, confira o limite e as condições vendáveis. Veja a classificação em **Produtos** e os alertas na **Home**.
2. Em **Entradas** e **Internas**, use dados de teste para comparar o saldo de origem e destino antes e após uma transferência. Confira o responsável e a operação em **Relatórios → Auditoria**.
3. Em **Consulta NF-e**, abra a prévia de um XML de teste e confira o vínculo com cliente e produto. Após confirmar em uma base de teste, verifique a saída no relatório e a conta a receber na Home. Registre o recebimento e confira a mudança de situação.
4. Rode as consultas de leitura abaixo em uma base de teste para mostrar os objetos instalados e seus resultados.

```sql
SHOW FULL TABLES WHERE Table_type = 'VIEW';
SHOW PROCEDURE STATUS WHERE Db = DATABASE();
SHOW FUNCTION STATUS WHERE Db = DATABASE();
SHOW TRIGGERS WHERE `Table` = 'stock_movements';

SELECT product_id, sku, warehouse_id, product_condition, theoretical_balance
FROM vw_estoque_baixo;
SELECT fn_total_item_nota(15, 180.00) AS total_item;
CALL sp_relatorio_vendas_periodo('2026-11-01', '2026-11-30');
```

A função retorna `2700.00` no exemplo. Os resultados das views e da procedure dependem dos dados da base consultada. As migrations do projeto ficam em [database/migrations](https://github.com/jerfersonfs/jemp/tree/dea6ca9/database/migrations) e [database/alterations](https://github.com/jerfersonfs/jemp/tree/dea6ca9/database/alterations). O Laravel carrega as duas pastas. Para conferência em um ambiente configurado, use `php artisan migrate:status`.

Referência conceitual: [Recursos Avançados de Banco de Dados — Notion](https://app.notion.com/p/41ad3046d9aa80e0a2bad154ec5428ee). O inventário desta wiki usa o código publicado e o backup de 26/11 como evidência. O ambiente Railway em execução não foi consultado nesta revisão.
