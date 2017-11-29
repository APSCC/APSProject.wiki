## CASOS DE USOS INFORMAIS

### 1 - Obter endereço
Cenário de sucesso principal:<br>
O usuário chega na solicitação da corrida e informa a localização por meio de uma função
externa do aparelho. O sistema obtém os dados e registra-os. O sistema mostra as
opções de motoristas disponíveis listando-os por proximidade.<br>
Cenários alternativos:<br>
Se o usuário tentou informar os dados, mas não teve êxito pois a função interna do
aparelho para obter endereço estava desativada, informe o usuário.
Se não houve nenhum motorista disponível no momento, o sistema informa.
Se o sistema detecta algum tipo de falha de conexão
### 2 – Buscar por nome
Cenário de sucesso principal<br>
Um usuário deseja uma corrida com um motorista específico, o usuário digita o nome. O
sistema mostra todos os motoristas registrados com aquele nome. O usuário escolhe e
faz as operações desejadas.<br>
Cenários alternativos:<br>
Se o usuário digitou um nome que não há em nenhum registro dos motoristas
cadastrados, o sistema informa e solicita que o usuário corrija o nome.
Se o usuário busca por um espaço em branco, o sistema informa.
### 3 – Consultar registros diários
Cenário de sucesso principal<br>
Um motorista deseja consultar seu histórico de corridas diárias. O sistema busca o
histórico e pergunta se ele deseja efetuar download ou consultar online. O motorista
escolhe a opção e consulta seu histórico diário.<br>
Cenários alternativos:<br>
Um motorista solicitou o registro de um dia que não efetuou nenhuma corrida que fosse
solicitada pelo aplicativo, o sistema informa.
Foi solicitado o download, mas não havia espaço de armazenamento interno suficiente, o
sistema informa.
### 4 – Consultar histórico de pedidos
Cenário de sucesso<br>
Um usuário solicita o histórico de todas as corridas já pedidas por ele. O sistema busca o
histórico e pergunta se ele deseja efetuar download ou consultar online. O usuário
escolhe a opção de verificar seu histórico de corridas.<br>
Cenários alternativos:<br>
Um usuário que nunca solicitou nenhuma corrida pede para consultar seu histórico. O
sistema mostra uma mensagem informando a ausência de histórico.
Foi solicitado o download, mas não havia espaço de armazenamento interno suficiente, o
sistema informa.