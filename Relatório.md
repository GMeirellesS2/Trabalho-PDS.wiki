**1.Introdução:**

Nosso sistema trata-se da HealthPoint Clinic, que é um Sistema de Gestão de Clínicas Médicas (SGCM) por aplicação web, que promete oferecer um serviço de alto nível na elaboração de agendamentos e prontuários médicos digitais, garantindo que a sua clínica de atendimentos médicos possa ser gerida por excelência e de forma regrada e organizada.

Através da escolha do usuário como recepcionista, será possível gerir a parte logística da clínica, ao escolher gerenciar os pacientes, médicos, ou especialidades, de acordo com determinadas especialidades, assegurando uma melhoria no empenho da gestão.

Já o médico, por meio da plataforma, será capaz de analisar com maior precisão as consultas, através de uma agenda que filtra as consultas pelas datas das consultas, além disso, uma aba que informa os pacientes também está disponível para o médico, a fim de facilitar o atendimento.

Escolhemos esse projeto justamente para auxiliar a garantia da qualidade e execução dos serviços de atendimento médico hoje em dia por meio do uso da tecnologia, ao automatizar todo o procedimento de registar e recuperar informações essenciais para o mantenimento das operações nos consultórios, o que antes era integralmente feito por meio do uso de documentos ou arquivos físicos, impossibilitando uma abordagem sistematizada e segura.

O sistema foca em três pilares funcionais:

         i)Controle de Acesso: Gestão Segura de usuários com perfis distintos.
        ii)Gestão Administrativa: Cadastro e manutenção de registros de pacientes e corpo clínico.
       iii)Fluxo de Atendimento: Agendamento de consultas e registros básicos de prontuários médicos.

Segue abaixo a logo da HealthPoint Clinic:
<br>
<br>
<br>
<img width="567" height="149" alt="image" src="https://github.com/user-attachments/assets/b94c0bb3-05fa-4661-99f4-48c0aab7c098" />
<br>
<br>
<br>
Segue abaixo algumas prints do sistema:

<img width="1918" height="902" alt="image" src="https://github.com/user-attachments/assets/5086f74b-f52d-45e1-bb5b-36782db80aae" />

_Dashboard do Médico_
<br>
<br>
<br>
<img width="1919" height="892" alt="image" src="https://github.com/user-attachments/assets/9a6f7fa5-0680-4b5f-ac1c-eaca80f4f3ba" />
_Dashboard do Recepcionista_
<br>
<br>
<br>
<img width="1916" height="909" alt="image" src="https://github.com/user-attachments/assets/2c8a1e90-88c8-4e4c-afd0-3e6df02b3ef7" />
_Página Inicial do Projeto_
<br>
<br>
<br>
<img width="1919" height="910" alt="image" src="https://github.com/user-attachments/assets/a264bb7f-d9a6-4323-93ed-b80d9f7c9728" />
_Página de Login_
<br>
<br>
<br>

---

**2.Requisitos:**

Abaixo seguem as histórias do projeto:

<u>SPRINT 1:</u>

1.1. Como colaborador da clínica, quero fazer login no sistema para acessar funcionalidades específicas ao meu cargo. (Concluída)

<img width="1600" height="767" alt="image" src="https://github.com/user-attachments/assets/8a2db474-17d1-4647-8826-f8eaea19cec2" />

<img width="1600" height="695" alt="image" src="https://github.com/user-attachments/assets/407fc606-8267-44b6-aba3-fe588f3d7ba1" />



<u>SPRINT 2:</u>

2.1. Como administrador, quero cadastrar outros usuários (médicos/recepcionistas) para que eles acessem o sistema. (Concluída)

2.2. Como recepcionista, quero cadastrar e editar dados de pacientes (nome, CPF, convênio) para manter o histórico atualizado. (Concluída)

2.3. Como administrador, quero definir permissões. (Concluída)

<img width="1600" height="832" alt="image" src="https://github.com/user-attachments/assets/c0688a48-34f0-4790-bc30-ab4b855846af" />


<img width="1600" height="775" alt="image" src="https://github.com/user-attachments/assets/5a6ebc4e-d60d-4a7c-9edd-37b9078679e8" />


<u>SPRINT 3:</u>

3.1. Como recepcionista, quero buscar pacientes por nome ou CPF. (Concluída)

3.2. Como recepcionista, quero cancelar ou remarcar uma consulta. (Concluída)

3.3. Como administrador, quero cadastrar médicos e suas especialidades. (Concluída)

<img width="1600" height="625" alt="image" src="https://github.com/user-attachments/assets/13b0e359-2f29-4e2b-b25c-20c2e5bd7b13" />



<img width="1600" height="729" alt="image" src="https://github.com/user-attachments/assets/acdf962d-c0f0-4d79-bc51-60ab28972e6e" />


<u>SPRINT 4:</u>

4.1. Como médico, quero ver minha lista de pacientes do dia para organizar meu fluxo de trabalho. (Concluída)

<img width="1600" height="855" alt="image" src="https://github.com/user-attachments/assets/6ba768e5-fbb1-4ea8-bf14-792a20c7cef7" />



<img width="1600" height="769" alt="image" src="https://github.com/user-attachments/assets/2692d10c-2e43-44e2-85ee-b49f09a3cc9c" />

<br>
Requisitos não funcionais
"Os requisitos não-funcionais do sistema HealthPoint Clinic foram definidos para garantir a segurança, eficiência e usabilidade da aplicação. No quesito segurança, o software utiliza a criptografia nativa do framework Django para o armazenamento de senhas e implementa um controle de acesso rigoroso baseado em perfis (Médicos, Recepcionistas e Administradores) através de decoradores de sessão e verificação de grupos. Para assegurar a integridade e confiabilidade dos dados, a aplicação faz uso de transações atômicas no banco de dados relacional em nuvem (PostgreSQL integrado via Supabase) e validações lógicas de concorrência, impedindo o choque de horários em agendamentos médicos. Em termos de desempenho, as requisições ao banco foram otimizadas com métodos como o select_related para mitigar gargalos de carregamento. Por fim, a usabilidade é sustentada por uma interface web responsiva e padronizada, permitindo uma navegação fluida, enquanto a capacidade de exportação de prontuários em PDF oferece praticidade e portabilidade documental para o corpo clínico."


---

**3.Gestão de Projeto:**

A metodologia utilizada para construir o software foi o Scrum, focado em entregas de atribuições iterativas e incrementais, diretamente orientadas pelas sprints do projeto.

Sobre a participação dos integrantes:

Daniel Vilano Soares: 
<br>
Gustavo Henrique Venâncio Meirelles de Souza:
<br>
Heitor Teixeira de Menezes:
<br>
Nicolas Honorato Lima: Supervisor do Banco de Dados do Projeto / Auxiliar de Back End
<br>
Vitor Eduardo Gonçalves Dumon: PO
<br>

Sobre os detalhes do projeto:

Total de Sprints: 4
<br>Data de Kick-OFF: 05/01/2026
<br>Cerimônias: Frequências de Reuniões Semanais.
<br>Gráficos Burndown: 


Backlog Inicial:


Backlog Final:

---

**4.Análise e Projeto do Software:**

O projeto seguirá o padrão de Arquitetura Simplificada MVT(Model-View-Template), que é o padrão arquitetural padrão do Django:

1) Model(Camada de Dados): Definição das tabelas do banco de dados, utilizando ORM do Django.
2) View(Camada de Lógica): Função ou classes em Python que processam as requições do usuário, buscam dados no Model e decidem qual template renderizar.
3) Template(Camada de Apresentação): Arquivos HTML que exibem dados ao usuário.

<img width="1200" height="550" alt="image" src="https://github.com/user-attachments/assets/259500eb-a5da-44bd-b244-3c42a95e1859" />


Sobre os módulos, teremos:

1) Project Core: Núcleo principal do projeto, define todo o projeto Django.
2) Aplicações de Sistema: contém os elementos necessários para integrar o padrão arquitetural, além do painel administrativo.
3) Migrações do Banco de Dados: responsável pelo versionamento do banco de dados.
4) Templates: compõem a interface do usuário.
5) Arquivos Estáticos: integrados diretamente aos templates.
6) Arquivos Python: usados pelo python.
            
<u>Propriedades Usadas:</u>

* Abstração: uso de extensões do Django para implementação, ignorando seus detalhes secundários e focando na aplicação necessária.<br>
  Exemplo:
<img width="685" height="580" alt="image" src="https://github.com/user-attachments/assets/676c4f3b-be7b-420b-afe7-001b46255398" />

* Integridade Conceitual: divisão coerente das camadas de aplicação do projeto de acordo com a arquitetura correta.<br>
  Exemplo:
<img width="153" height="199" alt="image" src="https://github.com/user-attachments/assets/2682c65f-e65d-4d19-8a2b-610b9737335a" />

* Coesão: nenhuma classe que empenhasse um papel diferente do habitual foi criada, a divisão de tarefas conforme especificado.<br>

<u>Princípios Usados:</u>

* Princípio de Responsabilidade Única: cada classe em cada programa do projeto empenhou uma só função.
  Exemplo: 
<img width="802" height="367" alt="image" src="https://github.com/user-attachments/assets/cebe639d-0127-4c27-9acb-39020f8aad7f" />

---

**5.Conclusão:**

Por fim, o grupo aprendeu muito sobre como funciona um trabalho orientado pelo procedimento de criação de software "Scrum", criando um contato maior com o mercado de trabalho da T.I.

Lições Aprendidas
O trabalho em equipe orientado pelo Scrum proporcionou um contato profundo com as dinâmicas do mercado de TI. Aprendemos a importância do versionamento de código, da divisão justa de tarefas e, tecnicamente, consolidamos nossos conhecimentos no framework Django, segurança de rotas e manipulação de consultas (QuerySets) complexas (como o uso de Q objects para buscas inteligentes e select_related para otimização de consultas no banco de dados).

Dificuldades Encontradas
Integração com Banco de Dados Legado/Externo: A configuração do ORM do Django com o PostgreSQL no Supabase, gerenciando chaves primárias e relacionamentos (models.DO_NOTHING e managed = False), gerou desafios iniciais de erros de integridade (IntegrityError).

Tratamento de Datas e Fusos Horários: Lidar com alertas de fuso horário (naive datetime vs aware datetime) e formatar a conversão entre os inputs HTML5 (datetime-local) e as queries no banco de dados exigiu bastante pesquisa e refatoração.

Geração de Relatórios: A conversão de HTML para PDF exigiu a criação de layouts em CSS puro, contornando a incompatibilidade do motor xhtml2pdf com frameworks modernos como o Bootstrap. 

  












