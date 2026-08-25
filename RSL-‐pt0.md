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
</body>
</html>