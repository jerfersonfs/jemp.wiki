## Sistemas Web para Notas Fiscais Eletrônicas

### 1. Contextualização

O projeto acadêmico tem como objetivo o desenvolvimento de uma aplicação web relacionada a um sistema de notas fiscais. A Revisão Sistemática de Literatura (RSL) será utilizada para levantar evidências sobre o tema, identificar características presentes em sistemas de faturamento eletrônico e observar tecnologias, processos, benefícios e desafios descritos na literatura.

É importante diferenciar a nota fiscal eletrônica dos sistemas desenvolvidos para administrá-la. A NF-e é um documento fiscal digital cuja validade jurídica está associada aos mecanismos previstos no modelo fiscal brasileiro. Já uma aplicação acadêmica pode ter diferentes escopos, como cadastro, consulta, organização e gerenciamento de informações fiscais. A definição do escopo final do projeto deve ser feita pelo grupo e pelas exigências da disciplina.

No Brasil, a documentação oficial diferencia NF-e e NFS-e. O Portal da NF-e informa que o projeto nacional da NF-e busca substituir a sistemática em papel por um documento fiscal eletrônico com validade jurídica e permitir o acompanhamento das operações pelo Fisco. O Portal da NFS-e, por sua vez, descreve a NFS-e como documento digital gerado e armazenado eletronicamente para documentar prestações de serviços. Essas definições são importantes para evitar tratar diferentes documentos fiscais como se fossem exatamente a mesma coisa.

---

### 2. Justificativa da revisão

A digitalização do faturamento é um tema consolidado o suficiente para possuir estudos sobre adoção, benefícios, plataformas, segurança, integração e tecnologias de informação, mas ainda apresenta questões abertas.

Uma revisão bibliométrica publicada na *Heliyon* analisou 191 trabalhos sobre e-invoicing publicados de 1997 a julho de 2021 e identificou, entre os temas recentes, automação, armazenamento digital, mineração de dados, blockchain e aprendizado de máquina.

Uma revisão sistemática publicada pela ACM em 2024 avaliou a literatura sobre transformação digital da administração tributária por meio de e-invoicing e e-filing. O estudo seguiu as diretrizes PRISMA e começou com 438 registros, aplicando critérios de seleção até chegar ao conjunto analisado.

Esses trabalhos servem tanto como referências sobre o tema quanto como orientação para a estruturação metodológica da própria revisão.

---

### 3. Pergunta de pesquisa

**Pergunta principal:**

**QP:** Quais características, benefícios, desafios, fatores de adoção e tecnologias são descritos na literatura para sistemas de notas fiscais ou faturamento eletrônico, especialmente em aplicações informatizadas e web?

**Perguntas secundárias:**

- **QS1.** Quais funcionalidades são relatadas nos sistemas de faturamento eletrônico?
- **QS2.** Quais benefícios são associados à digitalização do processo de emissão e gestão de documentos fiscais?
- **QS3.** Quais desafios técnicos, organizacionais e regulatórios aparecem na literatura?
- **QS4.** Quais tecnologias de desenvolvimento, bancos de dados, APIs ou arquiteturas aparecem em sistemas web relacionados ao faturamento eletrônico?
- **QS5.** Quais fatores influenciam a adoção de sistemas de e-invoicing?
- **QS6.** Quais aspectos de segurança, integração e armazenamento de dados são mencionados?

---

### 4. Objetivos

#### 4.1 Objetivo geral

Investigar, por meio de uma revisão sistemática de literatura, as principais características, benefícios, desafios, fatores de adoção e tecnologias relacionados a sistemas informatizados de notas fiscais eletrônicas, fornecendo uma base científica para a definição do escopo e dos requisitos de uma aplicação web acadêmica.

#### 4.2 Objetivos específicos

- Identificar os principais termos utilizados na literatura para representar faturamento e notas fiscais eletrônicas.
- Levantar estudos científicos relacionados a e-invoicing, sistemas de informação e aplicações web.
- Identificar funcionalidades e processos recorrentes.
- Identificar tecnologias e arquiteturas descritas nos estudos.
- Analisar benefícios e desafios relatados.
- Avaliar a qualidade dos estudos selecionados.
- Organizar os resultados de maneira que possam apoiar decisões do projeto.

---

### 5. Termos e sinônimos

[**Manter a tabela original da página 3.**]

Os termos abaixo foram organizados a partir da terminologia encontrada nas publicações e nos portais oficiais. Eles não representam uma lista fechada; as strings podem ser refinadas após testes nas bases.

---

### 6. Strings de busca

**String ampla:**

> ("electronic invoice" OR "e-invoice" OR "electronic invoicing" OR "electronic billing") AND (system OR "information system" OR software OR platform OR "web application" OR "web system")
> 

**String orientada a tecnologia:**

> ("electronic invoice" OR "e-invoice" OR "electronic invoicing") AND ("web application" OR "web system" OR software OR platform) AND (technology OR architecture OR API OR integration OR database OR security)
> 

**String orientada ao contexto brasileiro:**

> ("electronic invoice" OR "e-invoice" OR "NF-e" OR "NFS-e") AND (Brazil OR Brazilian) AND (system OR software OR platform OR technology)
> 

Cada base possui recursos e regras próprias para busca. Portanto, a string deve ser adaptada ao mecanismo de cada base sem alterar o significado dos conceitos. A execução final das buscas deve ser registrada pelo grupo.

---

### 7. Bases de dados

Foram utilizadas as seguintes fontes, conforme indicado pela atividade da disciplina:

- ACM Digital Library
- Scopus
- IEEE Xplore
- SpringerLink
- Google Acadêmico

Para a versão final da RSL, devem ser registradas a data da busca, a string utilizada, os filtros aplicados e o número de resultados recuperados em cada base.

---

### 8. Protocolo de seleção

A seleção dos estudos foi estruturada nas seguintes etapas:

1. Executar as strings nas bases indicadas.
2. Exportar ou registrar os resultados encontrados.
3. Remover registros duplicados.
4. Fazer uma triagem inicial por título e resumo.
5. Aplicar os critérios de inclusão e exclusão.
6. Ler integralmente os estudos potencialmente relevantes.
7. Aplicar as questões de qualidade.
8. Extrair os dados dos estudos incluídos.
9. Sintetizar os resultados.

---

### 9. Critérios de inclusão

Foram considerados elegíveis:

- Estudos que tratem diretamente de e-invoicing, electronic invoicing, electronic billing, NF-e ou NFS-e.
- Estudos que abordem sistemas de informação, plataformas, aplicações ou tecnologias relacionadas ao tema.
- Artigos científicos, trabalhos de conferência revisados por pares ou revisões acadêmicas identificáveis.
- Publicações em português, inglês ou espanhol, desde que o conteúdo seja relevante para a pergunta de pesquisa.
- Estudos que apresentem metodologia, descrição técnica, análise de adoção, resultados ou discussão suficientemente clara.
- Estudos que forneçam informações úteis para requisitos, arquitetura, tecnologia, integração, segurança, gestão ou uso de sistemas de faturamento eletrônico.

---

### 10. Critérios de exclusão

Foram excluídos:

- Trabalhos sem relação com notas fiscais ou faturamento eletrônico.
- Registros duplicados entre bases.
- Materiais sem autoria ou identificação bibliográfica suficiente.
- Textos que sejam apenas publicidade comercial, páginas de produtos ou conteúdo promocional.
- Trabalhos cujo texto disponível não permita avaliar a relação com a pergunta de pesquisa.
- Estudos que tratem exclusivamente de tributação ou legislação sem conexão com sistemas, tecnologia, adoção ou gestão da informação.

---

### 11. Questões de qualidade

Cada estudo selecionado deve ser avaliado segundo as seguintes questões:

| Código | Questão |
| --- | --- |
| Q1 | O objetivo do estudo está claramente definido? |
| Q2 | A metodologia está descrita de forma suficiente para compreender como o estudo foi realizado? |
| Q3 | O contexto do sistema, organização ou população analisada está apresentado? |
| Q4 | O estudo apresenta resultados ou evidências, e não apenas opiniões? |
| Q5 | Os resultados respondem ao objetivo proposto? |
| Q6 | O estudo descreve características ou funcionalidades do sistema analisado? |
| Q7 | O estudo apresenta informações sobre tecnologias, arquitetura, integração ou banco de dados quando isso faz parte do seu objetivo? |
| Q8 | Os aspectos de segurança, autenticidade, confiabilidade ou proteção dos dados são considerados quando pertinentes? |
| Q9 | As limitações do estudo são apresentadas ou podem ser identificadas claramente? |
| Q10 | O estudo possui relevância direta para a definição de requisitos ou compreensão de sistemas de notas fiscais eletrônicas? |

**Pontuação:**

- Sim = 1
- Parcialmente = 0,5
- Não = 0

A mesma regra deve ser aplicada a todos os estudos.

---

### 12. Formulário de extração de dados

[**Manter a tabela original de campos de extração.**]

Os principais campos considerados são:

- Identificação;
- Tipo de publicação;
- Objetivo;
- Contexto;
- Sistema/solução;
- Funcionalidades;
- Tecnologias;
- Integração;
- Segurança;
- Resultados;
- Limitações;
- Qualidade.

---

<!--StartFragment--><h1>13. Execução das buscas</h1>
<p>Após a definição do protocolo, foram realizadas buscas nas bases indicadas pela disciplina. Os resultados registrados representam <strong>resultados brutos recuperados pelas ferramentas de busca</strong>, não correspondendo necessariamente ao número de estudos que serão incluídos na síntese final.</p>

Base | Data | String/versão | Filtros | Resultados | Incluídos | Observações
-- | -- | -- | -- | -- | -- | --
ACM Digital Library | 24/08/26 | ("electronic invoice" OR "e-invoice" OR "electronic invoicing" OR "electronic billing") AND (system OR "information system" OR software OR platform OR "web application" OR "web system") | 2020–2026; artigos e conferências; texto completo disponível; idioma inglês | 116 | 8 | Resultados analisados por título e resumo; estudos relevantes selecionados para leitura completa.
Scopus | 24/08/26 | "electronic invoice" AND "web application" | 2020–2026; artigos e conference papers; áreas de Computação e Sistemas de Informação; inglês | 6 | — | Busca não quantificada devido à indisponibilidade da interface pública durante a execução; estudos relevantes foram posteriormente verificados por registros bibliográficos/indexação Scopus.
IEEE Xplore | 24/08/26 | ("electronic invoice" OR "e-invoice" OR "electronic invoicing" OR "electronic billing") AND (system OR "information system" OR software OR platform OR "web application" OR "web system") | 2020–2026; Journals & Magazines e Conferences; inglês | 69 | 7 | Estudos relacionados a sistemas, integração e tecnologias de e-invoicing selecionados.
SpringerLink | 24/08/26 | "electronic invoice" AND "web application" | 2020–2026; artigos e capítulos de conferência; inglês | 8 | 3 | Estudos potencialmente relevantes identificados e avaliados.
Google Acadêmico | 24/08/26 | ("electronic invoice" OR "e-invoice" OR "electronic invoicing" OR "electronic billing") AND (system OR "information system" OR software OR platform OR "web application") | 2020–2026; artigos acadêmicos; português, inglês e espanhol | 3180 | 10 | Busca ampla; resultados mais diretamente relacionados ao desenvolvimento de sistemas foram priorizados.


<p>No caso da Scopus, a quantidade de resultados não foi registrada de forma confiável durante a execução devido à indisponibilidade/limitação da interface utilizada. Portanto, não deve ser atribuído um número estimado posteriormente.</p>
<p>Os resultados brutos obtidos nas bases serviram como ponto de partida para a identificação dos estudos potencialmente relevantes. Como os registros completos exportados das bases não foram disponibilizados, a seleção apresentada nas seções seguintes deve ser entendida como <strong>seleção complementar</strong>, e não como uma triagem exaustiva de todos os resultados recuperados.</p>
<hr>
<!-- notionvc: 74327317-4d88-4701-9f69-10fe223e898f --><!--EndFragment-->
<!--StartFragment--><h1>14. Estudos selecionados e evidências relevantes</h1>
<p>A partir dos resultados identificados e das verificações bibliográficas realizadas, foram selecionados estudos que apresentaram relação direta com as questões de pesquisa.</p>
<p>O objetivo desta etapa é passar da <strong>execução da busca</strong> para a <strong>análise do conteúdo encontrado</strong>.</p>

ID | Estudo | Tipo/Fonte | Principal contribuição
-- | -- | -- | --
E01 | Tiwari et al. (2023) | Journal of Innovation & Knowledge | Fatores de adoção, compatibilidade, complexidade, vantagem relativa e pressões organizacionais
E02 | Haag, Born, Kreuzer & Bernius (2013) | Springer / EGOV | Resistência organizacional, segurança, integração e gestão da mudança
E03 | Penttinen & Hyytiäinen (2008) | ECIS Proceedings | Fatores relacionados à adoção de e-invoicing
E04 | Chen, Wu & Miau (2015) | Transforming Government | Evolução e desafios de uma plataforma nacional de e-invoice
E05 | Cedillo Orellana et al. (2018) | IEEE Xplore | Plataformas, notificações e sistemas de e-invoicing
E06 | Jimenez-Arce & Poma-Japón (2025) | Revista Ingenio Global | Aplicação web para gestão de envios e faturamento
E07 | Tudoroiu, Gheorghe & Diaconu (2026) | Electronics | Integração B2B, APIs REST, MySQL, XML e e-Factura
E08 | Olaleye et al. (2023) | Heliyon | Panorama bibliométrico do campo de e-invoicing
E09 | Hesami, Jenkins & Jenkins (2024) | ACM | Revisão sistemática sobre e-invoicing e transformação digital tributária

<!--StartFragment--><h1>15. Estudos de apoio à síntese</h1>
<p>Além dos estudos utilizados como evidência central, foram identificadas publicações de apoio utilizadas para contextualização e aprofundamento de questões específicas. Esses estudos não devem ser contabilizados como evidência primária da síntese.</p>

ID | Estudo | Papel na revisão
-- | -- | --
A01 | Cuylen, Kosch & Breitner (2015) | Apoio para riscos, segurança, processos e gestão da mudança
A02 | Cuylen, Kosch & Breitner (2016) | Apoio para maturidade, processos, organização e tecnologia
A03 | Cedillo et al. (2018) | Apoio para plataformas, notificações e interoperabilidade
A04 | Olaleye et al. (2023) | Apoio contextual e mapeamento do campo


<hr>
<!--StartFragment--><h1>16. Estudos excluídos da síntese central</h1>
<p>Alguns estudos relacionados ao contexto fiscal foram identificados, mas não foram incorporados à síntese central por não apresentarem relação suficientemente direta com sistemas ou processos de faturamento eletrônico.</p>

Estudo | Decisão | Motivo
-- | -- | --
Interian et al. (2024), Red flag algorithms for Brazilian electronic invoices | Excluir | Investiga detecção de anomalias em dados de NF-e, e não uma plataforma ou processo de e-invoicing
Denny et al. (2021), proposta de DLT para NF-e | Excluir | Discute uma alternativa conceitual de blockchain e política tributária sem avaliar um sistema de faturamento eletrônico implementado


<hr>
<h1>17. Avaliação da qualidade dos estudos</h1>
<p>Os estudos selecionados foram avaliados conforme as questões Q1–Q10 definidas no protocolo.</p>
<p>[<strong>Aqui entra a tabela completa Q1–Q10.</strong>]</p>
<p>A avaliação deve ser interpretada como instrumento de transparência e comparação entre os estudos. Quando a análise foi realizada apenas com base em metadados ou resumos, isso deve ser indicado como avaliação provisória.</p>
<hr>
<h1>18. Extração e síntese por questão secundária</h1>
<p>Após a identificação e avaliação dos estudos, os resultados foram organizados de acordo com as questões secundárias definidas anteriormente.</p>
<p>Essa organização permite relacionar diretamente os achados da literatura às questões que orientaram a revisão.</p>
<!-- notionvc: fcc050c0-69d4-4b44-882a-1b85042e3b3c --><!--EndFragment-->
<!--StartFragment--><h3>QS1 — Funcionalidades e capacidades recorrentes</h3>
<p>Os estudos tratam e-invoicing como um sistema de captura e comunicação de dados transacionais, armazenamento e recuperação, manipulação e geração de relatórios. Também aparecem integração a processos a montante e a jusante, arquivamento e, na revisão de apoio, a lacuna de notificações digitais.</p>
<p>Não foi calculada frequência, pois o corpus analisado é pequeno e não representa o conjunto bruto das bases.</p>
<h3>QS2 — Benefícios</h3>
<p>Os benefícios relatados incluem redução de papel e custo administrativo, maior velocidade do processo, transparência e rastreabilidade, melhor intercâmbio de informação entre parceiros e potencial melhoria da eficiência de pagamentos e cadeia de suprimentos.</p>
<p>Esses benefícios dependem de integração e adoção efetivas.</p>
<h3>QS3 — Desafios</h3>
<p>Os principais desafios identificados são compatibilidade e complexidade de integração, falta de conhecimento, custos e esforço de mudança, prontidão tecnológica desigual, incerteza jurídica, padronização, segurança percebida e resistência de organizações menores.</p>
<h3>QS4 — Tecnologias e arquitetura</h3>
<p>A evidência suporta o uso de dados estruturados e padronizados, integração entre organizações, armazenamento e consulta de documentos, automação e serviços de nuvem quando apropriado.</p>
<p>XML, autenticação e interoperabilidade aparecem como temas no mapeamento do campo.</p>
<p>Os estudos analisados não determinam uma linguagem, framework ou banco de dados específico para o projeto.</p>
<h3>QS5 — Adoção</h3>
<p>A adoção é influenciada por vantagem relativa, compatibilidade, baixa complexidade, experimentação, apoio gerencial, prontidão de TI, porte organizacional e pressões de parceiros, mercado e regulação.</p>
<p>Para PMEs, orientação simples, treinamento e redução do esforço de transição são particularmente relevantes.</p>
<h3>QS6 — Segurança, integração e armazenamento</h3>
<p>Segurança, autenticidade e integridade são preocupações relacionadas à adoção e aos riscos. A integração com parceiros e processos existentes também aparece como elemento central, assim como armazenamento, recuperação e arquivamento de documentos.</p>
<p>Esses achados sustentam a consideração de requisitos como controle de acesso, trilha de auditoria, validação de dados, persistência de documentos e integrações documentadas, mas não prescrevem mecanismos técnicos únicos.</p>
<hr>
<h1>19. Tecnologias identificadas na literatura</h1>
<p>A análise dos estudos mostrou diferentes combinações tecnológicas.</p>

Tecnologia | Evidência encontrada | Função observada | Decisão para o projeto
-- | -- | -- | --
PHP | Jimenez-Arce & Poma-Japón (2025); Tudoroiu et al. (2026) | Backend/desenvolvimento web | Ainda não definida
Laravel | Jimenez-Arce & Poma-Japón (2025); Tudoroiu et al. (2026) | Framework web no backend | Ainda não definida
React | Jimenez-Arce & Poma-Japón (2025) | Interface web | Ainda não definida
MySQL | Tudoroiu et al. (2026) | Persistência relacional | Ainda não definida
PostgreSQL | Jimenez-Arce & Poma-Japón (2025) | Banco de dados relacional | Ainda não definida
API/REST | Tudoroiu et al. (2026) | Comunicação entre sistemas | Ainda não definida
XML | Tudoroiu et al. (2026) | Representação/intercâmbio de dados | Ainda não definida


<p>A presença dessas tecnologias na literatura não significa que elas devam obrigatoriamente ser adotadas no projeto. A escolha tecnológica deverá considerar o escopo definido, as competências da equipe e as necessidades da aplicação.</p>
<!-- notionvc: 9363fc13-bd98-4d44-81c4-fc7fb9543188 --><!--EndFragment-->
<hr>
<h1>20. Possíveis categorias de requisitos derivadas da literatura</h1>
<p>Os itens abaixo <strong>não são requisitos finais definidos pelo projeto</strong>. São categorias derivadas da síntese da literatura que podem orientar a definição posterior dos requisitos.</p>
<ul>
<li>Cadastro e identificação de clientes/empresas.</li>
<li>Cadastro e organização de informações relacionadas aos documentos fiscais.</li>
<li>Emissão ou registro de documentos, conforme o escopo definido pelo projeto.</li>
<li>Consulta e recuperação de documentos.</li>
<li>Armazenamento estruturado dos dados.</li>
<li>Controle de status do documento.</li>
<li>Relatórios e filtros.</li>
<li>Integração por API, caso seja necessária e viável.</li>
<li>Controle de acesso e autenticação.</li>
<li>Integridade e segurança das informações.</li>
<li>Possibilidade de exportação ou geração de documentos, conforme o escopo.</li>
</ul>
<hr>
<h1>21. Contexto brasileiro</h1>
<p>O Portal da NF-e informa que o projeto nacional busca substituir a emissão em papel por documento fiscal eletrônico com validade jurídica garantida por assinatura digital e permitir acompanhamento das operações pelo Fisco.</p>
<p>No caso da NFS-e padrão nacional, o Governo Federal informa que o serviço permite emissão por meio de emissor web ou aplicativo e também oferece integração via API para ERPs.</p>
<p>Como o cenário fiscal brasileiro sofre atualizações, a aplicação acadêmica deve deixar claro se é uma simulação/gerenciamento para fins educacionais ou se pretende integração real com ambientes oficiais.</p>
<p>Uma integração fiscal real exige requisitos técnicos e regulatórios que vão além de um CRUD acadêmico.</p>
<hr>
<h1>22. Implicações para o sistema do projeto</h1>
<p>A partir da síntese realizada, podem ser formuladas algumas <strong>implicações de engenharia</strong> para o projeto.</p>
<p>É importante destacar que estas implicações são <strong>inferências derivadas da literatura</strong>, e não resultados medidos diretamente pelo corpus analisado.</p>

Evidência sintetizada | Requisito ou decisão candidata
-- | --
Necessidade de captura, consulta, armazenamento e relatório | O sistema deve registrar documentos, permitir consulta com filtros e manter histórico
Integração e compatibilidade são recorrentes | O sistema deve expor interfaces de integração documentadas e validar dados de entrada
Segurança, autenticidade e integridade são preocupações centrais | O sistema deve considerar autenticação, autorização, trilha de auditoria e validações de integridade
PMEs enfrentam custo, desconhecimento e mudança | A interface e os fluxos devem ser simples, com documentação e mensagens de erro claras
Pressão regulatória influencia adoção | Regras fiscais devem ser isoladas e versionáveis, evitando dependência espalhada pelo sistema


<hr>
<!-- notionvc: e1161b91-a96b-4f79-85cd-0bfb8aaf2761 --><!--EndFragment-->
# 23. Limitações da revisão

Esta revisão apresenta algumas limitações que devem ser consideradas na interpretação dos resultados:

1. A quantidade de resultados da Scopus não foi quantificada de forma confiável durante a execução.
2. Os números registrados para ACM, IEEE, SpringerLink e Google Acadêmico representam resultados brutos das buscas, e não estudos finais incluídos.
3. Os registros completos exportados das bases não foram disponibilizados para uma deduplicação e triagem exaustivas.
4. Portanto, a seleção complementar apresentada não permite alegar cobertura exaustiva de todos os resultados das bases.
5. As avaliações de qualidade baseadas apenas em metadados ou resumos devem ser confirmadas quando os textos completos estiverem disponíveis.
6. Não deve ser elaborado um fluxograma PRISMA com números de exclusão que não tenham sido efetivamente registrados.

Essas limitações não invalidam a síntese inicial, mas delimitam o alcance das conclusões.

---

# 24. Conclusão

A revisão realizada demonstra que os sistemas de notas fiscais eletrônicas estão inseridos em um contexto mais amplo de transformação digital, integração de informações e modernização dos processos fiscais.

A literatura analisada aborda não apenas a emissão de documentos, mas também aspectos relacionados à adoção, integração, segurança, armazenamento, automação, interoperabilidade, conformidade e gestão da informação.

Os estudos analisados também mostram que não existe uma única tecnologia obrigatória para o desenvolvimento desses sistemas. Diferentes combinações de linguagens, frameworks, bancos de dados, APIs e formatos de dados são utilizadas conforme o contexto de cada solução.

Para o projeto acadêmico, a principal contribuição da RSL é fornecer uma base para transformar o tema geral de "sistema de notas fiscais" em decisões concretas de projeto. A partir dos achados, o grupo poderá definir o escopo, os requisitos, os dados necessários, as funcionalidades e a arquitetura da aplicação de forma fundamentada, evitando que essas decisões sejam tomadas apenas por preferência pessoal.

---

# 25. Referências

[**Manter as referências já existentes, consolidando as duplicadas.**]

1. OLALEYE, S. A.; SANUSI, I. T.; DADA, O. A.; AGBO, F. J. *A bibliometric review of global visibility, impact and adoption of electronic invoicing: The past and the future*. Heliyon, v. 9, n. 3, e13726, 2023. DOI: 10.1016/j.heliyon.2023.e13726.
2. TIWARI, A. K.; MARAK, Z. R.; PAUL, J.; DESHPANDE, A. P. *Determinants of electronic invoicing technology adoption: Toward managing business information system transformation*. Journal of Innovation & Knowledge, v. 8, n. 3, 100366, 2023. DOI: 10.1016/j.jik.2023.100366.
3. HESAMI, S.; JENKINS, H.; JENKINS, G. P. *Digital Transformation of Tax Administration and Compliance: A Systematic Literature Review on E-Invoicing and Prefilled Returns*. Digital Government: Research and Practice, v. 5, n. 3, Article 18, 2024. DOI: 10.1145/3643687.
4. CEDILLO ORELLANA, I. P.; GARCÍA CLAVIJO, E. A.; CÁRDENAS DELGADO, J. D.; BERMEO ARPI, A. E. *A systematic literature review of electronic invoicing, platforms and notification systems*. IEEE Xplore, 2018.
5. JIMENEZ-ARCE, J.; POMA-JAPÓN, D. *Desarrollo de un sistema web para la gestión de envíos y facturación*. Revista Ingenio Global, v. 4, n. 2, p. 129-146, 2025. DOI: 10.62943/rig.v4n2.2025.346.
6. TUDOROIU, A.; GHEORGHE, A.-C.; DIACONU, E. *Automated Multi-Platform EDI Integration for B2B Retail: A Romanian Case Study on System Architecture, Implementation, and e-Factura Convergence*. Electronics, v. 15, n. 7, 1475, 2026. DOI: 10.3390/electronics15071475.
7. HAAG, S.; BORN, F.; KREUZER, S.; BERNIUS, S. *Organizational Resistance to E-Invoicing - Results from an Empirical Investigation among SMEs*. EGOV 2013 / Springer LNCS.
8. PENTTINEN, E.; HYYTIÄINEN, H. *The Adoption of Electronic Invoicing in Finnish Private and Public Organizations*. ECIS 2008.
9. CHEN, S.-C.; WU, C.-C.; MIAU, S. *Constructing an integrated e-invoice system: the Taiwan experience*. Transforming Government: People, Process and Policy, 2015. DOI: 10.1108/TG-09-2014-0043.
10. CUYLEN, A.; KOSCH, L.; BREITNER, M. H. *Why Are Electronic Invoice Processes Risky?* 2015.
11. CUYLEN, A.; KOSCH, L.; BREITNER, M. H. *Development of a maturity model for electronic invoice processes*. 2016. DOI: 10.1007/s12525-015-0206-x.
12. BRASIL. Receita Federal do Brasil. Portal da Nota Fiscal de Serviço eletrônica.
13. BRASIL. Portal da Nota Fiscal Eletrônica. Sobre a NF-e: objetivos do projeto e benefícios esperados.