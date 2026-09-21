<html>
<body>
<!--StartFragment--><h1>Fontes</h1>
<blockquote>
<p>O que foi definido nessa documentação foi extraído de entrevistas e questionários com o próprio cliente. Você pode encontrar as informações na página “Discover”👇🏽</p>
</blockquote>
<p><a href="https://app.notion.com/p/Discorver-3c3d3046d9aa800bbb9dcb419d755aa5?pvs=21">Discorver</a></p>
<h1><strong>1. Contextualização e Objetivos do Sistema</strong></h1>
<p>A <strong>Comércio e Reforma de Paletes NS</strong> é uma empresa familiar de reforma, compra e venda de paletes de madeira (classificados em descartáveis, PBR e fora de padrão). Suas operações físicas ocorrem distribuídas em <strong>três barracões</strong>:</p>
<ul>
<li><strong>Barracões 1 e 2:</strong> Dedicados à base de serviços (reforma de paletes e carpintaria).</li>
<li><strong>Barracão Lateral:</strong> Reservado exclusivamente para o estoque de paletes do tipo <strong>PBR</strong>.</li>
<li><strong>Terceiro Setor:</strong> Área de depósito geral sem padronização rígida de armazenagem.</li>
</ul>
<p>O objetivo do sistema <strong>Palleteiros</strong> é unificar o controle do estoque de paletes (integrando as movimentações físicas entre barracões) e o controle financeiro de contas a receber (vencimentos de faturamentos de vendas emitidos via Sebrae, que variam de pagamentos à vista até prazos de 30, 50 ou 60 dias).</p>
<hr>
<h1><strong>2. Requisitos Gerais da Aplicação</strong></h1>
<p>Esses requisitos tratam das funcionalidades básicas de segurança, usabilidade e infraestrutura do sistema como um todo.</p>

ID | Requisito | Descrição | Adendo / Critério de Aceite
-- | -- | -- | --
RG01 | Autenticação de Usuário | O sistema deve permitir que o administrador acesse a aplicação mediante e-mail e senha. | Atualmente, apenas uma pessoa gerencia o controle da empresa. O acesso deve ser único para o gestor.
RG02 | Encerramento de Sessão | Permitir que o usuário realize logout seguro do painel administrativo. | —
RG03 | Gerenciamento de Sessão por Inatividade | Encerrar automaticamente a sessão do usuário após 30 minutos de inatividade. | Essencial para proteger dados financeiros e de estoque em computadores compartilhados no barracão.
RG04 | Tratamento Amigável de Erros | O sistema deve informar mensagens de erro claras ao usuário em caso de operações inválidas. | Impedir falhas catastróficas em cadastros sem validação.
RG05 | Trilha de Auditoria do Estoque | O sistema deve registrar internamente (log de sistema) toda e qualquer alteração manual realizada nos saldos de paletes. | Correção de Segurança: Embora o cliente tenha indicado inicialmente não precisar de histórico de alterações, a presença de múltiplos funcionários informais e a necessidade de correções manuais de estoque tornam a auditoria interna no banco de dados indispensável contra desvios de carga.


<hr>
<h1><strong>5. Matriz de Escopo</strong></h1>
<h2><strong>O que está no Escopo:</strong></h2>
<ol>
<li><strong>Controle de Estoque Físico Segregado:</strong> Controle quantitativo de saldos de paletes divididos por barracão (Barracão 1, 2 e Lateral de PBR).</li>
<li><strong>Lançamento e Consulta de NFs de Saída:</strong> Upload ou registro manual de faturas emitidas pelo Sebrae com detalhamento de medidas de paletes.</li>
<li><strong>Controle de Contas a Receber (Vencimentos):</strong> Painel de controle de vencimentos e prazos de pagamento segmentados por cliente (vencimento à vista, 30, 50, 60 dias).</li>
<li><strong>Ajuste de Inventário com Justificativa:</strong> Mecanismo de correção manual de estoque para alinhar contagem de pátio com o sistema.</li>
<li><strong>Log Interno de Ajustes:</strong> Trilha básica de auditoria de alterações de estoque para fins de segurança operacional do gestor.</li>
</ol>
<h2><strong>Fora do Escopo (Não Escopo):</strong></h2>
<ol>
<li><strong>Controle de Posição Física Interna:</strong> O sistema não controlará a posição específica dos paletes dentro das pilhas ou prateleiras de cada barracão (ex: fileira, altura).</li>
<li><strong>Rastreabilidade Individual por Palete (Tagging):</strong> Não haverá número de série individual, etiqueta de QR Code, código de barras ou controle RFID para cada unidade física de palete.</li>
<li><strong>Integração Automática com Coletores de Dados:</strong> O sistema não suportará leitores e coletores de dados portáteis industriais de estoque.</li>
<li><strong>Múltiplos Níveis de Acesso Dinâmicos:</strong> Não serão implementados perfis complexos de usuários (gestor, funcionário, operador de pátio), uma vez que apenas o proprietário (&quot;Somente eu&quot;) operará a ferramenta.</li>
<li><strong>Relatórios de Lucratividade Avançados:</strong> Gráficos de margem e dashboards de rentabilidade avançados estão fora do escopo inicial.</li>
</ol>
<h2>Escopo fora do MVP</h2>
<p>Documento para anotar ideias a serem implementadas depois do MVP</p>
<p><a href="https://app.notion.com/p/Out-of-MVP-3e1d3046d9aa8038a94be5f34e81809a?pvs=21">Out of MVP</a></p>
<hr>
<h1><strong>6. Regras de Negócio (RN)</strong></h1>
<ul>
<li><strong>RN01 — Entrada de Saldo Próprio (Prevenção de Passivo Fiscal):</strong> Todo palete recebido pela empresa sem nota fiscal de fornecedor informal deve ser registrado no estoque associado a um lote de Entrada Própria (Autofaturamento) para resguardar a empresa de eventuais autuações e processos da Receita Federal.</li>
<li><strong>RN02 — Baixa de Estoque por Entrega de Venda:</strong> A saída física de paletes do sistema está diretamente condicionada à emissão/registro de uma nota fiscal de saída ou ordem de entrega comercial cadastrada no sistema.</li>
<li><strong>RN03 — Classificação Estrita de Tipo de Palete:</strong> O estoque deve classificar e agrupar paletes obrigatoriamente dentro das três categorias do negócio: Descartável, PBR e Fora de Padrão.</li>
<li><strong>RN04 — Unicidade de Pedido (Idempotência):</strong> O sistema não deve permitir o cadastro de notas fiscais de venda com numerações duplicadas para o mesmo cliente, protegendo o banco contra duplicidade em caso de retransmissões ou atualizações de dados.</li>
<li><strong>RN05 — Alerta Preventivo de Inadimplência:</strong> O sistema deve sinalizar de forma destacada (em cor vermelha) qualquer fatura cujo prazo de vencimento tenha sido ultrapassado (ex: faturamento da Penha após 50 dias) sem que o status do pagamento tenha sido marcado manualmente como &quot;Confirmado&quot; pelo gestor</li>
</ul>
<hr>
<h1>7. Fluxogramas</h1>
<h2>Movimentações</h2>
<p>Seção de fluxogramas relacionado a movimentações do sistema</p>
<h3>Entrada de estoque</h3>
<pre><code class="language-mermaid">flowchart LR

A[Usuário]
B[Seleciona estoque]
C[Verifica **inventory]**
D{Produto existe?}

E[Cria **inventory]**
F[Registra movement]
G[Incrementa saldo]
H[Fim]

A--&gt;B
B--&gt;C
C--&gt;D

D--&gt;|Não|E
D--&gt;|Sim|F
F--&gt;G
G--&gt;H
</code></pre>
<h3>Saída de estoque(venda)</h3>
<pre><code class="language-mermaid">flowchart LR

A[Usuário]
B[Seleciona produto]
C[Consulta inventory]
D{Saldo suficiente?}

E[Rejeita]
F[Regitra a NF emitida]
G[Registra **invoice_item**]
H[Registra movement]
I[Diminui saldo]
J[Fim]

A--&gt;B
B--&gt;C
C--&gt;D

D--&gt;|Não|E
D--&gt;|Sim|F

F--&gt;G
G--&gt;H
H--&gt;I
I--&gt;J
</code></pre>
<h3>Ajuste por contagem física</h3>
<pre><code class="language-mermaid">flowchart LR

A[Realizar contagem física]
B[Registrar quantidade&lt;br/&gt;encontrada]
C[Comparar com&lt;br/&gt;theoretical_balance]
D{Existe diferença?}

E[Fim]
F[Registrar ajuste]
G[Atualizar saldo]
H[Registrar justificativa]
I[Fim]

A --&gt; B
B --&gt; C
C --&gt; D

D --&gt;|Não| E
D --&gt;|Sim| F

F --&gt; G
G --&gt; H
H --&gt; I
</code></pre>
<hr>
<!-- notionvc: 6b20e5e1-d41d-4485-9b91-9718405fa591 --><!--EndFragment-->
</body>
</html># Fontes

> O que foi definido nessa documentação foi extraído de entrevistas e questionários com o próprio cliente. Você pode encontrar as informações na página “Discover”👇🏽
> 

[Discorver](https://app.notion.com/p/Discorver-3c3d3046d9aa800bbb9dcb419d755aa5?pvs=21)

# **1. Contextualização e Objetivos do Sistema**

A **Comércio e Reforma de Paletes NS** é uma empresa familiar de reforma, compra e venda de paletes de madeira (classificados em descartáveis, PBR e fora de padrão). Suas operações físicas ocorrem distribuídas em **três barracões**:

- **Barracões 1 e 2:** Dedicados à base de serviços (reforma de paletes e carpintaria).
- **Barracão Lateral:** Reservado exclusivamente para o estoque de paletes do tipo **PBR**.
- **Terceiro Setor:** Área de depósito geral sem padronização rígida de armazenagem.

O objetivo do sistema **Palleteiros** é unificar o controle do estoque de paletes (integrando as movimentações físicas entre barracões) e o controle financeiro de contas a receber (vencimentos de faturamentos de vendas emitidos via Sebrae, que variam de pagamentos à vista até prazos de 30, 50 ou 60 dias).

---

# **2. Requisitos Gerais da Aplicação**

Esses requisitos tratam das funcionalidades básicas de segurança, usabilidade e infraestrutura do sistema como um todo.

| **ID** | **Requisito** | **Descrição** | **Adendo / Critério de Aceite** |
| --- | --- | --- | --- |
| **RG01** | **Autenticação de Usuário** | O sistema deve permitir que o administrador acesse a aplicação mediante e-mail e senha. | Atualmente, apenas uma pessoa gerencia o controle da empresa. O acesso deve ser único para o gestor. |
| **RG02** | **Encerramento de Sessão** | Permitir que o usuário realize logout seguro do painel administrativo. | — |
| **RG03** | **Gerenciamento de Sessão por Inatividade** | Encerrar automaticamente a sessão do usuário após 30 minutos de inatividade. | Essencial para proteger dados financeiros e de estoque em computadores compartilhados no barracão. |
| **RG04** | **Tratamento Amigável de Erros** | O sistema deve informar mensagens de erro claras ao usuário em caso de operações inválidas. | Impedir falhas catastróficas em cadastros sem validação. |
| **RG05** | **Trilha de Auditoria do Estoque** | O sistema deve registrar internamente (log de sistema) toda e qualquer alteração manual realizada nos saldos de paletes. | **Correção de Segurança:** Embora o cliente tenha indicado inicialmente não precisar de histórico de alterações, a presença de múltiplos funcionários informais e a necessidade de correções manuais de estoque tornam a auditoria interna no banco de dados indispensável contra desvios de carga. |

---

# **3. Requisitos Funcionais (RF)**

Os requisitos funcionais detalham o comportamento ativo do software, as entradas e saídas do sistema.

## **Eixo A: Gestão de Estoque e Armazenagem**

```mermaid
flowchart TD                   
 A["Registro de Entrada (RF01)<br/>- Tipo + Medida (RF06)<br/> - Seleção de Barracão"]
 B["Saldo por Barracão (RF03)<br/>- Barracão 1 / 2 (Reforma)<br/>- Barracão Lateral (PBR)"]
 C["Registro de Saída (RF02)<br/>- Venda / Entrega (Sebrae)<br/>- Ajuste de Inventário"]
 
 A-->B
 B-->C
```

| **ID** | **Requisito Functional** | **Descrição** | **Justificativa / Grounding do Cliente** |
| --- | --- | --- | --- |
| **RF01** | **Registro de Entrada de Paletes** | O sistema deve permitir registrar a entrada de paletes no estoque por meio da seleção de **Tipo** (descartável, PBR ou fora de padrão), **Medida** (ex: 1x1,20m), **Quantidade** e **Barracão de Destino**. | O cliente recebe cargas fechadas de paletes sem nota fiscal de fornecedores informais. É necessário atualizar o saldo físico informando as medidas. |
| **RF02** | **Registro de Saída de Paletes** | Permitir o registro de saídas de paletes associados a uma entrega de venda ou transferência interna. | A nota fiscal de venda é emitida no momento da saída (entrega). A saída deve dar baixa nas quantidades lógicas do estoque. |
| **RF03** | **Segregação de Saldo por Barracão** | O sistema deve manter o controle de saldos de paletes individualizado para cada um dos **três barracões** da empresa (restando visível quanto há de saldo nos Barracões 1 e 2, e quanto há no Barracão Lateral reservado para PBR). | **Ajuste de Escopo:** O cliente relatou movimentação constante de paletes entre setores e barracões, além de usar o barracão lateral estritamente para o estoque de PBR. O controle de estoque genérico sem divisão física inviabilizaria a organização logística básica. |
| **RF04** | **Cadastro do Catálogo Master de Paletes** | O sistema deve permitir cadastrar as variações de paletes comercializados. Cada variação deve conter: Código SKU/Identificador Único, Tipo (Descartável, PBR, Fora de Padrão) e Medidas. | **Insumo da Literatura B2B:** Estudos de faturamento integrado (Tudoroiu et al., 2026) indicam que o cadastro unificado com códigos de identificação estruturados (SKU/EAN) previne até 74.70% dos erros manuais de faturamento e divergência cadastral. |
| **RF05** | **Consulta Dinâmica de Inventário** | Fornecer uma tela de consulta simples do estoque consolidado e por barracão, destacando quantidades críticas ou zeradas. | O estoque atual é controlado visualmente ("no olho"), gerando furos de inventário e perda de vendas. |
| **RF06** | **Correção de Inventário (Ajuste Manual)** | Permitir ao gestor ajustar manualmente as quantidades registradas no sistema, exigindo a inclusão de uma **justificativa textual** (ex: perda por quebra, erro de contagem, acerto físico). | **Correção Conceitual:** O ajuste manual lida com a divergência entre a contagem física no pátio e o saldo lógico do banco de dados (e não divergência de nota fiscal de entrada, já que estas não existem). |

---

## **Eixo B: Gestão Financeira e Faturamento (Notas Fiscais)**

| **ID** | **Requisito Functional** | **Descrição** | **Justificativa / Grounding do Cliente** |
| --- | --- | --- | --- |
| **RF07** | **Lançamento de Nota Fiscal de Venda** | O sistema deve permitir o lançamento de notas fiscais de saída emitidas através do Sebrae. A inclusão poderá ocorrer por duas vias:<br>1. **Manual:** Preenchimento de dados da nota.<br>2. **Importação do XML:** Carregamento do arquivo XML gerado pelo Sebrae com preenchimento automático de destinatário, valor, vencimento e itens. | O cliente emite notas de saída através do Sebrae e deseja centralizar o controle de prazos e valores para não precisar ficar abrindo o portal do Sebrae nota por nota no papel. |
| **RF08** | **Associação de Múltiplos Paletes à Nota** | Permitir que uma única nota fiscal de venda contenha múltiplos tipos e medidas de paletes diferentes, vinculando-as às respectivas baixas de estoque. | O cliente confirmou que uma nota de saída pode englobar produtos diversos relacionados pelas medidas dos paletes. |
| **RF09** | **Painel de Controle de Vencimentos (Contas a Receber)** | Disponibilizar uma interface calendário/lista que apresente o status de vencimento de cada fatura ("A Vencer", "Pago", "Vencido"). | Os prazos variam de acordo com o cliente (ex: Penha exige faturamento a 50 dias). O controle manual em papel gera riscos de perda de prazos de recebimento. |
| **RF10** | Registros das entradas de estoque | Permitir o registro de paletes no estoque, independentemente da existência de documento fiscal de entrada associado à operação | O cliente informou que as aquisições de paletes ocorrem sem nota fiscal de entrada fornecida pelo fornecedor, sendo necessário controlar a entrada física dos paletes no estoque. |

---

# **4. Requisitos Não Funcionais (RNF)**

| **ID** | **Requisito Não Funcional** | **Categoria** | **Critério de Aceite / Métrica** |
| --- | --- | --- | --- |
| **RNF01** | **Tecnologia de Interface Simplificada** | Usabilidade | A interface deve ser desenvolvida em **HTML/CSS/JS com Laravel Blade** [wiki-projeto_pallets], evitando frameworks Single Page Application (React) para acelerar a entrega do software e adequar-se à curva de aprendizado da equipe acadêmica. |
| **RNF02** | **Persistência de Dados Relacional** | Confiabilidade | Utilização de banco de dados relacional **MySQL** com tabelas indexadas para garantir integridade referencial entre pedidos (**`shoporders`**) e produtos (**`shoporderproducts`**) [wiki-projeto_pallets, 66, 80]. |
| **RNF03** | **Segurança de Dados Fiscais** | Segurança | Todos os dados sensíveis dos clientes (CNPJ, Razão Social, faturamentos) devem trafegar sobre conexão criptografada HTTPS. |
| **RNF04** | **Baixo Custo de Infraestrutura** | Portabilidade | A aplicação deve ser hospedada em servidores Linux compartilhados de baixo custo de manutenção para adequar-se à realidade financeira do microempreendedor. |

---

# **5. Matriz de Escopo**

## **O que está no Escopo:**

1. **Controle de Estoque Físico Segregado:** Controle quantitativo de saldos de paletes divididos por barracão (Barracão 1, 2 e Lateral de PBR).
2. **Lançamento e Consulta de NFs de Saída:** Upload ou registro manual de faturas emitidas pelo Sebrae com detalhamento de medidas de paletes.
3. **Controle de Contas a Receber (Vencimentos):** Painel de controle de vencimentos e prazos de pagamento segmentados por cliente (vencimento à vista, 30, 50, 60 dias).
4. **Ajuste de Inventário com Justificativa:** Mecanismo de correção manual de estoque para alinhar contagem de pátio com o sistema.
5. **Log Interno de Ajustes:** Trilha básica de auditoria de alterações de estoque para fins de segurança operacional do gestor.

## **Fora do Escopo (Não Escopo):**

1. **Controle de Posição Física Interna:** O sistema não controlará a posição específica dos paletes dentro das pilhas ou prateleiras de cada barracão (ex: fileira, altura).
2. **Rastreabilidade Individual por Palete (Tagging):** Não haverá número de série individual, etiqueta de QR Code, código de barras ou controle RFID para cada unidade física de palete.
3. **Integração Automática com Coletores de Dados:** O sistema não suportará leitores e coletores de dados portáteis industriais de estoque.
4. **Múltiplos Níveis de Acesso Dinâmicos:** Não serão implementados perfis complexos de usuários (gestor, funcionário, operador de pátio), uma vez que apenas o proprietário ("Somente eu") operará a ferramenta.
5. **Relatórios de Lucratividade Avançados:** Gráficos de margem e dashboards de rentabilidade avançados estão fora do escopo inicial.

## Escopo fora do MVP

Documento para anotar ideias a serem implementadas depois do MVP

[Out of MVP](https://app.notion.com/p/Out-of-MVP-3e1d3046d9aa8038a94be5f34e81809a?pvs=21)

---

# **6. Regras de Negócio (RN)**

- **RN01 — Entrada de Saldo Próprio (Prevenção de Passivo Fiscal):** Todo palete recebido pela empresa sem nota fiscal de fornecedor informal deve ser registrado no estoque associado a um lote de Entrada Própria (Autofaturamento) para resguardar a empresa de eventuais autuações e processos da Receita Federal.
- **RN02 — Baixa de Estoque por Entrega de Venda:** A saída física de paletes do sistema está diretamente condicionada à emissão/registro de uma nota fiscal de saída ou ordem de entrega comercial cadastrada no sistema.
- **RN03 — Classificação Estrita de Tipo de Palete:** O estoque deve classificar e agrupar paletes obrigatoriamente dentro das três categorias do negócio: Descartável, PBR e Fora de Padrão.
- **RN04 — Unicidade de Pedido (Idempotência):** O sistema não deve permitir o cadastro de notas fiscais de venda com numerações duplicadas para o mesmo cliente, protegendo o banco contra duplicidade em caso de retransmissões ou atualizações de dados.
- **RN05 — Alerta Preventivo de Inadimplência:** O sistema deve sinalizar de forma destacada (em cor vermelha) qualquer fatura cujo prazo de vencimento tenha sido ultrapassado (ex: faturamento da Penha após 50 dias) sem que o status do pagamento tenha sido marcado manualmente como "Confirmado" pelo gestor

---

# 7. Fluxogramas

## Movimentações

Seção de fluxogramas relacionado a movimentações do sistema

### Entrada de estoque

```mermaid
flowchart LR

A[Usuário]
B[Seleciona estoque]
C[Verifica **inventory]**
D{Produto existe?}

E[Cria **inventory]**
F[Registra movement]
G[Incrementa saldo]
H[Fim]

A-->B
B-->C
C-->D

D-->|Não|E
D-->|Sim|F
F-->G
G-->H
```

### Saída de estoque(venda)

```mermaid
flowchart LR

A[Usuário]
B[Seleciona produto]
C[Consulta inventory]
D{Saldo suficiente?}

E[Rejeita]
F[Regitra a NF emitida]
G[Registra **invoice_item**]
H[Registra movement]
I[Diminui saldo]
J[Fim]

A-->B
B-->C
C-->D

D-->|Não|E
D-->|Sim|F

F-->G
G-->H
H-->I
I-->J
```

### Ajuste por contagem física

```mermaid
flowchart LR

A[Realizar contagem física]
B[Registrar quantidade<br/>encontrada]
C[Comparar com<br/>theoretical_balance]
D{Existe diferença?}

E[Fim]
F[Registrar ajuste]
G[Atualizar saldo]
H[Registrar justificativa]
I[Fim]

A --> B
B --> C
C --> D

D -->|Não| E
D -->|Sim| F

F --> G
G --> H
H --> I
```

---