# Banco de Dados

## **1. Introdução**

O banco de dados da JEMP é responsável por armazenar e organizar as informações utilizadas pelo sistema de gestão de estoque, produtos, movimentações e notas fiscais.

A solução utiliza **MySQL** como sistema gerenciador de banco de dados e **Eloquent ORM**, disponibilizado pelo Laravel, para realizar o mapeamento e a interação entre a aplicação e os dados persistidos.

A modelagem deve garantir a integridade das informações, a consistência dos registros e a rastreabilidade das operações realizadas.

## **2. Tecnologia Utilizada**

- **SGBD:** MySQL.
- **Framework backend:** Laravel.
- **ORM:** Eloquent.
- **Linguagem de consulta:** SQL.
- **Estrutura de banco de dados:** tabelas relacionais, chaves primárias e estrangeiras, conforme o modelo implementado.

As versões e configurações definitivas devem ser verificadas nos arquivos do projeto e no ambiente utilizado.

## **3. Objetivos do Banco de Dados**

O banco de dados deve permitir:

- Armazenar os dados dos produtos cadastrados.
- Registrar e consultar os saldos de estoque.
- Manter o histórico das movimentações.
- Organizar as informações dos locais de armazenamento.
- Registrar informações das notas fiscais.
- Relacionar documentos fiscais aos produtos e às operações correspondentes, conforme as regras definidas.
- Apoiar o acompanhamento de vencimentos e pagamentos, caso esse módulo esteja implementado.
- Preservar a integridade e a consistência dos dados.

## **4. Entidades Principais**

A estrutura abaixo representa as principais entidades conceituais necessárias ao escopo documentado. Os nomes definitivos das tabelas, seus campos e relacionamentos devem ser confirmados nas migrations e nos models existentes.

### **4.1. Produtos**

Armazena as informações de identificação e classificação dos produtos comercializados pela empresa.

Possíveis informações:

- Identificador do produto.
- Nome ou descrição.
- Tipo de palete.
- Medidas e características.
- Situação do cadastro.

### **4.2. Estoque**

Representa as quantidades disponíveis dos produtos nos locais de armazenamento.

Deve permitir consultar os saldos e distinguir a quantidade de cada produto conforme a organização física adotada pela empresa.

### **4.3. Locais de Armazenamento**

Representa os barracões ou demais áreas utilizadas para armazenar os produtos.

A estrutura deve permitir identificar o local relacionado a cada saldo ou movimentação, conforme as regras de negócio definidas.

### **4.4. Movimentações**

Registra as operações que alteram ou justificam alterações no estoque.

Podem incluir:

- Entradas.
- Saídas.
- Transferências entre locais.
- Ajustes de inventário.
- Correções e outras operações autorizadas.

Cada movimentação deve conter as informações necessárias para identificar a operação, sua data, os produtos envolvidos e as quantidades correspondentes.

### **4.5. Notas Fiscais**

Armazena as informações dos documentos fiscais registrados no sistema.

A estrutura deve considerar os identificadores do documento, os dados necessários à consulta e o relacionamento com os produtos ou operações correspondentes, conforme o escopo definido.

O cadastro ou a importação de informações fiscais não significa, por si só, que o sistema emite documentos fiscais com validade jurídica.

### **4.6. Itens da Nota Fiscal**

Representa os produtos e as quantidades associados a cada nota fiscal, quando essa estrutura for adotada no modelo.

Essa separação permite representar documentos que contenham vários itens e relacionar cada item ao produto correspondente.

### **4.7. Contas a Receber**

Caso o módulo financeiro faça parte da implementação, essa entidade poderá organizar informações como valor da venda, vencimento e situação do pagamento.

A estrutura definitiva depende das regras financeiras validadas com o cliente.

## **5. Relacionamentos Conceituais**

Os relacionamentos abaixo representam uma proposta conceitual, não uma confirmação do esquema físico já implementado.

- Um produto pode possuir registros de estoque em diferentes locais.
- Um local de armazenamento pode conter diversos produtos.
- Uma movimentação pode envolver um ou mais produtos, dependendo da modelagem adotada.
- Uma nota fiscal pode conter vários itens.
- Cada item de nota fiscal pode estar associado a um produto cadastrado.
- Uma operação comercial pode estar relacionada a informações financeiras, conforme as regras definidas.

As cardinalidades, as chaves estrangeiras e as regras de exclusão devem ser confirmadas no modelo implementado.

## **6. Integridade e Consistência dos Dados**

A modelagem deve considerar mecanismos para reduzir inconsistências e preservar a confiabilidade das informações.

Entre os cuidados recomendados estão:

- **Chaves primárias:** identificar unicamente os registros.
- **Chaves estrangeiras:** preservar a integridade dos relacionamentos.
- **Restrições de validação:** impedir valores inválidos conforme as regras de negócio.
- **Transações:** garantir que operações relacionadas sejam concluídas de forma consistente.
- **Histórico:** preservar os registros relevantes das movimentações e dos ajustes.
- **Prevenção de duplicidades:** definir critérios para identificar produtos e documentos repetidos.
- **Consistência do estoque:** garantir que os saldos reflitam as movimentações confirmadas.

As regras para estoque negativo, cancelamentos, devoluções e ajustes devem ser definidas e validadas antes de serem tratadas como regras definitivas.

## **7. Implementação no Laravel**

No Laravel, a estrutura do banco de dados pode ser administrada por meio de migrations, enquanto os models Eloquent representam as entidades utilizadas pela aplicação.

Os principais elementos de implementação são:

- **Migrations:** definem a criação e a alteração da estrutura das tabelas.
- **Models:** representam as entidades e seus relacionamentos.
- **Relacionamentos Eloquent:** permitem consultar entidades relacionadas.
- **Validações:** verificam os dados recebidos antes da persistência.
- **Transações:** ajudam a manter a consistência de operações que envolvem múltiplas alterações.
- **Seeders e factories:** podem auxiliar na preparação de dados de teste, quando utilizados.

A estrutura real deve ser documentada a partir dos arquivos existentes no repositório.

## **8. Segurança, Backup e Manutenção**

A administração do banco de dados deve considerar:

- Armazenamento de credenciais em variáveis de ambiente.
- Proibição de versionar senhas ou credenciais reais.
- Controle de acesso ao banco de dados.
- Rotinas de backup.
- Procedimentos de recuperação dos dados.
- Atualizações controladas por migrations.
- Registro e análise de erros.
- Separação das configurações entre desenvolvimento e produção, quando aplicável.

## **9. Documentação Técnica**

Para manter a documentação alinhada à implementação, devem ser registrados:

- Diagrama entidade-relacionamento (DER).
- Dicionário de dados.
- Tabelas, campos e tipos de dados.
- Chaves primárias e estrangeiras.
- Relacionamentos e cardinalidades.
- Restrições e regras de integridade.
- Migrations e models relacionados.
- Procedimentos de backup e restauração.

## **10. Pendências**

- [ ] Conferir as migrations e os models existentes.
- [ ] Registrar os nomes reais das tabelas e dos campos.
- [ ] Elaborar o diagrama entidade-relacionamento.
- [ ] Documentar as chaves primárias e estrangeiras.
- [ ] Confirmar os relacionamentos e suas cardinalidades.
- [ ] Definir as regras de consistência do estoque.
- [ ] Confirmar a estrutura das notas fiscais e de seus itens.
- [ ] Verificar se o módulo de contas a receber está implementado.
- [ ] Documentar os procedimentos de backup e recuperação.

## **11. Considerações Finais**

O banco de dados é um componente fundamental da JEMP, pois sustenta o armazenamento, a consulta e a integridade das informações utilizadas pelos módulos do sistema.

Sua estrutura deve acompanhar os requisitos validados, preservar a consistência entre os registros e permitir a evolução da aplicação sem comprometer a confiabilidade dos dados.

**Importante:** esta documentação apresenta o objetivo e a estrutura conceitual do banco de dados. O esquema definitivo deve refletir as tabelas, os campos e os relacionamentos realmente implementados no projeto.