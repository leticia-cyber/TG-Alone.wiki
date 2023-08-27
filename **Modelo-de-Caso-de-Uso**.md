

- **2. Descrição Resumida do Caso de Uso:**
    
    UC001 - Cadastrar Horários
    
    O caso de uso inicia-se quando a secretária do salão de beleza deseja cadastrar a agenda de disponibilidades dos profissionais de manicure no ínicio da semana. Ela irá acessar o aplicativo e clicar na página de configuração. O sistema exibirá a página de configuração e a opção cadastrar horários. A secretária cadastra os horários disponíveis de cada profissional. O sistema atualiza a agenda.
    
    UC002 - Logar no Sistema
    O caso de uso inicia-se quando o cliente deseja logar no aplicativo. O sistema solicitará o nome de usuário e a senha. O cliente irá preencher as informações e clicar no botão de login. O sistema validará a senha e, se correta, redirecionará o cliente à página principal do aplicativo. Se a senha estiver incorreta, exibirá uma mensagem de erro para o cliente insira a senha novamente.
    
    UC003 - Consultar Horários
    
    O caso de uso inicia-se quando o cliente deseja consultar os horários disponíveis para realizar seu atendimento. Ele abrirá o aplicativo e navegará pelos profissionais de manicure e suas agendas disponíveis para encontrar um horário de preferência.
    
    UC004 - Marcar horário 
    
    O caso de uso inicia-se quando o cliente deseja marcar um horário para realizar seu atendimento. Ele abrirá o aplicativo e navegará pelos profissionais de manicure e suas agendas disponíveis para encontrar um horário de preferência(REF - UC003). Após escolher um horário o sistema deve reservá-lo, removê-lo das disponibilidades e notificar o salão.
    
- **3. Caso de Uso Completo:**
    
    [[UC001_TABELA.docx.docx](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9433344d-b286-4ef9-87a1-24a12bd547bb/UC001_TABELA.docx.docx)](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/9433344d-b286-4ef9-87a1-24a12bd547bb/UC001_TABELA.docx.docx)

    
    - Tabela
        
         UC001 – Marcar horário
        
        Descrição Geral:
          O caso de uso inicia-se quando o cliente deseja marcar um horário para realizar sua manicure. Ele abrirá o aplicativo e navegará pelas manicures e suas agendas disponíveis para encontrar um horário de preferência. O sistema deve reservar o horário para o cliente e notificar a manicure.
          
        
        Atores:
          Cliente, Sistema
         
        
         Pré-condições:
          - Deve haver horários disponíveis na agenda das manicures.
          - O cliente deve estar logado.
        
        Pós-condições:
          - Horário reservado para o cliente e removido da agenda
          como disponível.
        
        Fluxo Principal:
        
          1.   O cliente abre a página principal do aplicativo e seleciona a opção de manicures.
        
          2.   O sistema exibirá a lista de todas manicures que trabalham no salão.
        
          3.   O cliente escolhe a manicure de sua preferência.
        
          4.   O sistema exibe a agenda da manicure escolhida com todos os horários de atendimento disponíveis.
        
          5.   O cliente seleciona o horário de sua preferência.
        
          6.   O sistema reserva o horário escolhido para o cliente e o remove da disponibilidade da manicure.
        
          7.   O sistema envia uma notificação à manicure de que terá um atendimento no horário escolhido pelo cliente.
        
        Fluxo Alternativo: 
        
        5.a Cliente não satisfeito com horários  
        
        3.a O cliente não poderá comparecer ao atendimento em nenhum dos horários disponíveis de sua manicure de escolha e desiste de fazer a reserva. A operação é cancelada.
        
- **4. Diagrama de Caso de Uso UML:**

![manicure drawio (1)](https://github.com/leticia-cyber/TG-Alone/assets/71861617/f084e5f5-4b46-4b04-831c-2ecfd75f9b6a)
