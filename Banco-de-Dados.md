<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Banco de Dados</span></h1><h2><span>1. Visão geral</span></h2><p><span>O banco de dados do </span><strong><span>Palleteiros</span></strong><span> utiliza MySQL para armazenar e organizar as informações relacionadas ao controle de estoque, produtos, barracões, movimentações, usuários, clientes e notas fiscais.</span></p><p><span>A estrutura foi pensada para centralizar as informações do negócio, permitindo acompanhar as entradas, saídas, transferências de produtos e o controle financeiro das notas fiscais.</span></p><p><span>Além das tabelas responsáveis pelo armazenamento dos dados, o projeto utiliza consultas SQL e Views para facilitar a recuperação e a apresentação das informações utilizadas pelo sistema.</span></p><h2><span>2. Estrutura das tabelas</span></h2><p><span>As principais tabelas utilizadas na estrutura do banco são:</span></p>
Tabela | Responsabilidade
-- | --
users | Armazenar os usuários responsáveis pelas operações.
warehouses | Cadastrar e identificar os barracões.
products | Armazenar os produtos comercializados.
inventory | Registrar os saldos dos produtos em cada barracão.
stock_movements | Registrar entradas, saídas e transferências.
customers | Armazenar os dados dos clientes.
invoices | Registrar as notas fiscais e informações de pagamento.
invoice_items | Relacionar os produtos e quantidades pertencentes às notas fiscais.

<p><span>As Views recebem prioridade principalmente nas telas que precisam apresentar informações consolidadas, como estoque, histórico de movimentações e notas fiscais.</span></p><h2><span>9. Considerações finais</span></h2><p><span>O banco de dados do Palleteiros utiliza o MySQL como base para armazenar e organizar as informações do sistema.</span></p><p><span>A utilização de Views permite centralizar consultas recorrentes e complexas, facilitando a integração com o Laravel e evitando a repetição de instruções SQL na aplicação.</span></p><p><span>A principal aplicação desse recurso está nas funcionalidades de consulta e visualização, permitindo que as informações de diferentes tabelas sejam apresentadas de maneira organizada e padronizada.</span></p><p><span>Dessa forma, a estrutura do banco contribui para a organização, manutenção e evolução do sistema, mantendo os dados originais nas tabelas e utilizando as Views como uma camada de consulta.</span></p></body></html><!--EndFragment-->
</body>
</html>