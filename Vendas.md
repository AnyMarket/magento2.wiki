Tela onde será configurado todos os parâmetros para a importação de vendas do módulo, será explicado mais à frente em mais detalhes.
<br>
<br>
<img src="http://developers.anymarket.com.br.s3.amazonaws.com/img/magento2/vendas.png" width="60%">

<hr>

### Detalhamento sobre Configurações de Vendas
A configuração de vendas é algo bem detalhado e deve ser respeitado as regras de cada usuário.
<br>
<img src="http://developers.anymarket.com.br.s3.amazonaws.com/img/magento2/order_details2.png">
<br>

1. Campo onde deve ser definido o fluxo de integração de Pedidos.
2. Linha de Status onde será apresentado de onde está vindo o status para venda em questão (A: ANYMARKET, M: Magento, A/M: ANYMARKET e Magento)
3. Campos onde deve ser informado os atributos correspondentes ao ANYMARKET -> Magento.
4. Campos onde deve ser informado os atributos correspondentes ao Magento -> ANYMARKET. (Obs.: muita atenção para não gerar um laço de status, fazendo com que o status do mesmo fique travado).
5. Grupo de clientes em que o modulo deve criar os clientes caso não estejam cadastrados previamente no Magento.
6. Método de envio em que será inserido o Pedido ao enviar para o Magento (por padrão é utilizado o flatrate_flatrate).
7. Método de pagamento em que será inserido o Pedido ao enviar para o Magento (por padrão será utilizado o método chekmo).

<hr>

### Configurações Nota Fiscal
<br>
<img src="http://developers.anymarket.com.br.s3.amazonaws.com/img/magento2/nota_fiscal.png" width="50%">
<br>

Essa informação deve ser inserida no Comentario da Fatura, sempre respeitando o formato inserido nessa configuração; Seguindo o exemplo apresentado na imagem a chave inserida deve ser: **Chave de acesso:99999999,DATA:99/99/9999 99:99:99**

Caso não seja informado as chaves de Data, sera considerado a data do comentário no Magento.


