
**• Crie um diagrama de sequência de projeto, considerando o caso de uso principal do sistema.**

**• Aplique padrões GRASP para definir adequadamente responsabilidades aos objetos.**

**• Descreva como os padrões foram aplicados e o motivo de sua utilização.**

![Tg4 drawio](https://github.com/leticia-cyber/TG-Alone/assets/71861617/dad4cbd4-0bdb-4413-83e0-013bcd2548a7)

**Aplicação de padrões GRASP**

Os seguintes padrões GRASP foram aplicados para definir adequadamente responsabilidades aos objetos:

- **Especialista na Informação -** (**Information Expert):** O objeto **Salão** é o responsável por armazenar as informações sobre os profissionais de manicure e seus horários disponíveis.
- **Criador -** (**Creator):** O objeto **App** é o responsável por criar novos objetos, como o objeto **Cliente**.
- **Acoplamento Baixo -** (**Low Coupling):** Os objetos **Cliente** e **App** são acoplados de forma fraca, pois o objeto **App** não depende diretamente do objeto **Cliente** para obter as informações do cliente.
- **Coesão Alta - (High Cohesion):** Os objetos **Cliente** e **App** são coesos, pois todos os métodos do objeto **App** estão relacionados ao agendamento de manicure.

---

- **Herança:** O objeto **Cliente** herda de uma classe abstrata de usuário, o que garante que todos os clientes tenham as mesmas características e comportamentos básicos.
- **Polimorfismo:** O objeto **App** pode ser usado para agendar diferentes tipos de serviços, o que garante que o sistema seja flexível e possa ser adaptado a novas necessidades.
- **Abstração:** O sistema foi projetado de forma abstrata, o que permite que ele seja facilmente reutilizado em outros sistemas.


## TG4 _ Refeito 


![TG4-Refeito drawio](https://github.com/leticia-cyber/TG-Alone/assets/71861617/d9a7b187-8ac4-4161-8b62-f48fa90e73d0)

Padrões GRASP Aplicados:

Controller (Controlador): O controle da interação entre a interface do cliente e o sistema é atribuído a um controlador, representado pela entidade "Sistema". Ele recebe os pedidos do cliente e coordena as ações necessárias.

Information Expert (Especialista em Informação): A classe "Sistema" é escolhida para criar instâncias de agendamentos e coordenar as verificações de disponibilidade, pois ela possui as informações necessárias para realizar essas tarefas.

Creator (Criador): Foi identificada a necessidade de criar uma instância de agendamento quando o cliente solicita um agendamento. Assim, a responsabilidade de criar essa instância é atribuída à classe "Sistema".


## Refeito Novamente 
![TG4_Refeito-1 drawio](https://github.com/leticia-cyber/TG-Alone/assets/71861617/b0a9444b-0f47-42dd-8f7e-54cb6a69ac61)

**Controller** (Controlador): O controle da interação entre a interface do cliente e o sistema é atribuído a um controlador, representado pela entidade "Sistema". Ele recebe os pedidos do cliente e coordena as ações necessárias.

**Information Expert** (Especialista em Informação): A classe "TelaAgendamento" é escolhida para criar instâncias de agendamentos e coordenar as verificações de disponibilidade, pois ela possui as informações necessárias para realizar essas tarefas.

**Creator** (Criador): Foi identificada a necessidade de criar uma instância de agendamento quando o cliente solicita um agendamento. Assim, a responsabilidade de criar essa instância é atribuída à classe "TelaAgendamento".
