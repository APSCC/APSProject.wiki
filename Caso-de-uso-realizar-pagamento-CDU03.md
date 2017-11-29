#### Caso de uso CDU03 : Realizar pagamento:
#### Escopo : Aplicação para Mototaxistas – (MotoApp)
#### Nível: Objetivo de Usuário
#### Ator principal: Usuário
#### Interessados e Interesses:
Usuário: Deseja informar a forma de pagamento, ou até mesmo realizar o pagamento pelo
próprio aplicativo. Deseja uma fácil interação com o sistema, já que realizar um
pagamento não pode haver nem um tipo de mal esclarecimento ou gerar algum tipo de
dúvida no usuário. Deseja um comprovante de pagamento digital.
Mototaxista: Deseja ser informado sobre a forma de pagamento que o cliente escolheu, e
caso o cliente realize o pagamento pelo próprio aplicativo, conferir se o pagamento foi
realizado com sucesso, sem erros.
Sindicato dos Motoristas de Crateús: Deseja registrar precisamente as transações
realizadas. Quer garantir que os pagamentos sejam constados e registrados para fazer
uso desses dados para algum fim específico;
Serviços de autorização de pagamento: Deseja receber solicitações de autorização de
pagamentos. Deseja contabilizar a precisão de débito dos cartões ou contas dos clientes.
#### Pré-condições: Ter solicitado o motorista
Garantia de sucesso: A forma de pagamento foi escolhida com sucesso. Caso o
pagamento seja realizado pelo aplicativo, o pagamento foi constado e realizado. O
pagamento foi registrado e informado. As autorizações de pagamento foram registradas.
O débito foi realizado. Recebo digital foi gerado.
#### Cenário de sucesso principal:
1 - O usuário escolher o motorista.<br>
2 - O usuário informa os dados necessários de rota.<br>
3 - O usuário avança para a forma de pagamento.<br>
4 - O sistema mostra as opções.<br>
5 - O usuário informa a forma de pagamento.<br>
6 - O usuário informa os dados da sua conta bancária, caso seja o primeiro pagamento
realizado.<br>
7 - O sistema lê os dados, e salva.<br>
9 - O usuário confirma se o motorista é o selecionado, e confirma o pagamento.<br>
8 - O sistema realiza o débito da conta do cliente.<br>
9 - O sistema transfere o saldo para a conta do motorista.<br>
10 - O sistema informa as dois que o pagamento foi realizado com sucesso.<br>
11 - O sistema registra o pagamento no histórico.<br>
12 - O sistema mostra o “recibo digital” ao cliente.<br>
13 - O usuário finaliza a operação e espera pela moto.<br>
#### Extensões(Ou fluxos alternativos):<br>
1A. O usuário está sem saldo na conta.<br>
1 - O sistema informa ao cliente que o saldo é insuficiente.<br>
2 - O sistema pede que o usuário escolha outra forma de pagamento.<br>

3 - O usuário escolhe a forma de pagamento, ou cancela a corrida.<br>
2A. A forma de pagamento escolhida foi pagar no cartão(Crédito ou Débito)<br>
1 - O usuário informa os dados do cartão<br>
2 - O sistema lê os dados e valida<br>
3 - O sistema mostra seu pagamento para verificação<br>
4 - Cliente confirma<br>
4 a - - Os dados estão incorretos ou são inexistentes<br>
1 - O sistema informa o usuário.<br>
2 - O sistema volta para o menu de informação de dados do cartão.<br>
5 - O pagamento é realizado<br>
6 - O recibo é mostrado<br>
3A - A forma de pagamento escolhida foi pessoalmente<br>
1 - O sistema informa ao motorista<br>
#### Requisitos especiais:
- Interface de usuário com ícones visíveis e textos claros, para não gerar nenhum tipo de
dúvida ao usuário.<br>
- Resposta de autorização de pagamento dentro de um pequeno período de tempo.<br>

#### Lista de Variantes Tecnológicas e de Dados:
1. Informação da agência bancária por seleção ou por teclado.<br>
Frequência de Ocorrência: Quase contínuo.
Problemas em aberto:
- Qual personalização é necessária para diferentes tipos de pagamentos?<br>
- O usuário pode informar que pagou enquanto o motorista estava Offline.<br>