### Caso de uso CDU01: PEDIR MOTO
#### Escopo: Aplicação Cliente - MOTOAPP
#### Nível: Objetivo do usuário
#### Ator Principal: Cliente
#### Interessados e Interesses:
Sistema: Espera que o cliente possa passar as entradas corretamente para que o mesmo possa realizar o pedido da moto de forma correta; 
<br>Cliente: Deseja ter um serviço rápido e de fácil usabilidade, com uma boa exibição dos itens presentes na interface; 
<br>Desenvolvedores: Desejam que exista alguma forma de proteção as falhas para garantir que o pedido possa ser realizado corretamente mesmo com algumas funções indisponíveis.  E também, desejam que a aplicação satisfaça as necessidades dos clientes envolvidos.
#### Pré-condições:
Ter feito login com usuário e senha
#### Garantia de sucesso:
Pedido foi registrado. Distância foi corretamente calculada. Cenário de sucesso principal: <br>Cliente faz login na aplicação;
<br>Cliente ver o mapa com os motoristas mais próximos disponíveis; 
<br>Cliente seleciona um dos que estão disponíveis;
<br>Cliente ver as informações do motorista;
<br>Cliente confirma o motorista desejado; 
<br>Cliente escolhe a forma de pagamento;
<br>Aplicação envia o pedido do cliente para o motorista selecionado;
<br>Aplicação apresenta uma confirmação do motorista;
<br>Aplicação envia informações como rota e a forma de pagamento do cliente.
<br>Aplicação apresenta uma mensagem informando que o motorista está saindo do local; 
<br>Cliente fica na espera do motorista; 
#### Fluxos Alternativos:
Em algum momento, o sistema falha: Para fornecer suporte a recuperação de dados, a aplicação tem que garantir que os dados e eventos possam ser recuperados a partir do momento que aconteceu a falha.
<br>Cliente deve solicitar a recuperação do estado anterior. 
<br>Aplicação restaura o estado anterior.
<br>Motorista rejeita o pedido: a aplicação fornece uma mensagem informando ao cliente que seu pedido foi rejeitado pelo <br>motorista. Cliente solicita novo pedido. Aplicação envia seu novo pedido para o motorista.
<br>Cliente solicita sair da aplicação. Aplicação encerra a execução.
<br>Cliente cancela o pedido: 
<br>Aplicação cancela o pedido com o motorista.
<br>Cliente solicita novo pedido. Aplicação envia seu novo pedido para o motorista.
<br>Cliente solicita sair da aplicação. Aplicação encerra a execução.
#### Requisitos especiais:
Interface do Usuário (UI) com tela sensível ao toque para smartphones com texto com boa visibilidade;
<br>Resposta de confirmação de pedido seja feita de forma rápida;
<br>Queremos que de alguma forma, o cliente possa ter acesso às informações mínimas presentes da tela, por exemplo, quando houver algum problema de internet;
#### Frequência de Ocorrência: Quase continuo.



### Caso de uso CDU02: RECEBER PEDIDO
#### Escopo: Aplicação Motorista - MOTOAPP
#### Nível: Objetivo do usuário
#### Ator Principal: Motorista
#### Interessados e Interesses:
Sistema: Espera que o motorista possa passar as entradas corretamente para que o mesmo possa realizar o pedido da moto de forma correta;
<br>Motorista: Deseja ter um serviço rápido e de fácil usabilidade, com uma boa exibição dos itens presentes na interface; <br>Desenvolvedores: Desejam que exista alguma forma de proteção as falhas para garantir que o pedido possa ser realizado corretamente mesmo com algumas funções indisponíveis. E também, desejam que a aplicação satisfaça as necessidades dos clientes envolvidos.
#### Pré-condições: 
Ter feito login com usuário e senha
#### Garantia de sucesso: 
Confirmação de disponibilidade foi registrada. Distância foi corretamente calculada.
#### Cenário de sucesso principal:
<br>Motorista faz login na aplicação;
<br>Motorista atualiza seu status para disponível;
<br>Motorista recebe a solicitação do Cliente;
<br>Motorista ver informações do Cliente e rota;
<br>Motorista aceita a solicitação;
<br>Aplicação envia resposta de confirmação para o Cliente;
<br>Aplicação recebe uma resposta com o destino e a forma de pagamento do cliente;
<br>Aplicação envia mensagem para o cliente informando que o motorista está saindo em destino ao mesmo;
<br>Motorista vai encontrar o cliente;
#### Fluxos Alternativos:
<br>Em algum momento, o sistema falha: Para fornecer suporte a recuperação de dados, a aplicação tem que garantir que os dados e eventos possam ser recuperados a partir do momento que aconteceu a falha. Motorista deve solicitar a recuperação do estado anterior. Aplicação restaura o estado anterior.
<br>Resposta negativa do cliente: Aplicação recebe uma resposta do cliente solicitando o cancelamento do pedido. Aplicação cancela o pedido que estava em andamento. Motorista aguarda novo pedido. Motorista solicitar sair da aplicação. Aplicação encerra a execução.
#### Requisitos especiais: 
Interface do Usuário (UI) com tela sensível ao toque para smartphones com texto com boa visibilidade;
<br>Resposta de confirmação de pedido seja feita de forma rápida;
<br>Queremos que de alguma forma, o motorista possa ter acesso às informações mínimas presentes da tela, por exemplo, quando houver algum problema de internet;
#### Frequência de Ocorrência: Quase continuo.


## Caso de uso CDU03 : REALIZAR PAGAMENTO:
### Escopo : Aplicação para Mototaxistas – (MotoApp)
### Nível: Objetivo de Usuário
### Ator principal: Usuário
### Interessados e Interesses:
Usuário: Deseja informar a forma de pagamento, ou até mesmo realizar o pagamento pelo próprio aplicativo. Deseja uma fácil interação com o sistema, já que realizar um pagamento não pode haver nem um tipo de mal esclarecimento ou gerar algum tipo de dúvida no usuário. Deseja um comprovante de pagamento digital. 
<br>Mototaxista: Deseja ser informado sobre a forma de pagamento que o cliente escolheu, e caso o cliente realize o pagamento pelo próprio aplicativo, conferir se o pagamento foi realizado com sucesso, sem erros. 
<br>Sindicato dos Motoristas de Crateús: Deseja registrar precisamente as transações realizadas. Quer garantir que os pagamentos sejam constados e registrados para fazer uso desses dados para algum fim específico; Serviços de autorização de pagamento: Deseja receber solicitações de autorização de pagamentos. Deseja contabilizar a precisão de débito dos cartões ou contas dos clientes.
### Pré-condições: 
Ter solicitado o motorista
#### Garantia de sucesso:
A forma de pagamento foi escolhida com sucesso. Caso o pagamento seja realizado pelo aplicativo, o pagamento foi constado e realizado. O pagamento foi registrado e informado. As autorizações de pagamento foram registradas. O débito foi realizado. Recebo digital foi gerado.
#### Cenário de sucesso principal:
<br>O usuário escolher o motorista.
<br>O usuário informa os dados necessários de rota.
<br>O usuário avança para a forma de pagamento.
<br>O sistema mostra as opções.
<br>O usuário informa a forma de pagamento.
<br>O usuário informa os dados da sua conta bancária, caso seja o primeiro pagamento realizado.
<br>O sistema lê os dados, e salva.
<br>O usuário confirma se o motorista é o selecionado, e confirma o pagamento.
<br>O sistema realiza o débito da conta do cliente.
<br>O sistema transfere o saldo para a conta do motorista.
<br>O sistema informa as dois que o pagamento foi realizado com sucesso.
<br>O sistema registra o pagamento no histórico.
<br>O sistema mostra o “recibo digital” ao cliente.
<br>O usuário finaliza a operação e espera pela moto.
#### Fluxos alternativos:
O usuário está sem saldo na conta.
<br>O sistema informa ao cliente que o saldo é insuficiente.
<br>O sistema pede que o usuário escolha outra forma de pagamento.
<br>O usuário escolhe a forma de pagamento, ou cancela a corrida.
<br>A forma de pagamento escolhida foi pagar no cartão(Crédito ou Débito)
<br>O usuário informa os dados do cartão
<br>O sistema lê os dados e valida
<br>O sistema mostra seu pagamento para verificação
<br>Cliente confirma
<br>Os dados estão incorretos ou são inexistentes
<br>O sistema informa o usuário.
<br>O sistema volta para o menu de informação de dados do cartão.
<br> O pagamento é realizado
<br>O recibo é mostrado
<br>A forma de pagamento escolhida foi pessoalmente
<br>O sistema informa ao motorista
#### Requisitos especiais:
Interface de usuário com ícones visíveis e textos claros, para não gerar nenhum tipo de dúvida ao usuário.
<br>Resposta de autorização de pagamento dentro de um pequeno período de tempo.
#### Lista de Variantes Tecnológicas e de Dados:
<br>Informação da agência bancária por seleção ou por teclado.
Frequência de Ocorrência: Quase contínuo. Problemas em aberto: 
<br>Qual personalização é necessária para diferentes tipos de pagamentos?
<br>O usuário pode informar que pagou enquanto o motorista estava Offline.


## Caso de uso CDU4:  REALIZAR CADASTRO DE MOTOTAXISTA
#### Escopo:  Aplicação para moto-táxi - (MotoApp)
#### Nível:  Objetivo de Mototaxista 
#### Ator Principal:  Mototaxista 

#### Interessados e Interesses: 
Mototaxista: Mototaxista deseja cadastrar-se no aplicativo para aproveitar as comunidades que o aplicativo oferece. Deseja que o aplicativo possa tirar todas possiveis dúvidas que possam aparecer durante o cadastramento. Há interesse que o cadastro no sistema seja simples e seguro. Pretende-se que ao fim do cadastramento e depois de o mototaxista concordar com os termos do aplicativo, o sistema possa enviar uma confirmação do cadastro no sistema.
Aplicativo: Aplicativo deseja saber todos os possíveis dados do mototaxista para que ele possa usar o aplicativo. Precisa que o mototaxista seja coerente com as informações repassadas no momento da inscrição.
Sindicato dos Taxistas de Crateús: O sindicato necessita saber qual motorista está usando aplicativo para fins de segurança do aplicativo e do motorista.


#### Pré-condições: Mototaxista não está cadastrado 


#### Garantia de sucesso principal: 
Os dados repassados pelo mototaxista foram coerentes e a comissão que analisa os pedidos de cadastramentos aceitou o pedido de cadastro do mototaxista. O sistema enviará ao mototaxista a confirmação do seu pedido, poderá começar a usar o aplicativo.


#### Cenário de sucesso principal :
O mototaxista informa nome completo.<br>
O mototaxista informa data de nascimento.<br>
O mototaxista informa quantos anos ele é mototaxista.<br>
O mototaxista informa CPF.<br>
O mototaxista informa RG.<br>
O mototaxista informa endereço completo.<br>
O mototaxista informa CNH.<br>
O mototaxista informa número da matrícula do sindicato.<br>
O mototaxista informa o número do chassi do veículo.<br>
O mototaxista informa marca, ano e modelo do veículo.<br>
O mototaxista informa dados bancários para o sistema realizar pagamentos.<br>
O mototaxista informa algum motivo que levou ele a querer usar o aplicativo.<br>
O mototaxista concorda com os termos de uso do aplicativo.<br>
A comissão aceitou o pedido de cadastramento.<br>
O mototaxista receberá a confirmação de sucesso de cadastro.<br>
Sistema envia boleto bancário ao mototaxista pagar, para adesão ao aplicativo .<br>
Após pagamento da taxa o aplicativo é liberado para que o mototaxista usar.<br>


#### Extensões(Fluxo Alternativo):
O mototaxista se atrapalha e coloca dados errados.<br>
O sistema ficará sempre questionando se tem o mototaxista tem certeza se quer continuar.<br>
O mototaxista esqueceu de preencher alguma pergunta .<br>
O sistema irá acusar dizendo que um pergunta não foi preenchida.<br>
O mototaxista não concordou com os termos do aplicação.<br>
O sistema irá acusar dizendo que  que o mototaxista precisa concordar com os termos da aplicação ou então ele não pode usar o aplicativo.<br>
O mototaxista concordou com e enviou os dados para análise.<br>
Os analistas do aplicativo não aceitaram a inscrição do mototaxista pode acharam que têm inconsistência de dados.<br>
O mototaxista terá um prazo de duas(2) semanas para recorrer, mostrando para os analistas os papéis que comprovam a veracidade dos fatos.<br>
Os analistas do aplicativo não aceitaram a inscrição do mototaxista mesmo após a recorrência.<br>
O mototaxista não terá acesso às funções do aplicativo.<br>
Os analistas do aplicativo aceitaram a inscrição do mototaxista mesmo após a recorrência.<br>
O mototaxista receberá a confirmação de sucesso de cadastro.<br>
Sistema envia boleto bancário ao mototaxista pagar, para adesão ao aplicativo .<br>
O mototaxista não pagou o boleto bancário.<br>
O mototaxista terá um prazo de duas(2) semanas para pedir um novo boleto.<br>
O mototaxista não pagou novamente o boleto bancário.<br>
Sistema joga fora os dados daquela inscrição.<br>
O mototaxista terá que fazer uma nova inscrição.<br>
O mototaxista pagou o boleto bancário.<br>
Após pagamento da taxa o aplicativo é liberado para que o mototaxista usar.<br>


#### Requisitos Especiais: 
-Interface do aplicativo com ícones bem visíveis e textos claros e objetivos não gerando nenhum tipo de ambiguação.<br>
-Resposta da confirmação de inscrição seja rápida.<br>