# JEMP — Sistema de Gestão de Estoque e Notas Fiscais

## **1. Contexto Geral**

A **JEMP** é um projeto acadêmico de desenvolvimento de uma aplicação web para centralizar o controle de estoque, as movimentações de produtos, as informações de notas fiscais e o acompanhamento de contas a receber.

O projeto tem como contexto uma empresa familiar de compra, venda e reforma de paletes de madeira, que trabalha com diferentes tipos e medidas de produtos e mantém estoques distribuídos em diferentes áreas físicas.

A proposta é substituir controles manuais e informações dispersas por um sistema centralizado, facilitando a consulta de saldos, o acompanhamento das operações e a organização das informações comerciais e financeiras.

## **2. Objetivo do Projeto**

Desenvolver um sistema web simples, organizado e confiável que permita:

- Cadastrar e consultar produtos.
- Controlar entradas e saídas de estoque.
- Consultar quantidades disponíveis por produto e local de armazenamento.
- Registrar e acompanhar movimentações.
- Realizar ajustes de inventário com justificativa.
- Registrar e consultar notas fiscais de saída.
- Acompanhar vencimentos e pagamentos de vendas.
- Centralizar informações para facilitar a tomada de decisões.

O sistema deverá priorizar a **facilidade de uso, a consistência dos dados, a rastreabilidade das operações e a redução de erros manuais**.

## **3. Escopo Funcional**

### **3.1. Gestão de Produtos**
Cadastro e organização dos produtos por tipo, medida e identificador, permitindo a consulta das informações necessárias ao controle operacional.

### **3.2. Controle de Estoque**
Registro de entradas e saídas, consulta de saldos disponíveis e acompanhamento das quantidades armazenadas em diferentes barracões.

### **3.3. Movimentações de Estoque**
Registro do histórico de movimentações, incluindo entradas, saídas, transferências entre locais e ajustes de inventário, conforme as regras de negócio definidas.

### **3.4. Notas Fiscais**
Registro e consulta de notas fiscais de saída, com possibilidade de preenchimento manual ou importação de arquivos XML, conforme os requisitos estabelecidos.

**Observação:** o gerenciamento de informações fiscais não significa, por si só, que o sistema realizará a emissão de NF-e com validade fiscal. Essa funcionalidade depende de definição e validação específicas.

### **3.5. Contas a Receber**
Organização das informações financeiras relacionadas às vendas, incluindo valores, vencimentos e situação dos pagamentos.

### **3.6. Segurança e Auditoria**
Implementação de autenticação, controle de sessão, validação das operações e registro de alterações relevantes para preservar a integridade e a rastreabilidade dos dados.

## **4. Tecnologias Utilizadas**

- **Backend:** PHP e Laravel.
- **Interface:** Laravel Blade, HTML, CSS e JavaScript.
- **Banco de dados:** MySQL.
- **Mapeamento objeto-relacional (ORM):** Eloquent.
- **Ferramentas de desenvolvimento frontend:** Vite e Tailwind CSS.

As versões das tecnologias devem seguir as configurações efetivamente definidas no repositório do projeto.

A versão em `develop` integra a importação de XML de saída ao estoque e ao registro financeiro. As rotas e os recursos do MySQL estão mapeados na página [Banco de Dados](Banco-de-Dados).

## **5. Fundamentação Acadêmica**

O desenvolvimento da JEMP é apoiado por pesquisas e estudos relacionados à engenharia de software, aos sistemas de gestão de estoque, à gestão de notas fiscais e à adoção de tecnologias em pequenos negócios.

A fundamentação acadêmica está organizada nos seguintes documentos:

- **RSL — Revisão Sistemática de Literatura:** reúne o protocolo de pesquisa, os critérios de seleção, os estudos analisados e a síntese dos resultados.
- **Snowballing:** complementa a pesquisa por meio da identificação de estudos relacionados às referências dos trabalhos selecionados.
- **Insumos de Engenharia:** organiza evidências, inferências, decisões técnicas e questões que precisam de validação.
- **Requisitos:** documenta as funcionalidades esperadas e as regras de negócio do sistema.

Os resultados dessas pesquisas servem como base para orientar as decisões técnicas. Requisitos específicos do negócio devem ser confirmados com o cliente antes de serem considerados definitivos.

## **6. Diretrizes do Projeto**

1. **Simplicidade:** desenvolver uma interface clara, intuitiva e adequada à rotina operacional.
2. **Consistência:** manter os saldos de estoque coerentes com as movimentações registradas.
3. **Rastreabilidade:** preservar o histórico das operações e dos ajustes realizados.
4. **Integridade:** reduzir duplicidades e inconsistências nos registros.
5. **Segurança:** proteger o acesso e validar as operações realizadas.
6. **Organização:** centralizar informações e padronizar os registros.
7. **Evolução incremental:** priorizar as funcionalidades essenciais antes de ampliar o escopo.
8. **Validação:** confirmar as regras de negócio e os requisitos com base nas necessidades reais da empresa.

## **7. Próximas Etapas**

- Revisar e consolidar os requisitos funcionais e não funcionais.
- Validar as regras de negócio com o cliente.
- Conferir a correspondência entre a documentação e o código implementado.
- Padronizar os nomes das entidades, tabelas e funcionalidades.
- Verificar as regras de movimentação e atualização dos saldos.
- Definir os limites do módulo fiscal e das integrações externas.
- Implementar e testar as funcionalidades prioritárias.
- Atualizar a documentação conforme a evolução do sistema.

## **8. Documentação e Referências do Projeto**

- **Repositório GitHub:** https://github.com/jerfersonfs/jemp
- **Wiki do projeto:** https://github.com/jerfersonfs/jemp/wiki
- **Documentação técnica do banco:** [Banco de Dados](Banco-de-Dados) — modelo, views, procedures, função, gatilhos e interfaces conectadas.
- **Requisitos:** https://github.com/jerfersonfs/jemp/wiki/Requisitos
- **Insumos de Engenharia:** https://github.com/jerfersonfs/jemp/wiki/Insumos
- **Revisão Sistemática de Literatura (RSL):** https://github.com/jerfersonfs/jemp/wiki/RSL
- **Snowballing:** https://github.com/jerfersonfs/jemp/wiki/Snowballing

## **9. Considerações Finais**

A JEMP busca oferecer uma solução centralizada para melhorar o controle de estoque, a organização das movimentações e o acompanhamento das informações fiscais e financeiras da empresa.

O desenvolvimento deverá conciliar as necessidades operacionais do negócio com os fundamentos técnicos e acadêmicos da engenharia de software, mantendo a documentação alinhada à implementação e priorizando a confiabilidade, a usabilidade e a integridade das informações.
