**1. Realize a modelagem de domínio para o projeto;**

![Modelo de Domínio drawio](https://github.com/leticia-cyber/TG-Alone/assets/71861617/8ab45e6f-4684-487a-b92a-f6d060723546)

**2. Vocês podem utilizar qualquer uma das 3 formas de realizar a modelagem, inclusive usar mais de uma forma;**
Modelo de Domínio e UML, Associações  e Classes descritivas.

**3. Descreva como a modelagem foi realizada. Por exemplo, quais partes foram definidas usando padrões de análise e quais modificações foram realizadas; quais partes foram descritas tendo como base os casos de uso, etc.;**

Eu usei o inicio do sistema com base na modelagem, esse diagrama ilustra o login e agendamento, que são significativas neste domínio.

<html>
<body>
<!--StartFragment-->

Entidades/Conceitos | Descrição
-- | --
Cliente | Representa os clientes do salão de beleza.
Profissional de Manicure | Profissionais de manicure disponíveis.
Agendamento | Registro de um agendamento específico.
Horário Disponível | Horários em que um profissional está livre.
Aplicativo | O software usado pelos clientes para agendar manicures.
Secretária | A pessoa que anteriormente fazia agendamentos por telefone.
Salão de Beleza | O estabelecimento onde os serviços de manicure são oferecidos.


<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment-->

Atributos | Descrição
-- | --
Cliente | - ID do cliente
  | - Nome
  | - Email
  | - Senha (para login no aplicativo)
Profissional de Manicure | - ID do profissional
  | - Nome
  | - Especialidade (ex. unhas de gel, manicure básica, etc.)
Agendamento | - ID do agendamento
  | - Data e hora do agendamento
  | - Cliente associado
  | - Profissional de manicure associado
Horário Disponível | - ID do horário disponível
  | - Data e hora
  | - Profissional de manicure associado
Aplicativo | - Funcionalidades para pesquisa de profissionais e agendamento
Secretária | - Funções relacionadas ao gerenciamento de agendamentos por telefone
Salão de Beleza | - Localização
  | - Informações de contato


<!--EndFragment-->
</body>
</html>


<html>
<body>
<!--StartFragment-->

Relacionamentos | Descrição
-- | --
Cliente realiza Agendamento | Um cliente pode realizar vários agendamentos.
Profissional realiza Agendamento | Um profissional pode ter vários agendamentos.
Profissional tem Horários Disponíveis | Cada profissional tem um conjunto de horários disponíveis.
Aplicativo gerencia Agendamentos | O aplicativo é responsável pela gestão dos agendamentos.
Secretária gerencia Agendamentos | A secretária anteriormente gerenciava agendamentos por telefone.
Salão de Beleza tem Profissionais | O salão emprega os profissionais de manicure.


<!--EndFragment-->
</body>
</html>