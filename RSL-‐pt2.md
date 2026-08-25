<html>
<body>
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
</body>
</html>