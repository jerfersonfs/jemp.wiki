<html>
<body>
<!--StartFragment--><html><head></head><body><h1><span>Banco de Dados — JEMP</span></h1><h2><strong><span>1. Arquitetura do Banco de Dados</span></strong></h2><p><span>O sistema JEMP utiliza uma arquitetura de persistência relacional baseada no </span><strong><span>MySQL</span></strong><span>, integrada ao backend desenvolvido em PHP com Laravel por meio do </span><strong><span>Eloquent ORM</span></strong><span>.</span></p><p><span>A camada de persistência é responsável por armazenar, consultar e relacionar as informações utilizadas pelos módulos de produtos, estoque, movimentações e notas fiscais.</span></p><p><span>A modelagem deve garantir:</span></p><ul><li><p><span>Integridade referencial entre as entidades.</span></p></li><li><p><span>Consistência dos saldos de estoque.</span></p></li><li><p><span>Rastreabilidade das movimentações.</span></p></li><li><p><span>Redução de redundância dos dados.</span></p></li><li><p><span>Eficiência nas consultas.</span></p></li><li><p><span>Segurança no acesso e na alteração dos registros.</span></p></li><li><p><span>Capacidade de evolução do esquema por meio de migrations versionadas.</span></p></li></ul><h3><strong><span>1.1. Tecnologias</span></strong></h3>
Componente | Tecnologia | Responsabilidade
-- | -- | --
SGBD | MySQL | Armazenamento relacional
Backend | PHP | Execução da lógica de negócio
Framework | Laravel | Organização da aplicação e acesso aos dados
ORM | Eloquent | Mapeamento objeto-relacional
Definição do esquema | Laravel Migrations | Criação e evolução das tabelas
Consultas | SQL / Eloquent Query Builder | Recuperação e manipulação de dados
Testes | PHPUnit | Validação automatizada do comportamento da aplicação

<p><span>Esses índices são sugestões e não devem ser adicionados automaticamente sem avaliar a estrutura real, os índices existentes e os padrões de consulta.</span></p><p><span>Índices aceleram leituras, mas aumentam o custo de escrita e armazenamento. A otimização deve ser apoiada por medições e análise de consultas, incluindo </span><code><span>EXPLAIN</span></code><span> quando necessário.</span></p><h2><strong><span>8. Transações e Consistência do Estoque</span></strong></h2><p><span>As operações que alteram vários registros relacionados devem utilizar transações para impedir estados parcialmente atualizados.</span></p><p><span>Por exemplo, uma transferência entre dois barracões precisa assegurar que a saída da origem e a entrada no destino sejam confirmadas conjuntamente.</span></p><p><span>Fluxo conceitual:</span></p><ol start="1"><li><p><span>Iniciar uma transação.</span></p></li><li><p><span>Bloquear ou proteger os registros de saldo necessários contra atualizações concorrentes.</span></p></li><li><p><span>Validar a disponibilidade e as regras da operação.</span></p></li><li><p><span>Registrar a movimentação e seus itens.</span></p></li><li><p><span>Atualizar os saldos de origem e destino.</span></p></li><li><p><span>Confirmar a transação.</span></p></li><li><p><span>Reverter todas as alterações em caso de falha.</span></p></li></ol><p><span>No Laravel, esse fluxo pode ser implementado com </span><code><span>DB::transaction()</span></code><span>. Para evitar condições de corrida, deve-se avaliar o uso de </span><code><span>lockForUpdate()</span></code><span> dentro da transação e manter uma ordem consistente de bloqueio dos registros.</span></p><p><span>A política para estoque negativo deve ser explícita. Não basta consultar o saldo antes de atualizar, pois outra operação concorrente pode alterá-lo entre a leitura e a gravação.</span></p><h2><strong><span>9. Migrations e Eloquent ORM</span></strong></h2><h3><strong><span>9.1. Migrations</span></strong></h3><p><span>As migrations versionam a evolução do esquema do banco de dados e permitem recriar a estrutura de forma controlada.</span></p><p><span>Comandos comuns:</span></p><pre><code><span>php artisan make:migration create_products_table
php artisan make:migration create_warehouses_table
php artisan make:migration create_stocks_table
php artisan migrate
php artisan migrate:status</span></code></pre><p><span>As migrations devem ser organizadas de acordo com as dependências entre as tabelas. As tabelas referenciadas precisam ser criadas antes das tabelas que possuem chaves estrangeiras para elas.</span></p><p><span>Em ambientes de produção, alterações devem seguir procedimentos controlados de implantação e backup. O comando </span><code><span>migrate:fresh</span></code><span> apaga todas as tabelas e não deve ser utilizado em um banco com dados que precisam ser preservados.</span></p><h3><strong><span>9.2. Exemplo de Migration</span></strong></h3><p><span>O exemplo a seguir demonstra a criação de uma tabela de saldos. É uma referência de implementação, não uma reprodução de uma migration já existente no projeto.</span></p><pre><code><span>&lt;?php

use Illuminate\Database\Migrations\Migration;
use Illuminate\Database\Schema\Blueprint;
use Illuminate\Support\Facades\Schema;

return new class extends Migration
{
    public function up(): void
    {
        Schema::create('stocks', function (Blueprint $table) {
            $table-&gt;id();

            $table-&gt;foreignId('product_id')
                -&gt;constrained('products')
                -&gt;restrictOnDelete();

            $table-&gt;foreignId('warehouse_id')
                -&gt;constrained('warehouses')
                -&gt;restrictOnDelete();

            $table-&gt;unsignedInteger('quantity')-&gt;default(0);

            $table-&gt;timestamps();

            $table-&gt;unique(
                ['product_id', 'warehouse_id'],
                'stocks_product_warehouse_unique'
            );
        });
    }

    public function down(): void
    {
        Schema::dropIfExists('stocks');
    }
};</span></code></pre><p><span>Esse exemplo pressupõe que as tabelas </span><code><span>products</span></code><span> e </span><code><span>warehouses</span></code><span> já existam. Também pressupõe quantidades inteiras não negativas; a decisão deve ser revista se o negócio exigir unidades fracionárias ou saldos negativos autorizados.</span></p><h3><strong><span>9.3. Models Eloquent</span></strong></h3><p><span>Os models representam as entidades utilizadas pela aplicação e podem definir seus relacionamentos.</span></p><p><span>Exemplo ilustrativo:</span></p><pre><code><span>&lt;?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Stock extends Model
{
    protected $fillable = [
        'product_id',
        'warehouse_id',
        'quantity',
    ];

    public function product(): BelongsTo
    {
        return $this-&gt;belongsTo(Product::class);
    }

    public function warehouse(): BelongsTo
    {
        return $this-&gt;belongsTo(Warehouse::class);
    }
}</span></code></pre><p><span>O uso de </span><code><span>$fillable</span></code><span> deve ser acompanhado de validação dos dados recebidos. Campos de saldo não devem ser atualizados livremente por requisições sem autorização e aplicação das regras de movimentação.</span></p><h2><strong><span>10. Segurança e Controle de Acesso</span></strong></h2><p><span>A segurança do banco de dados deve considerar:</span></p><ul><li><p><span>Credenciais armazenadas em variáveis de ambiente.</span></p></li><li><p><span>Usuário de banco com privilégios mínimos necessários.</span></p></li><li><p><span>Consultas parametrizadas ou construídas por mecanismos seguros do Laravel.</span></p></li><li><p><span>Validação dos dados antes da persistência.</span></p></li><li><p><span>Controle de autorização no backend.</span></p></li><li><p><span>Proteção das operações críticas de estoque.</span></p></li><li><p><span>Registro de operações relevantes.</span></p></li><li><p><span>Backups protegidos e procedimentos de restauração testados.</span></p></li></ul><p><span>A autenticação de usuários não substitui a autorização. Cada operação sensível deve verificar se o usuário possui permissão para executá-la.</span></p><h2><strong><span>11. Auditoria e Histórico</span></strong></h2><p><span>As movimentações confirmadas devem preservar informações suficientes para reconstruir o histórico operacional.</span></p><p><span>Recomenda-se avaliar o registro de:</span></p><ul><li><p><span>Tipo da operação.</span></p></li><li><p><span>Data e hora.</span></p></li><li><p><span>Produtos e quantidades envolvidos.</span></p></li><li><p><span>Local de origem e destino, quando aplicável.</span></p></li><li><p><span>Usuário responsável, quando identificado.</span></p></li><li><p><span>Motivo de ajustes ou correções.</span></p></li><li><p><span>Referência à operação ou ao documento relacionado.</span></p></li></ul><p><span>Cancelamentos e correções devem seguir regras explícitas de negócio. Em operações já confirmadas, um registro compensatório pode ser mais adequado do que modificar ou apagar silenciosamente o histórico.</span></p><p><span>A necessidade de tabelas de auditoria adicionais deve ser definida conforme os requisitos de rastreabilidade.</span></p><h2><strong><span>12. Backup, Recuperação e Ambientes</span></strong></h2><p><span>A estratégia de manutenção deve incluir:</span></p><ul><li><p><span>Frequência e retenção dos backups.</span></p></li><li><p><span>Proteção dos arquivos de backup.</span></p></li><li><p><span>Controle de acesso às cópias.</span></p></li><li><p><span>Procedimentos de recuperação.</span></p></li><li><p><span>Testes periódicos de restauração.</span></p></li><li><p><span>Separação das configurações de desenvolvimento e produção.</span></p></li><li><p><span>Uso de migrations para controlar mudanças no esquema.</span></p></li></ul><p><span>A política definitiva deve considerar a criticidade dos dados, o volume de operações e os recursos disponíveis para hospedagem.</span></p><h2><strong><span>13. Testes de Banco de Dados</span></strong></h2><p><span>Os testes devem verificar o comportamento da persistência e a integridade das regras de negócio.</span></p><p><span>Casos importantes incluem:</span></p><ul><li><p><span>Cadastro e consulta de produtos.</span></p></li><li><p><span>Criação e consulta de saldos por local.</span></p></li><li><p><span>Rejeição de referências inexistentes.</span></p></li><li><p><span>Prevenção de saldos duplicados para o mesmo produto e local.</span></p></li><li><p><span>Atualização consistente do estoque após movimentações.</span></p></li><li><p><span>Reversão de uma operação quando ocorre uma falha.</span></p></li><li><p><span>Tratamento de operações concorrentes.</span></p></li><li><p><span>Prevenção de documentos duplicados conforme as regras definidas.</span></p></li><li><p><span>Aplicação correta de migrations.</span></p></li><li><p><span>Verificação dos relacionamentos entre models.</span></p></li></ul><p><span>O PHPUnit pode ser utilizado para testes automatizados. Testes de integração devem ser executados em um banco isolado, sem comprometer dados de produção.</span></p><h2><strong><span>14. Pendências Técnicas</span></strong></h2><ul><li><span><input></span><div><p><span>Conferir o esquema real nas migrations e nos models.</span></p></div></li><li><span><input></span><div><p><span>Confirmar os nomes e os tipos das colunas.</span></p></div></li><li><span><input></span><div><p><span>Definir e documentar as chaves estrangeiras.</span></p></div></li><li><span><input></span><div><p><span>Elaborar o diagrama entidade-relacionamento (DER).</span></p></div></li><li><span><input></span><div><p><span>Confirmar a regra de saldo por produto e local.</span></p></div></li><li><span><input></span><div><p><span>Definir as regras de transferência, ajuste, cancelamento e devolução.</span></p></div></li><li><span><input></span><div><p><span>Avaliar índices com base nas consultas reais.</span></p></div></li><li><span><input></span><div><p><span>Confirmar a estrutura dos documentos fiscais e seus itens.</span></p></div></li><li><span><input></span><div><p><span>Verificar se o módulo de contas a receber está implementado.</span></p></div></li><li><span><input></span><div><p><span>Documentar os procedimentos de backup e recuperação.</span></p></div></li><li><span><input></span><div><p><span>Registrar os testes automatizados existentes.</span></p></div></li></ul><h2><strong><span>15. Considerações Finais</span></strong></h2><p><span>O banco de dados da JEMP deve oferecer uma base consistente e segura para as informações utilizadas pela aplicação. A modelagem relacional, as restrições de integridade, as transações e a rastreabilidade são elementos importantes para manter a confiabilidade do estoque e dos registros operacionais.</span></p><p><span>A documentação técnica definitiva deverá refletir o esquema efetivamente implementado, preservando a distinção entre decisões confirmadas, propostas de engenharia e requisitos que ainda dependem de validação.</span></p></body></html><!--EndFragment-->
</body>
</html>