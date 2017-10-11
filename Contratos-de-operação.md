## Contratos de operação dos principais casos de uso
### Pedir Moto
Operação: pedirMoto(origem, destino, motorista)
<br>Referência: CDU01 Pedir Moto.
<br>Pré-condição: Estar com o aplicativo em uso.
<br>Pós-condição: Criou-se uma instância de corrida c com origem, destino e localização[criação]
<br>Criou-se uma instância de usuário[criação]
<br>Associou-se o usuário com a corrida[Associação]
<br>Criou-se uma instância de motorista[criação]
<br>Associou-se o motorista com a corrida[Associação]
### Receber pedido
<br>Operação: confirmaçãoPedido(destino: String, formaDePagmento:
String);
<br>Referências cruzadas: CDU02 Receber Pedido
<br>Pré-condições: existe um pedido em andamento
<br>Pós-condições:
<br>Criou-se uma instância x de Cliente com o destino e forma de
pagamento [criação];
<br> Associou-se x ao motorista correspondente [associação];
<br>Status do motorista foi alterado de disponível para ocupado
[modificação];


### Cadastrar mototaxista
<br>Operação: cadastrarMototaxista(dados pessoais).
<br>Referências: CDU04 Cadastrar mototaxista.
<br>Pré-condição: Mototaxista não está cadastrado no sistema.
Pós-condição:
Criou-se no sistema dados de um novo mototaxista[criação]<br>
Mototaxista foi associado a um novo perfil no sistema[associação]<br>
