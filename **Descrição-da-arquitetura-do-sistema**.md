Padrão de Arquitetura em Camadas
![Diagrama sem nome drawio](https://github.com/leticia-cyber/TG-Alone/assets/72558405/da0cd955-0309-4f4a-ab51-3dfd158a9df1)

# Descrição do fluxo de execução (cliente):

**Login**<p>1- O cliente interage com a interface do usuário para fazer login. <p>
2- O controlador na camada de aplicação valida as credenciais.<p>
3- Se válido, o cliente é redirecionado para a Home; caso contrário, uma mensagem de erro é exibida.<p>

**Marcar Horário**<p>
1- O cliente navega - pela interface - na página de manicures e escolhe uma profissional para consultar os horários disponíveis.<p>
2- O controlador na camada de aplicação valida e processa as informações.<p>
4- O sistema valida a disponibilidade na camada de aplicação - e se houver - reserva, remove da disponibilidade e notifica o salão através da camada de serviços.<p>

# Descrição do fluxo de execução (salão):

**Login**<p>
1- O funcionário do salão interage com a interface do usuário para fazer login.<p>
2- O controlador na camada de aplicação valida as credenciais.<p>
3- Se válido, o funcionário é redirecionado para a Home (versão do salão). Caso contrário, uma mensagem de erro é exibida.<p>

**Gerenciar Horários**

1- O salão interage com a interface do usuário para cadastrar horários.<p>
2- O controlador na camada de aplicação valida e processa as informações.<p>
3- A camada de serviços é acionada para atualizar o banco de dados.