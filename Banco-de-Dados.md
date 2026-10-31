# Banco de Dados

## 1. Visão geral

O banco de dados do **Palleteiros** utiliza MySQL para armazenar e organizar as informações relacionadas ao controle de estoque, produtos, barracões, movimentações, usuários, clientes e notas fiscais.

A estrutura foi pensada para centralizar as informações do negócio, permitindo acompanhar entradas, saídas, transferências de produtos e o controle financeiro das notas fiscais.

Além das tabelas responsáveis pelo armazenamento dos dados, o projeto utiliza consultas SQL e Views para facilitar a recuperação e apresentação das informações.

## 2. Estrutura das tabelas

As principais tabelas consideradas na estrutura do banco são:

| Tabela | Responsabilidade |
|---|---|
| `users` | Armazenar os usuários responsáveis pelas operações. |
| `warehouses` | Cadastrar e identificar os barracões. |
| `products` | Armazenar os produtos comercializados. |
| `inventory` | Registrar os saldos dos produtos em cada barracão. |
| `stock_movements` | Registrar entradas, saídas e transferências. |
| `customers` | Armazenar os dados dos clientes. |
| `invoices` | Registrar notas fiscais e informações de pagamento. |
| `invoice_items` | Relacionar os produtos e quantidades pertencentes às notas fiscais. |

As tabelas representam os dados persistentes do sistema. As Views são utilizadas para organizar consultas sobre essas informações, sem substituir as tabelas originais.

## 3. Consultas SQL

As consultas SQL são utilizadas principalmente para recuperar informações que envolvem mais de uma tabela.

No sistema, existem situações em que é necessário relacionar produtos, estoques e barracões, ou notas fiscais e clientes.

Para isso, são utilizados comandos como:

- `SELECT`: consultar informações.
- `WHERE`: filtrar registros.
- `INNER JOIN`: relacionar registros que possuem correspondência nas tabelas.
- `LEFT JOIN`: manter os registros da tabela principal mesmo quando não existe correspondência na tabela relacionada.
- `ORDER BY`: organizar os resultados.
- `GROUP BY`: agrupar informações.
- Funções de agregação: realizar cálculos e consolidações.

## 4. Views no MySQL

Uma View é uma tabela virtual criada a partir de uma consulta SQL. Ela armazena a definição de um `SELECT`, e não uma cópia independente dos dados das tabelas originais.

No Palleteiros, as Views podem ser utilizadas para simplificar consultas recorrentes, principalmente aquelas que possuem vários relacionamentos entre tabelas.

O projeto adota o prefixo `vw_` para identificar as Views.

### 4.1. View de estoque completo

**Nome:** `vw_estoque`

Responsável por reunir informações dos produtos, seus respectivos barracões, condições e saldos disponíveis.

```sql
CREATE VIEW vw_estoque AS
SELECT
    w.warehouse_id,
    w.warehouse_name AS barracao,
    p.product_id,
    p.product_name AS produto,
    p.category AS categoria,
    p.material,
    i.product_condition AS condicao,
    i.theoretical_balance AS saldo
FROM inventory i
INNER JOIN warehouses w
    ON w.warehouse_id = i.warehouse_id
INNER JOIN products p
    ON p.product_id = i.product_id;

4.2. View de estoque baixo
Nome: vw_estoque_baixo

Permite identificar produtos que possuem saldo menor ou igual a 20 unidades.

CREATE VIEW vw_estoque_baixo AS
SELECT
    w.warehouse_name AS barracao,
    p.product_name AS produto,
    i.product_condition AS condicao,
    i.theoretical_balance AS saldo
FROM inventory i
INNER JOIN warehouses w
    ON w.warehouse_id = i.warehouse_id
INNER JOIN products p
    ON p.product_id = i.product_id
WHERE i.theoretical_balance <= 20;

Aplicação no sistema:
- Identificar produtos com estoque crítico.
- Destacar produtos com saldo reduzido.
- Auxiliar no acompanhamento do estoque.
O limite de 20 unidades é um exemplo de critério e pode ser ajustado conforme a necessidade do negócio.
4.3. View de histórico de movimentações
Nome: vw_historico_movimentacoes

Reúne informações das movimentações, produtos, usuários e barracões de origem e destino.

CREATE VIEW vw_historico_movimentacoes AS
SELECT
    sm.sm_id AS movimentacao,
    sm.movement_date AS data,
    sm.movement_type AS tipo,
    p.product_name AS produto,
    sm.product_condition AS condicao,
    sm.quantity AS quantidade,
    wo.warehouse_name AS origem,
    wd.warehouse_name AS destino,
    u.username AS usuario,
    sm.is_fiscal AS fiscal,
    sm.movement_justification AS justificativa
FROM stock_movements sm
INNER JOIN products p
    ON p.product_id = sm.product_id
INNER JOIN users u
    ON u.user_id = sm.user_id
LEFT JOIN warehouses wo
    ON wo.warehouse_id = sm.origin_warehouse_id
LEFT JOIN warehouses wd
    ON wd.warehouse_id = sm.dest_warehouse_id;

Aplicação no sistema:
- Consultar entradas e saídas.
- Acompanhar transferências entre barracões.
- Identificar o usuário responsável por cada movimentação.
- Consultar justificativas de alterações.
4.4. View de notas fiscais
Nome: vw_notas_fiscais

Relaciona as notas fiscais aos respectivos clientes, reunindo informações importantes para consulta e acompanhamento financeiro.

CREATE VIEW vw_notas_fiscais AS
SELECT
    i.invoice_id,
    i.invoice_number AS numero_nota,
    i.invoice_serie AS serie,
    c.customer_name AS cliente,
    c.customer_document AS documento,
    i.issue_date AS emissao,
    i.due_date AS vencimento,
    i.payment_method AS forma_pagamento,
    i.payment_status AS status,
    i.payment_date AS pagamento
FROM invoices i
INNER JOIN customers c
    ON c.customer_id = i.customer_id;

Aplicação no sistema:
- Identificar pagamentos em atraso.
- Acompanhar contas vencidas.
- Auxiliar no controle financeiro.
4.6. View de saídas fiscais
Nome: vw_saidas_fiscais

É uma View mais complexa, pois reúne informações de movimentações, produtos, notas fiscais, clientes e usuários.

CREATE VIEW vw_saidas_fiscais AS
SELECT
    sm.sm_id AS movimentacao,
    p.product_name AS produto,
    sm.quantity AS quantidade,
    i.invoice_number AS nota,
    i.invoice_serie AS serie,
    c.customer_name AS cliente,
    sm.movement_date AS data_saida,
    u.username AS usuario
FROM stock_movements sm
INNER JOIN products p
    ON p.product_id = sm.product_id
INNER JOIN invoices i
    ON i.invoice_id = sm.invoice_id
INNER JOIN customers c
    ON c.customer_id = i.customer_id
INNER JOIN users u
    ON u.user_id = sm.user_id
WHERE sm.movement_type = 'Saída'
    AND sm.is_fiscal = TRUE;

Aplicação no sistema:
- Consultar saídas vinculadas às notas fiscais.
- Identificar os produtos comercializados.
- Verificar as quantidades movimentadas.
- Consultar o cliente e o responsável pela operação.
Essa View demonstra como consultas com múltiplos JOINs podem ser centralizadas no banco de dados, evitando a repetição de consultas extensas em diferentes partes da aplicação.
5. Views complexas
As Views complexas são utilizadas quando uma consulta precisa relacionar diversas tabelas, aplicar filtros, realizar agrupamentos ou utilizar subconsultas.

No Palleteiros, esse recurso é especialmente importante nas consultas de estoque, movimentações e notas fiscais.

Um exemplo é a vw_saidas_fiscais, que relaciona cinco tabelas para apresentar informações completas de uma saída fiscal.

A utilização dessas Views proporciona:
- Reutilização de consultas SQL.
- Redução da repetição de código.
- Organização das consultas do sistema.
- Facilidade de manutenção.
- Padronização das informações apresentadas nas telas.
As Views são priorizadas nas operações de leitura, consulta e apresentação de informações. Os cadastros e as alterações continuam sendo realizados nas tabelas originais, por meio das operações da aplicação.
6. Utilização das Views no Laravel
O Laravel é responsável pela comunicação entre o sistema e o banco de dados.

As Views criadas no MySQL podem ser consultadas diretamente pela aplicação utilizando o Query Builder.

Exemplo:

$estoque = DB::table('vw_estoque')->get();

return view('estoque', compact('estoque'));

Nesse modelo, o MySQL executa a consulta definida na View e o Laravel recebe os resultados para encaminhá-los à interface Blade.

A divisão de responsabilidades fica organizada da seguinte maneira:

MYSQL
│
├── TABELAS
│   ├── products
│   ├── inventory
│   ├── warehouses
│   ├── stock_movements
│   ├── customers
│   └── invoices
│
└── VIEWS
    ├── vw_estoque
    ├── vw_estoque_baixo
    ├── vw_historico_movimentacoes
    ├── vw_notas_fiscais
    ├── vw_notas_vencidas
    └── vw_saidas_fiscais
          │
          ▼
       LARAVEL
          │
          ▼
         BLADE
          │
          ▼
     INTERFACE DO SISTEMA

