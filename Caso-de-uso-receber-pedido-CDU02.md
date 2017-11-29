#### Caso de uso CDU02:  RECEBER PEDIDO
#### Escopo: Aplicação Motorista - MOTOAPP
#### Nível: Objetivo do usuário
#### Ator Principal: Motorista
#### Interessados e Interesses: 
Sistema: Espera que o motorista possa passar as entradas corretamente para que o mesmo possa realizar o pedido da moto de forma correta;
Motorista: Deseja ter um serviço rápido e de fácil usabilidade, com uma boa exibição dos itens presentes na interface;
Desenvolvedores: Desejam que exista alguma forma de proteção as falhas para garantir que o pedido possa ser realizado corretamente mesmo com algumas funções indisponíveis. E também, desejam que a aplicação satisfaça as necessidades dos clientes envolvidos.

#### Pré-condições: ter feito login com usuário e senha
Garantia de sucesso:  Confirmação de disponibilidade foi registrada. Distância foi corretamente calculada. 
Cenário de sucesso principal:<br>
Motorista faz login na aplicação;<br>
Motorista atualiza seu status para disponível;<br>
Motorista recebe a solicitação do Cliente;<br>
Motorista ver informações do Cliente e rota;<br>
Motorista aceita a solicitação;<br>
Aplicação envia resposta de confirmação para o Cliente;<br>
Aplicação recebe uma resposta com o destino e a forma de pagamento do cliente;<br>
Aplicação envia mensagem para o cliente informando que o motorista está saindo em destino ao mesmo;<br>
Motorista vai encontrar o cliente;<br>



#### Fluxos Alternativos:
Em algum momento, o sistema falha: Para fornecer suporte a recuperação de dados, a aplicação tem que garantir que os dados e eventos possam ser recuperados a partir do momento que aconteceu a falha. 
Motorista deve solicitar a recuperação do estado anterior.
Aplicação restaura o estado anterior.

Resposta negativa do cliente: Aplicação recebe uma resposta do cliente solicitando o cancelamento do pedido.
Aplicação cancela o pedido que estava em andamento. Motorista aguarda novo pedido.
Motorista solicitar sair da aplicação. Aplicação encerra a execução.
Requisitos especiais: 
Interface do Usuário (UI) com tela sensível ao toque para smartphones com texto com boa visibilidade; 
Resposta de confirmação de pedido seja feita de forma rápida;
Queremos que de alguma forma, o motorista possa ter acesso às informações mínimas presentes da tela, por exemplo, quando houver algum problema de internet;

#### Frequência de Ocorrência: Quase continuo.
