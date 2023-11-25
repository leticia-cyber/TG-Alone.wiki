**Uso do diagrama de componentes para representar módulos/componentes do sistema.**

• Elabore uma visão de alto nível do sistema do projeto, utilizando o diagrama de componentes. Descreva o motivo de um componente estar conectado a outro.

• Atualizar a Wiki do projeto com o novo artefato.

![TG5_Modularicacao drawio](https://github.com/leticia-cyber/TG-Alone/assets/71861617/a6c48cc8-2df3-4c1d-8541-eab9f21e05ac)


O componente **Gerenciamento Cliente** representa a interface do aplicativo, que precisa acessar o componente **Autenticador de cliente** para ter acesso ao **Gerenciamento do salão** para poder solicitar o **Gerenciamento de agendamento**.

O componente **Servidor do salão** gerencia a lógica de negócios e as funcionalidades do sistema e é responsável por processar as solicitações dos clientes, o componente **API** fornece uma interface para o aplicativo cliente interagir com o banco de dados, ja o componente **Banco de dados** armazena as informações sobre os profissionais de manicure, seus horários de atendimentos disponíveis, e os agendamentos realizados..

## TG5_Refeito
***

![TG5_Refeito drawio](https://github.com/leticia-cyber/TG-Alone/assets/71861617/cfe95674-7bfe-4883-a38c-89b639eac8f0)

O componente **Gerenciamento Cliente** representa a interface do aplicativo, que precisa acessar o componente **Autenticador de cliente** que acessa o **Banco de Dados** para obeter infomações e guardar.

O componente **Gerenciamento do Cliente** acessa **Gerenciamento de agendamento** que seleciona um profissionais e seu horario disponíveis.

O componente **Servidor do salão** gerencia a lógica de negócios e as funcionalidades do sistema e é responsável por processar as solicitações dos clientes,e passa para o **Gerenciamento de Salão** e guarda o agendamento.