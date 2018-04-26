Responsável por toda a parametrização de atributos já existente na versão anterior do módulo.
<br>
<br>
<img src="http://developers.anymarket.com.br.s3.amazonaws.com/img/magento2/attr.png">
<br>
Obs.: No campo de “Código de Conjunto de Atributos”, estão sendo exibidos valores repetidos no conjunto de atributos devido a um bug da versão 2.x do Magento.

<hr>

Todos os Atributos com exceção de "Integrar Anymarket" podem ter qualquer tipo, desde que seja respeitado os dados exigidos.  
O Atributo Integrar Anymarket deve ser configurado com a opção SIM/NÃO no Magento.

Atributos com múltiplos valores (**Gênero, Origem, Calculo de Preço**) devem ser sempre seguidos os Padrões e conter todos em suas opções:
* **Gênero:**  
   MALE,  
   FEMALE,  
   UNISSEX,  
   BOY,  
   GIRL
* **Origem:**  
   NACIONAL,  
   ESTRANGEIRA_IMPORTACAO_DIRETA,  
   ESTRANGEIRA_ADQUIRIDA_NO_MERCADO_INTERNO,  
   NACIONAL_IMPORTACAO_MAIS_40_PORCENTO,  
   NACIONAL_CONFORMIDADE_AJUSTES,  
   NACIONAL_IMPORTACAO_MENOS_40_PORCENTO,  
   ESTRANGEIRA_SEM_SIMILAR_NACIONAL,  
   ESTRANGEIRA_ADQUIRIDA_NO_MERCADO_INTERNO_SEM_SIMILAR  
* **Cálculo de Preço:**  
   COST,  
   SKU_MARKETPLACE  
   SKU  

Em caso desses atributos serem do tipo "Menu Suspenso" obrigatoriamente os valores devem ser iguais na loja que esta configurada no Anymarket. 

