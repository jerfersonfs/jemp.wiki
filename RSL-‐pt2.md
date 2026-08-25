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