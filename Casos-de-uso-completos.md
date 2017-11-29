## CASOS DE USO COMPLETOS


Caso de uso CDU01: PEDIR MOTO
Escopo: Aplicação Cliente - MOTOAPP
Nível: Objetivo do usuário
Ator Principal: Cliente
Interessados e Interesses:
Sistema: Espera que o cliente possa passar as entradas corretamente para que o mesmo possa realizar o pedido da moto de forma correta; Cliente: Deseja ter um serviço rápido e de fácil usabilidade, com uma boa exibição dos itens presentes na interface; Desenvolvedores: Desejam que exista alguma forma de proteção as falhas para garantir que o pedido possa ser realizado corretamente mesmo com algumas funções indisponíveis. E também, desejam que a aplicação satisfaça as necessidades dos clientes envolvidos.
Pré-condições: ter feito login com usuário e senha
Garantia de sucesso: Pedido foi registrado. Distância foi corretamente calculada. Cenário de sucesso principal: Cliente faz login na aplicação;
Cliente ver o mapa com os motoristas mais próximos disponíveis; 
Cliente seleciona um dos que estão disponíveis;
Cliente ver as informações do motorista;
Cliente confirma o motorista desejado; 
Cliente escolhe a forma de pagamento;
Aplicação envia o pedido do cliente para o motorista selecionado;
Aplicação apresenta uma confirmação do motorista;
Aplicação envia informações como rota e a forma de pagamento do cliente.
Aplicação apresenta uma mensagem informando que o motorista está saindo do local; 
Cliente fica na espera do motorista; 
Fluxos Alternativos:
Em algum momento, o sistema falha: Para fornecer suporte a recuperação de dados, a aplicação tem que garantir que os dados e eventos possam ser recuperados a partir do momento que aconteceu a falha. Cliente deve solicitar a recuperação do estado anterior. Aplicação restaura o estado anterior.
Motorista rejeita o pedido: a aplicação fornece uma mensagem informando ao cliente que seu pedido foi rejeitado pelo motorista. Cliente solicita novo pedido. Aplicação envia seu novo pedido para o motorista.
Cliente solicita sair da aplicação. Aplicação encerra a execução.
Cliente cancela o pedido: 
Aplicação cancela o pedido com o motorista.
Cliente solicita novo pedido. Aplicação envia seu novo pedido para o motorista.
Cliente solicita sair da aplicação. Aplicação encerra a execução.
Requisitos especiais:
Interface do Usuário (UI) com tela sensível ao toque para smartphones com texto com boa visibilidade; Resposta de confirmação de pedido seja feita de forma rápida;
Queremos que de alguma forma, o cliente possa ter acesso às informações mínimas presentes da tela, por exemplo, quando houver algum problema de internet;
Frequência de Ocorrência: Quase continuo.



Caso de uso CDU02: RECEBER PEDIDO
Escopo: Aplicação Motorista - MOTOAPP
Nível: Objetivo do usuário
Ator Principal: Motorista
Interessados e Interesses:
Sistema: Espera que o motorista possa passar as entradas corretamente para que o mesmo possa realizar o pedido da moto de forma correta; Motorista: Deseja ter um serviço rápido e de fácil usabilidade, com uma boa exibição dos itens presentes na interface; Desenvolvedores: Desejam que exista alguma forma de proteção as falhas para garantir que o pedido possa ser realizado corretamente mesmo com algumas funções indisponíveis. E também, desejam que a aplicação satisfaça as necessidades dos clientes envolvidos.
Pré-condições: ter feito login com usuário e senha
Garantia de sucesso: Confirmação de disponibilidade foi registrada. Distância foi corretamente calculada. Cenário de sucesso principal:
Motorista faz login na aplicação;
Motorista atualiza seu status para disponível;
Motorista recebe a solicitação do Cliente;
Motorista ver informações do Cliente e rota;
Motorista aceita a solicitação;
Aplicação envia resposta de confirmação para o Cliente;
Aplicação recebe uma resposta com o destino e a forma de pagamento do cliente;
Aplicação envia mensagem para o cliente informando que o motorista está saindo em destino ao mesmo;
Motorista vai encontrar o cliente;
Fluxos Alternativos:
Em algum momento, o sistema falha: Para fornecer suporte a recuperação de dados, a aplicação tem que garantir que os dados e eventos possam ser recuperados a partir do momento que aconteceu a falha. Motorista deve solicitar a recuperação do estado anterior. Aplicação restaura o estado anterior.
Resposta negativa do cliente: Aplicação recebe uma resposta do cliente solicitando o cancelamento do pedido. Aplicação cancela o pedido que estava em andamento. Motorista aguarda novo pedido. Motorista solicitar sair da aplicação. Aplicação encerra a execução. Requisitos especiais: Interface do Usuário (UI) com tela sensível ao toque para smartphones com texto com boa visibilidade; Resposta de confirmação de pedido seja feita de forma rápida; Queremos que de alguma forma, o motorista possa ter acesso às informações mínimas presentes da tela, por exemplo, quando houver algum problema de internet;
Frequência de Ocorrência: Quase continuo.


Caso de uso CDU03 : Realizar pagamento:
Escopo : Aplicação para Mototaxistas – (MotoApp)
Nível: Objetivo de Usuário
Ator principal: Usuário
Interessados e Interesses:
Usuário: Deseja informar a forma de pagamento, ou até mesmo realizar o pagamento pelo próprio aplicativo. Deseja uma fácil interação com o sistema, já que realizar um pagamento não pode haver nem um tipo de mal esclarecimento ou gerar algum tipo de dúvida no usuário. Deseja um comprovante de pagamento digital. Mototaxista: Deseja ser informado sobre a forma de pagamento que o cliente escolheu, e caso o cliente realize o pagamento pelo próprio aplicativo, conferir se o pagamento foi realizado com sucesso, sem erros. Sindicato dos Motoristas de Crateús: Deseja registrar precisamente as transações realizadas. Quer garantir que os pagamentos sejam constados e registrados para fazer uso desses dados para algum fim específico; Serviços de autorização de pagamento: Deseja receber solicitações de autorização de pagamentos. Deseja contabilizar a precisão de débito dos cartões ou contas dos clientes.
Pré-condições: Ter solicitado o motorista
Garantia de sucesso: A forma de pagamento foi escolhida com sucesso. Caso o pagamento seja realizado pelo aplicativo, o pagamento foi constado e realizado. O pagamento foi registrado e informado. As autorizações de pagamento foram registradas. O débito foi realizado. Recebo digital foi gerado.
Cenário de sucesso principal:
1 - O usuário escolher o motorista.
2 - O usuário informa os dados necessários de rota.
3 - O usuário avança para a forma de pagamento.
4 - O sistema mostra as opções.
5 - O usuário informa a forma de pagamento.
6 - O usuário informa os dados da sua conta bancária, caso seja o primeiro pagamento realizado.
7 - O sistema lê os dados, e salva.
9 - O usuário confirma se o motorista é o selecionado, e confirma o pagamento.
8 - O sistema realiza o débito da conta do cliente.
9 - O sistema transfere o saldo para a conta do motorista.
10 - O sistema informa as dois que o pagamento foi realizado com sucesso.
11 - O sistema registra o pagamento no histórico.
12 - O sistema mostra o “recibo digital” ao cliente.
13 - O usuário finaliza a operação e espera pela moto.
Extensões(Ou fluxos alternativos):
1A. O usuário está sem saldo na conta.
1 - O sistema informa ao cliente que o saldo é insuficiente.
2 - O sistema pede que o usuário escolha outra forma de pagamento.
3 - O usuário escolhe a forma de pagamento, ou cancela a corrida.
2A. A forma de pagamento escolhida foi pagar no cartão(Crédito ou Débito)
1 - O usuário informa os dados do cartão
2 - O sistema lê os dados e valida
3 - O sistema mostra seu pagamento para verificação
4 - Cliente confirma
4 a - - Os dados estão incorretos ou são inexistentes
1 - O sistema informa o usuário.
2 - O sistema volta para o menu de informação de dados do cartão.
5 - O pagamento é realizado
6 - O recibo é mostrado
3A - A forma de pagamento escolhida foi pessoalmente
1 - O sistema informa ao motorista
Requisitos especiais:
    • Interface de usuário com ícones visíveis e textos claros, para não gerar nenhum tipo de dúvida ao usuário.
    • Resposta de autorização de pagamento dentro de um pequeno período de tempo.
Lista de Variantes Tecnológicas e de Dados:
    1. Informação da agência bancária por seleção ou por teclado.
Frequência de Ocorrência: Quase contínuo. Problemas em aberto: 
    • Qual personalização é necessária para diferentes tipos de pagamentos?
    • O usuário pode informar que pagou enquanto o motorista estava Offline.

Caso de uso CDU03 : Realizar pagamento:
Escopo : Aplicação para Mototaxistas – (MotoApp)
Nível: Objetivo de Usuário
Ator principal: Usuário
Interessados e Interesses:
Usuário: Deseja informar a forma de pagamento, ou até mesmo realizar o pagamento pelo próprio aplicativo. Deseja uma fácil interação com o sistema, já que realizar um pagamento não pode haver nem um tipo de mal esclarecimento ou gerar algum tipo de dúvida no usuário. Deseja um comprovante de pagamento digital. Mototaxista: Deseja ser informado sobre a forma de pagamento que o cliente escolheu, e caso o cliente realize o pagamento pelo próprio aplicativo, conferir se o pagamento foi realizado com sucesso, sem erros. Sindicato dos Motoristas de Crateús: Deseja registrar precisamente as transações realizadas. Quer garantir que os pagamentos sejam constados e registrados para fazer uso desses dados para algum fim específico; Serviços de autorização de pagamento: Deseja receber solicitações de autorização de pagamentos. Deseja contabilizar a precisão de débito dos cartões ou contas dos clientes.
Pré-condições: Ter solicitado o motorista
Garantia de sucesso: A forma de pagamento foi escolhida com sucesso. Caso o pagamento seja realizado pelo aplicativo, o pagamento foi constado e realizado. O pagamento foi registrado e informado. As autorizações de pagamento foram registradas. O débito foi realizado. Recebo digital foi gerado.
Cenário de sucesso principal:
1 - O usuário escolher o motorista.
2 - O usuário informa os dados necessários de rota.
3 - O usuário avança para a forma de pagamento.
4 - O sistema mostra as opções.
5 - O usuário informa a forma de pagamento.
6 - O usuário informa os dados da sua conta bancária, caso seja o primeiro pagamento realizado.
7 - O sistema lê os dados, e salva.
9 - O usuário confirma se o motorista é o selecionado, e confirma o pagamento.
8 - O sistema realiza o débito da conta do cliente.
9 - O sistema transfere o saldo para a conta do motorista.
10 - O sistema informa as dois que o pagamento foi realizado com sucesso.
11 - O sistema registra o pagamento no histórico.
12 - O sistema mostra o “recibo digital” ao cliente.
13 - O usuário finaliza a operação e espera pela moto.
Extensões(Ou fluxos alternativos):
1A. O usuário está sem saldo na conta.
1 - O sistema informa ao cliente que o saldo é insuficiente.
2 - O sistema pede que o usuário escolha outra forma de pagamento.
3 - O usuário escolhe a forma de pagamento, ou cancela a corrida.
2A. A forma de pagamento escolhida foi pagar no cartão(Crédito ou Débito)
1 - O usuário informa os dados do cartão
2 - O sistema lê os dados e valida
3 - O sistema mostra seu pagamento para verificação
4 - Cliente confirma
4 a - - Os dados estão incorretos ou são inexistentes
1 - O sistema informa o usuário.
2 - O sistema volta para o menu de informação de dados do cartão.
5 - O pagamento é realizado
6 - O recibo é mostrado
3A - A forma de pagamento escolhida foi pessoalmente
1 - O sistema informa ao motorista
Requisitos especiais:
    • Interface de usuário com ícones visíveis e textos claros, para não gerar nenhum tipo de dúvida ao usuário.
    • Resposta de autorização de pagamento dentro de um pequeno período de tempo.
Lista de Variantes Tecnológicas e de Dados:
    1. Informação da agência bancária por seleção ou por teclado.
Frequência de Ocorrência: Quase contínuo. Problemas em aberto: 
    • Qual personalização é necessária para diferentes tipos de pagamentos?
    • O usuário pode informar que pagou enquanto o motorista estava Offline.

