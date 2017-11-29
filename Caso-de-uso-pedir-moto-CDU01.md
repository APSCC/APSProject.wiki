#### Caso de uso CDU01:  PEDIR MOTO
#### Escopo: Aplicação Cliente - MOTOAPP
#### Nível: Objetivo do usuário
#### Ator Principal: Cliente
#### Interessados e Interesses: 
Sistema: Espera que o cliente possa passar as entradas corretamente para que o mesmo possa realizar o pedido da moto de forma correta;
Cliente: Deseja ter um serviço rápido e de fácil usabilidade, com uma boa exibição dos itens presentes na interface;
Desenvolvedores: Desejam que exista alguma forma de proteção as falhas para garantir que o pedido possa ser realizado corretamente mesmo com algumas funções indisponíveis. E também, desejam que a aplicação satisfaça as necessidades dos clientes envolvidos.

#### Pré-condições: ter feito login com usuário e senha
Garantia de sucesso: Pedido foi registrado. Distância foi corretamente calculada.
Cenário de sucesso principal:
Cliente faz login na aplicação;<br>
Cliente ver o mapa com os motoristas mais próximos disponíveis; <br>
Cliente seleciona um dos que estão disponíveis;<br>
Cliente ver as informações do motorista;<br>
Cliente confirma o motorista desejado; <br>
Cliente escolhe a forma de pagamento;<br>
Aplicação envia o pedido do cliente para o motorista selecionado;<br>
Aplicação apresenta uma confirmação do motorista;<br>
Aplicação envia informações como rota e a forma de pagamento do cliente.<br>
Aplicação apresenta uma mensagem informando que o motorista está saindo do local; <br>
Cliente fica na espera do motorista; <br>


#### Fluxos Alternativos:
Em algum momento, o sistema falha: Para fornecer suporte a recuperação de dados, a aplicação tem que garantir que os dados e eventos possam ser recuperados a partir do momento que aconteceu a falha. 
Cliente deve solicitar a recuperação do estado anterior.
Aplicação restaura o estado anterior.

Motorista rejeita o pedido: a aplicação fornece uma mensagem informando ao cliente que seu pedido foi rejeitado pelo motorista.
Cliente solicita novo pedido. Aplicação envia seu novo pedido para o motorista.<br>
Cliente solicita sair da aplicação. Aplicação encerra a execução.<br>
Cliente cancela o pedido: <br>
Aplicação cancela o pedido com o motorista.<br>
Cliente solicita novo pedido. Aplicação envia seu novo pedido para o motorista.<br>
Cliente solicita sair da aplicação. Aplicação encerra a execução.<br>
#### Requisitos especiais: 
Interface do Usuário (UI) com tela sensível ao toque para smartphones com texto com boa visibilidade; 
Resposta de confirmação de pedido seja feita de forma rápida;<br>
Queremos que de alguma forma, o cliente possa ter acesso às informações mínimas presentes da tela, por exemplo, quando houver algum problema de internet;<br>

#### Frequência de Ocorrência: Quase continuo.
