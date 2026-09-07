# Insumos de Engenharia e Decisões Técnicas

Este documento reúne os insumos de engenharia, requisitos candidatos e as decisões arquiteturais adotadas para o desenvolvimento do sistema **Palleteiros**. A fundamentação técnica deste projeto baseia-se na consolidação de evidências científicas coletadas através de Revisão Sistemática de Literatura (RSL) e buscas complementares por Snowballing.

---

## 1. Alinhamento Metodológico e Adaptação de Contexto

Embora o sistema proposto seja dimensionado para a realidade tributária de um microempreendedor de paletes no **Brasil** [wiki-projeto_pallets], a arquitetura técnica de integração de dados e normalização de documentos foi fundamentada no estudo de caso de **Tudoroiu et al. (2026)** [1, 2]. 

Adotou-se o modelo de **arquitetura hub-and-spoke** [3] para isolar a complexidade do faturamento externo das regras de negócio internas do estoque [3]. As particularidades do faturamento nacional romeno (como o SPV da ANAF e as APIs locais SmartBill/Oblio) documentadas na literatura [1, 2, 4] foram utilizadas como um **Estudo de Caso Comparativo de Engenharia**, sendo traduzidas e adaptadas em nosso projeto para as especificidades das notas fiscais brasileiras (**NF-e e NFS-e**) [wiki-projeto_pallets].

---

## 2. Eixo A: Insumos de Faturamento Eletrônico (e-Invoicing)

A literatura científica demonstra que a digitalização fiscal é um vetor de transformação de processos de negócio, oferecendo vantagens claras para pequenas e médias empresas (PMEs):

*   **Redução de Custos e Trabalho Clerical:** A transição do faturamento em papel para o meio digital reduz drasticamente o esforço manual, minimizando custos de conformidade [5-8].
*   **Mitigação de Riscos e Erros:** O uso de plataformas integradas de faturamento simplifica o rastreamento tributário e mitiga a ocorrência de erros de digitação e fraudes antes do registro fiscal [6, 9, 10].
*   **Sobrecarga Operacional e Barreira de Adoção:** PMEs sofrem de maneira desproporcional com os custos de conformidade fiscal devido à baixa taxa de automatização de seus sistemas [11]. O desenho de softwares e-invoicing para esse público deve focar na redução da complexidade de uso e na simplificação do fluxo de trabalho do usuário [12].

---

## 3. Eixo B: Insumos de Gestão de Estoque (Inventory Management)

A eficiência do controle de inventário está diretamente relacionada à saúde financeira de pequenas empresas:

*   **Correlação com Desempenho Financeiro:** Estudos empíricos de alto rigor científico (ao nível de significância de 1%) comprovam que a eficiência da gestão de estoque (EIM) impacta positivamente a performance financeira e a sobrevivência de pequenas empresas em ambientes de mercado incertos [13].
*   **Influência da Tecnologia de Informação (TI):** A adoção de ferramentas computadorizadas de controle de estoque, impulsionada por habilidades gerenciais e uso correto de TI, é o fator determinante para elevar a maturidade operacional de pequenos varejistas [14]. 
*   **Barreiras de Recursos:** Pequenos negócios frequentemente enfrentam escassez de recursos financeiros e limitações técnicas, o que inibe a implantação de sistemas comerciais de prateleira hipercomplexos [14], demandando soluções customizadas e de baixo custo de manutenção [15].

---

## 4. O Modelo de Integração e a Hipótese de Alinhamento

A principal hipótese de engenharia deste projeto prevê que **toda operação documentada de compra ou venda (faturamento) deve originar um movimento automático correspondente de estoque** [wiki-projeto_pallets]. Esta hipótese é sustentada técnica e empiricamente pelos seguintes insumos:

### 4.1. Suficiência Informacional e Redundância de Canais
Análises de documentos estruturados reais revelam que os dados contidos em uma nota fiscal eletrônica cobrem integralmente (com sobreposição de até 21 dimensões de dados) os campos exigidos por canais de intermediação de compra das grandes redes varejistas [1, 16]. Isso inclui dados essenciais como quantidades de linhas, valores líquidos/brutos, taxas aplicáveis e identificadores globais de produto (GTIN/EAN) [17].

### 4.2. Fluxo de Tratamento de Exceções e Resolução de Identificadores
A literatura operacional demonstra que as principais falhas de automação na importação de pedidos não decorrem de erros nos parsers de XML, mas sim de dados cadastrais incompletos (com mais de 74.70% dos erros associados a códigos GTIN/EAN ausentes ou incorretos no catálogo master) [18, 19]. 
Para sanar esse gargalo, o sistema **Palleteiros** implementa as seguintes regras inspiradas na literatura de produção [1]:
1.  **Idempotência:** Processamento de pedidos utilizando chaves compostas pelo número do pedido externo e o GLN de entrega, aplicando lógica de sobregravação (*overwrite*) segura para evitar duplicidade de registros [20].
2.  **Enriquecimento Progressivo de Catálogo:** Mecanismo de resolução em múltiplas etapas que, ao falhar na correspondência exata do EAN, realiza a extração de padrões nas descrições de texto e atualiza automaticamente a tabela master de produtos para importações futuras [21-23].
3.  **Normalização Geográfica:** Tratamento estruturado de nomes de cidades e endereços livres informados nos XMLs de entrada, comparando-os com uma tabela de nomenclatura oficial das localidades nacionais, evitando rejeições no momento da emissão da nota fiscal [19, 24].

---

## 5. Matriz de Decisões Técnicas e Stack Definida

As escolhas tecnológicas adotadas no projeto foram mapeadas em consonância com as restrições práticas do cliente (microempreendedor, equipe enxuta e prazo de desenvolvimento de 2 meses) [wiki-projeto_pallets]:

| Camada | Tecnologia Adotada | Fundamentação Científica | Justificativa Pragmática do Projeto |
| :--- | :--- | :--- | :--- |
| **Backend** | **PHP 8.x + Laravel 10** [4, 25] | Tecnologia amplamente referenciada no desenvolvimento de plataformas web robustas para faturamento B2B [1, 2] e processamento determinístico de documentos estruturados XML [1, 2, 4]. | Centralização da lógica de controle no framework, uso extensivo do ecossistema Laravel e facilidade de manutenção. |
| **Apresentação (Frontend)** | **Blade Templates + HTML / CSS / JS** [wiki-projeto_pallets] | *Divergente da literatura principal.* Estudos como o de Jimenez-Arce & Poma-Japón (2025) utilizam arquiteturas desacopladas com **React** no frontend [12]. | **Decisão de Engenharia:** Optou-se por renderização nativa em Blade para mitigar a curva de aprendizado da equipe com frameworks SPA [wiki-projeto_pallets] e reduzir a complexidade e o tempo de desenvolvimento de APIs de interface [12]. |
| **Persistência (BD)** | **MySQL** [wiki-projeto_pallets, 66, 80] | Uso de banco de dados relacional clássico de alta estabilidade para persistência de tabelas estruturadas de pedidos (`shoporders`) e produtos (`shoporderproducts`) [26]. | *Divergente da literatura* que frequentemente adota o **PostgreSQL** para cenários fiscais densos [12]. Optou-se pelo MySQL por possuir maior familiaridade entre os desenvolvedores do projeto. |
| **Persistência de Origem** | **JSON Payload** [20] | Recomendado para fins de auditoria, depuração e rastreabilidade técnica do histórico de documentos [20]. | O XML bruto ou os dados normalizados de entrada são salvos como objetos JSON vinculados à tabela de transações. |
| **Geração de XML** | **DOMDocument API (PHP)** [25] | Garante controle programático estrito sobre namespaces, prefixos e ordenação dos nós exigidos pelos esquemas de validação fiscal do governo [25]. | Evita o uso de serializadores mágicos que geram payloads XML fora dos padrões exigidos de assinatura digital. |

---

## 6. Referências Bibliográficas

*   **TUDOROIU, I. A.; GHEORGHE, A. C.; DIACONU, E. M.** Automated Multi-Platform EDI Integration for B2B Retail: A Romanian Case Study on System Architecture, Implementation, and e-Factura Convergence. *Electronics*, v. 15, n. 7, 1475, 2026. DOI: [10.3390/electronics15071475](https://doi.org/10.3390/electronics15071475).
*   **HESAMI, S.; JENKINS, H.; JENKINS, G. P.** Digital Transformation of Tax Administration and Compliance: A Systematic Literature Review on E-Invoicing and Prefilled Returns. *Digital Government: Research and Practice*, v. 5, n. 3, Article 18, 2024. DOI: [10.1145/3643687](https://doi.org/10.1145/3643687).
*   **KASIM, H.; ZUBIERU, M.; ANTWI, S. K.** An Assessment of the Inventory Management Practices of Small and Medium Enterprises (SMEs) in the Northern Region of Ghana. *European Journal of Business and Management*, v. 7, n. 20, 2015.
*   **TUAN MAT, T. Z.; MD JOHARI, N. R.; ABDUL AZIS, M. A.; HASHIM, M. R.** Influence of information technology, skills and knowledge, and financial resources on inventory management practices among small and medium retailers in Malaysia. *Asia-Pacific Management Accounting Journal (APMAJ)*, v. 13, n. 2, pp. 173-200, 2018.
*   **ILIAS, A.; BAIDI, N.; GHANI, E. K.; MOHAMMAD, K.** Technological factors influencing e-invoice: Qualitative insights from Malaysia's early implementation. *Edelweiss Applied Science and Technology*, v. 9, n. 7, pp. 2090–2107, 2025. DOI: [10.55214/2576-8484.v9i7.9094](https://doi.org/10.55214/2576-8484.v9i7.9094).
*   **EDELMANN, J.; SINTONEN, S.** Adoption of electronic invoicing in Finnish SMEs: two complementary perspectives. *International Journal of Enterprise Network Management*, v. 1, n. 1, pp. 79-98, 2006. DOI: [10.1504/IJENM.2006.010067](http://www.inderscience.com/link.php?id=10067).
*   **JIMENEZ-ARCE, J.; POMA-JAPÓN, D.** Desarrollo de un sistema web para la gestión de envíos y facturación. *Revista Ingenio Global*, v. 4, n. 2, p. 129-146, 2025. DOI: [10.62943/rig.v4n2.2025.346](https://doi.org/10.62943/rig.v4n2.2025.346).