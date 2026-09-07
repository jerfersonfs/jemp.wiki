<html>
<body>
<!--StartFragment--><h1>Insumos de Engenharia Derivados das Revisões</h1>
<blockquote>
<p><strong>Documento separado das revisões.</strong> Este material reúne inferências e decisões de engenharia derivadas dos resultados da RSL e do Snowballing. Ele não constitui evidência direta dos estudos e não deve ser utilizado como se fosse resultado de um estudo individual.</p>
</blockquote>
<hr>
<h3>1. Como usar este documento</h3>

Marcador | Significado
-- | --
Evidência de revisão | Tema recorrente identificado na RSL e/ou no Snowballing.
Inferência de engenharia | Possível decisão para o projeto, derivada dos temas identificados.
Decisão de engenharia | Decisão adotada pelo grupo considerando as evidências, o cliente, a equipe e as restrições do projeto.
Validação necessária | Decisão que ainda depende do cliente, da disciplina ou de requisitos externos/fiscais.


<hr>
<h1>2. Entradas para levantamento de requisitos</h1>

Evidência de revisão | Inferência de engenharia | Validação necessária
-- | -- | --
Captura, consulta, armazenamento e relatório são recorrentes em e-invoicing. | Considerar registro, consulta com filtros e histórico de documentos. | Definir quais tipos de documento serão apenas cadastrados, importados ou emitidos.
Visibilidade, atualização e histórico aparecem em sistemas de estoque. | Considerar produtos, saldo e movimentações registradas. | Definir unidades, estoque mínimo, ajustes, perdas, lotes e validade conforme o negócio.
Integração e compatibilidade são desafios recorrentes. | Separar pontos de integração de regras internas do sistema. | Definir se haverá integração real, importação manual ou apenas simulação acadêmica de NF-e.
Segurança, integridade e rastreabilidade são temas recorrentes. | Considerar controle de acesso, registro de ações e validações de dados. | Definir perfis de acesso, retenção, backup e responsabilidades do usuário.
Pequenos negócios enfrentam custo, falta de conhecimento e esforço de mudança. | Priorizar fluxos simples, mensagens compreensíveis e cadastro progressivo. | Validar com o dono do estabelecimento quais tarefas são mais frequentes e difíceis hoje.

<!-- notionvc: 1094da24-7edc-4d57-8492-e31b97ddaf80 --><!--EndFragment-->


<!--StartFragment--><h3>3. Hipótese de integração a validar</h3>
<blockquote>
<p>Esta hipótese resulta da síntese dos dois eixos; ela não é uma regra universal comprovada pela revisão.</p>
<p>Uma operação de compra, venda ou documento fiscal pode originar um movimento de estoque.</p>
<p>Um cancelamento, devolução ou correção deve preservar o histórico e pode exigir um movimento compensatório.</p>
<p>Um ajuste manual deve registrar motivo, data e responsável.</p>
<p>Antes de transformar essa hipótese em requisito, o grupo precisa confirmar com o cliente: quais operações realmente alteram o estoque, quando a alteração ocorre e quem pode corrigi-la.</p>
</blockquote>
<p>Isso continua sendo <strong>hipótese</strong>, não requisito fechado.</p>
<hr>
<h1>4. Decisões técnicas</h1>
<p>Aqui está a principal alteração.</p>
<h3>4.1 Stack definida</h3>

Camada | Tecnologia | Decisão
-- | -- | --
Backend | PHP | Adotado
Framework backend | Laravel | Adotado
Apresentação | Blade | Adotado
Frontend | HTML + CSS + JavaScript | Adotado
Banco de dados | MySQL | Adotado
Persistência | Eloquent ORM | Adotado
Comunicação externa | API/REST | Condicionada à necessidade de integração
Dados fiscais/estruturados | XML | Condicionado à necessidade de integração fiscal


<h3>4.2 Justificativa da escolha</h3>
<blockquote>
<p>A seleção tecnológica foi realizada considerando conjuntamente as evidências identificadas na RSL e no Snowballing, os requisitos levantados com o cliente, as competências da equipe, a curva de aprendizagem e o prazo disponível para desenvolvimento.</p>
<p>Para o backend, foi adotado <strong>PHP com Laravel</strong>, tecnologias identificadas na literatura e compatíveis com o desenvolvimento de uma aplicação web estruturada.</p>
<p>Para a camada de apresentação, foi adotado o <strong>Blade</strong>, sistema de templates integrado ao Laravel, juntamente com <strong>HTML, CSS e JavaScript</strong>. A decisão de não utilizar inicialmente um framework frontend independente, como React, considera o escopo do sistema, a familiaridade da equipe e a necessidade de reduzir a curva de aprendizagem e a complexidade durante o período de desenvolvimento.</p>
<p>Para persistência, foi adotado o <strong>MySQL</strong>, utilizando o <strong>Eloquent ORM</strong>, integrado ao Laravel.</p>
<p>Tecnologias como <strong>API/REST e XML</strong> permanecem condicionadas às necessidades de integração identificadas durante o levantamento de requisitos, não sendo consideradas obrigatórias apenas por terem sido encontradas na literatura.</p>
</blockquote>
<!-- notionvc: 301e73c5-e62c-4128-b979-e58bc390f2ca --><!--EndFragment-->
# 5. Por que essa stack foi escolhida?

> A escolha da stack não foi baseada exclusivamente na frequência das tecnologias encontradas na literatura. A literatura foi utilizada como fonte de evidências e possibilidades tecnológicas, enquanto a decisão final considerou também o contexto específico do projeto.
> 
> 
> O sistema será desenvolvido para um microempreendedor, com escopo voltado à gestão de notas fiscais e estoque, quantidade limitada de usuários e prazo aproximado de dois meses. A equipe também apresenta diferentes níveis de familiaridade com as tecnologias.
> 
> Dessa forma, optou-se por uma solução que permita desenvolvimento estruturado sem introduzir complexidade tecnológica desnecessária. O uso de Laravel permite centralizar a estrutura do backend e utilizar recursos integrados, como Blade e Eloquent, enquanto HTML, CSS e JavaScript permitem que a equipe desenvolva a interface sem a necessidade inicial de aprender um framework frontend adicional.
> 
> A arquitetura permanece aberta à introdução de outras tecnologias caso novos requisitos demonstrem sua necessidade.
>