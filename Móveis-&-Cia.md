Autor: Lucca Dias Bartholomei - 31910017
* Aluno do curso de Ciências da Computação no Mackenzie;
* Estagiário de suporte ao cliente em TI na Vivest;
* Conhecimento em Python, C++, SQL Server, Microsoft Office, Internet em geral.

**Projeto**

O projeto baseia-se no planejamento e construção de um projeto de software para uma loja de móveis, com o objetivo de dinamizar a compra de produtos pelo cliente.

Como contexto do negócio, temos:

Cliente entra no site da loja e realiza um pedido, informando seus dados. O pedido é verificado e de acordo com a situação, é aceito ou recusado. Se recusado, o cliente é informado sobre o porque não foi possível prosseguir com o pedido. Se aceito, o sistema armazena o pedido e o envia a um funcionário, que fica responsável pela atualização dos dados e preparação do pedido.

**Fronteiras do negócio:**

Cliente - interage com o sistema para compra de um produto.

Funcionário - interage com o sistema para recebimento de um pedido de compra de produto.

Base de dados - base de dados da empresa que fornece e recebe os dados necessários para a compra de um produto.

Sistema - avalia o pedido com base em uma base de dados da empresa, armazena e envia a solicitação para o cliente e o funcionário.

**Atividades de negócio:**

Cliente - solicitar compra; confirmar pedido.

Funcionário - atualizar dados; preparar pedido.

Sistema - avaliar pedido; armazenar pedido; enviar pedido.

**I/O das atividades de negócio:**

Solicita compra - Entrada de dados do cliente e produto a ser comprado, e saída do pedido de compra.

Confirmação de pedido - Entrada do pedido depois de avaliado e confirmação do cliente, e finalização do processo de compra.

Avalia pedido - Entrada dos dados e do pedido do cliente, e saída do  pedido avaliado com base na base de dados da empresa.

Armazena pedido - Entrada do pedido avaliado positivamente, e saída do pedido para o armazenamento no sistema.

Envia pedido - Entrada do pedido avaliado, e saída do pedido para a visualização do cliente e do funcionário.

Atualiza dados - Entrada do pedido, e saída dos dados contidos no pedido para atualização do banco de dados da empresa.

Prepara pedido - Entrada do pedido, e saída do móvel comprado para a entrega.

**Modelo de negócio:**

![](https://lucid.app/publicSegments/view/7eb7954c-9a41-421a-bbfd-093c4084fb3c/image.jpeg)

 
   