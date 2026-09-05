## Tema do Sistema

O **Obra a Vista** é um sistema de gestão de obras de construção civil, voltado para construtoras, com o fim de resolver problemas de organização de registros da evolução da obra. Dessa forma, o “Obra a Vista” foi desenvolvido para facilitar o acompanhamento diário das obras e dos relatórios mensais.
A escolha da temática se dá através de uma complexidade encontrada no trabalho do meu irmão, ao realizar, em seu dia a dia, o registro das obras, no qual os mestres de obras registram as atividades no aplicativo WhatsApp.


## Descrição do Sistema
 
O** Obra a Vista **tem como finalidade facilitar o registro do dia a dia de uma obra para o mestre de obra, como também o acompanhamento do engenheiro. Por meio do sistema, o **engenheiro** terá as seguintes funcionalidades:

· Cadastrar novas obras;
· Cadastrar novos mestres de obra;
· Designar o mestre de obras responsável pela obra;
· Visualizar fotos e registros realizados pelo mestre de obras;
· Gerar relatórios do avanço da obra;
· Registrar a finalização ou a exclusão da obra;
· Consultar o histórico de uma obra.

O **mestre de obras** terá as seguintes funcionalidades:

· Visualizar as obras nas quais ele está registrado;
· Registrar fotos da obra;
· Registrar relatórios da obra.


## Impacto Esperado

Por meio deste aplicativo **Obra a Vista**, tem como pretensão facilitar o dia a dia de uma construtora, fornecendo uma forma simplificada de acompanhar as obras e gerar relatórios mensais.

## Requisitos Técnicos

As tecnologias utilizadas no desenvolvimento do **Obra a Vista** foram definidas com base nas exigências da disciplina, nas necessidades do projeto e na familiaridade da equipe com as ferramentas:
 
- **Docker e Docker Compose:** Garantem que o projeto rode em qualquer máquina sem necessidade de configurações manuais de ambiente.
- **PHP:** Linguagem principal do projeto, utilizada no padrão MVC orientado a objetos conforme exigido pela disciplina.
- **PHPUnit:** Utilizado para criação de testes unitários, garantindo que as regras de negócio do sistema funcionem corretamente.
- **Codeception:** Utilizado para testes de aceitação, validando os fluxos completos do sistema como login e agendamento de consultas.
- **Bootstrap:** Framework CSS que agiliza o desenvolvimento da interface, fornecendo componentes responsivos prontos.
- **MySQL:** Banco de dados relacional, adequado ao modelo do sistema que possui entidades e relacionamentos bem definidos.