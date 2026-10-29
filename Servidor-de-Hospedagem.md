# Servidor de Hospedagem

## **1. Objetivo**

Esta página documenta a infraestrutura utilizada para disponibilizar a aplicação JEMP, incluindo o ambiente de execução, a hospedagem, o banco de dados e os procedimentos de publicação.

## **2. Informações da Hospedagem**

- **Provedor:** a confirmar.
- **Plano contratado:** a confirmar.
- **Ambiente:** desenvolvimento, homologação ou produção, conforme a configuração adotada.
- **Sistema operacional do servidor:** a confirmar.
- **Domínio:** a confirmar.
- **Certificado HTTPS:** a confirmar.
- **Localização e região do servidor:** a confirmar.

## **3. Requisitos Técnicos**

A infraestrutura deverá ser compatível com as tecnologias efetivamente utilizadas no projeto:

- PHP, na versão compatível com o `composer.json`.
- Laravel, na versão definida pelas dependências do projeto.
- MySQL, conforme a configuração do ambiente.
- Composer para gerenciamento das dependências PHP.
- Node.js e npm para as ferramentas de frontend e compilação dos assets, quando necessários durante o processo de publicação.
- Servidor web compatível com a aplicação Laravel.

As versões e os requisitos definitivos devem ser conferidos nos arquivos de configuração e na documentação oficial das tecnologias.

## **4. Banco de Dados e Segurança**

A configuração do ambiente deverá considerar:

- Credenciais armazenadas em variáveis de ambiente.
- Arquivo `.env` fora do controle de versão.
- Acesso restrito ao banco de dados.
- Uso de HTTPS em ambientes acessíveis pela internet.
- Rotinas de backup e procedimentos de recuperação.
- Configuração adequada de permissões e logs.
- Separação entre ambientes de desenvolvimento e produção, quando aplicável.

## **5. Processo de Publicação**

O processo de implantação deverá documentar:

1. Preparação do servidor.
2. Instalação das dependências.
3. Configuração das variáveis de ambiente.
4. Configuração do banco de dados.
5. Execução das migrations necessárias.
6. Compilação dos arquivos frontend.
7. Configuração do servidor web e das permissões.
8. Verificação do funcionamento da aplicação.
9. Procedimentos de atualização e recuperação em caso de falha.

## **6. Pendências**

- [ ] Confirmar o provedor de hospedagem.
- [ ] Registrar o plano e os custos.
- [ ] Definir o domínio e o HTTPS.
- [ ] Documentar as versões do ambiente.
- [ ] Definir a política de backup.
- [ ] Registrar o procedimento real de implantação.

**Observação:** esta página apresenta os aspectos que devem ser documentados. Os itens acima não comprovam que a hospedagem ou a implantação já tenham sido configuradas.