1. Introdução
Nosso sistema trata-se da HealthPoint Clinic, um Sistema de Gestão de Clínicas Médicas (SGCM) baseado em aplicação web. Ele oferece um serviço de alto nível na elaboração de agendamentos e prontuários médicos digitais, garantindo que a clínica seja gerida com excelência, de forma regrada e organizada.

Através do perfil de Recepcionista, é possível gerir a parte logística da clínica, cadastrando e gerenciando pacientes, médicos e especialidades, assegurando uma melhoria contínua no empenho da gestão.

Já o Médico, por meio da plataforma, é capaz de analisar com maior precisão sua rotina através de uma agenda inteligente, além de registrar e acessar rapidamente o histórico e prontuário clínico de seus pacientes, facilitando e humanizando o atendimento.

Motivação: Escolhemos esse projeto para auxiliar e garantir a qualidade dos serviços de saúde por meio da tecnologia. O sistema automatiza o registro e a recuperação de informações essenciais para o funcionamento dos consultórios — um processo que, quando feito de forma manual e com arquivos físicos, impossibilita uma abordagem sistematizada e segura.

Pilares Funcionais:

Controle de Acesso: Gestão segura de usuários com perfis e permissões distintas (Médicos, Recepcionistas, Administradores).

Gestão Administrativa: Cadastro e manutenção de registros de pacientes e corpo clínico.

Fluxo de Atendimento: Agendamento de consultas com validação de choques de horário e registro de prontuários médicos exportáveis.

Logo e Telas do Sistema
Dashboard do Médico:


<img width="1918" height="902" alt="Dashboard do Médico" src="https://github.com/user-attachments/assets/5086f74b-f52d-45e1-bb5b-36782db80aae" />

Dashboard do Recepcionista:


<img width="1919" height="892" alt="Dashboard do Recepcionista" src="https://github.com/user-attachments/assets/9a6f7fa5-0680-4b5f-ac1c-eaca80f4f3ba" />

Página Inicial do Projeto:


<img width="1916" height="909" alt="Página Inicial" src="https://github.com/user-attachments/assets/2c8a1e90-88c8-4e4c-afd0-3e6df02b3ef7" />

Página de Login:


<img width="1919" height="910" alt="Login" src="https://github.com/user-attachments/assets/a264bb7f-d9a6-4323-93ed-b80d9f7c9728" />

2. Requisitos
Histórias de Usuário (Requisitos Funcionais)
SPRINT 1:

[US01] Como colaborador da clínica, quero fazer login no sistema para acessar funcionalidades específicas ao meu cargo. (Concluída)

SPRINT 2:

[US02] Como administrador, quero cadastrar outros usuários (médicos/recepcionistas) para que eles acessem o sistema. (Concluída)

[US03] Como recepcionista, quero cadastrar e editar dados de pacientes (nome, CPF, convênio) para manter o histórico atualizado. (Concluída)

[US04] Como administrador, quero definir permissões. (Concluída)

SPRINT 3:

[US05] Como recepcionista, quero buscar pacientes por nome ou CPF. (Concluída)

[US06] Como recepcionista, quero cancelar ou remarcar uma consulta. (Concluída)

[US07] Como administrador, quero cadastrar médicos e suas especialidades. (Concluída)

SPRINT 4:

[US08] Como médico, quero ver minha lista de pacientes do dia para organizar meu fluxo de trabalho. (Concluída)

[US09] Como médico, quero preencher e visualizar o histórico de prontuários dos pacientes e exportá-los em PDF. (Concluída)

Requisitos Não-Funcionais
Segurança: Senhas devem ser criptografadas nativamente pelo framework e o acesso às views deve ser protegido por @login_required e validação de grupos.

Confiabilidade de Dados: O sistema deve impedir agendamentos no mesmo horário para o mesmo médico e manter a integridade referencial no banco de dados.

Usabilidade: A interface deve ser responsiva e intuitiva, utilizando o framework Bootstrap.

Persistência (Nuvem): O banco de dados deve ser relacional (PostgreSQL) e hospedado em nuvem utilizando o serviço Supabase.

3. Gestão do Projeto
A metodologia utilizada para construir o software foi o Scrum, focada em entregas iterativas e incrementais, diretamente orientadas pelas sprints do projeto.

Papéis da Equipe
Vitor Eduardo Gonçalves Dumon: Product Owner (PO) e Desenvolvedor

Nicolas Honorato Lima: Supervisor de Banco de Dados e Auxiliar de Back-End

Daniel Vilano Soares: [Definir papel, ex: Desenvolvedor Front-End / Scrum Master]

Gustavo Henrique Venâncio Meirelles de Souza: [Definir papel]

Heitor Teixeira de Menezes: [Definir papel]

Números do Projeto
Total de Sprints: 4

Data de Kick-OFF: [Inserir Data]

Cerimônias Realizadas: Realizamos Sprint Plannings no início de cada ciclo, Dailys [diárias/semanais] via [Discord/WhatsApp/Teams] para acompanhamento de impedimentos, e Sprint Reviews para validar as entregas.

Análise de Transbordos e Backlog
Durante o desenvolvimento, observamos o transbordo de algumas tarefas técnicas complexas. Por exemplo, o tratamento de fuso horário (Timezones) nos agendamentos de consultas e a configuração da exportação de prontuários em PDF exigiram mais esforço do que o planejado inicialmente, transbordando da Sprint 3 para a Sprint 4.

O Backlog Inicial previa apenas o CRUD básico e agendamentos simples. Contudo, o Backlog Final se mostrou mais robusto, incluindo a funcionalidade extra de geração de documentos em PDF (xhtml2pdf) e a integração de dados dinâmicos no dashboard, mostrando que a equipe se adaptou bem às necessidades do produto.

[DICA: Adicione aqui os prints dos gráficos Burndown e do quadro do Jira/Trello]

4. Análise e Projeto de Software
Projeto Arquitetural e Banco de Dados
O projeto segue o padrão de Arquitetura MVT (Model-View-Template), nativo do Django, integrado a um banco de dados PostgreSQL hospedado na nuvem via Supabase.

Model (Camada de Dados): Classes Python que mapeiam as tabelas do Supabase. Como o banco de dados foi modelado e gerenciado de forma externa no Supabase, utilizamos a propriedade managed = False nas classes Meta do Django. Isso abstrai a criação de tabelas do ORM do Django, mantendo a responsabilidade estrutural no banco em nuvem.

View (Camada de Lógica): Funções que processam requisições, aplicam as regras de negócio (como a validação de choques de horário nas consultas), realizam transações seguras no banco de dados e repassam o contexto.

Template (Camada de Apresentação): Arquivos HTML combinados com a linguagem de template do Django para exibição dinâmica de dados ao usuário.

Propriedades e Princípios de Projeto
Abstração e Integridade (Transações Atômicas): Utilizamos a abstração do banco de dados para garantir a integridade dos cadastros complexos. Ao criar um Médico, usamos transaction.atomic() para garantir que o Usuário de Login e o Médico sejam criados simultaneamente ou não sejam criados caso ocorra um erro, evitando dados órfãos.

Python

with transaction.atomic():
    user = User.objects.create_user(...)
    user.groups.add(grupo_medicos)
    medico = form.save(commit=False)
    medico.usuario_medico = user
    medico.save()
Princípio de Responsabilidade Única (SRP): Cada View do projeto possui uma única responsabilidade. A geração de PDFs, por exemplo, foi isolada em uma função específica (exportar_prontuario_pdf) utilizando a biblioteca xhtml2pdf, sem misturar sua lógica com as views de renderização de telas comuns.

Separação de Preocupações: Uso de formulários distintos (MedicoForm e MedicoEditForm) para lidar com regras diferentes na hora da criação (que exige senha) e da edição (que atualiza dados dinamicamente sem exigir a senha novamente).

5. Conclusão
Lições Aprendidas
O trabalho em equipe orientado pelo Scrum proporcionou um contato profundo com as dinâmicas do mercado de TI. Aprendemos a importância do versionamento de código, da divisão justa de tarefas e, tecnicamente, consolidamos nossos conhecimentos no framework Django, segurança de rotas e manipulação de consultas (QuerySets) complexas (como o uso de Q objects para buscas inteligentes e select_related para otimização de consultas no banco de dados).

Dificuldades Encontradas
Integração com Banco de Dados Legado/Externo: A configuração do ORM do Django com o PostgreSQL no Supabase, gerenciando chaves primárias e relacionamentos (models.DO_NOTHING e managed = False), gerou desafios iniciais de erros de integridade (IntegrityError).

Tratamento de Datas e Fusos Horários: Lidar com alertas de fuso horário (naive datetime vs aware datetime) e formatar a conversão entre os inputs HTML5 (datetime-local) e as queries no banco de dados exigiu bastante pesquisa e refatoração.

Geração de Relatórios: A conversão de HTML para PDF exigiu a criação de layouts em CSS puro, contornando a incompatibilidade do motor xhtml2pdf com frameworks modernos como o Bootstrap.