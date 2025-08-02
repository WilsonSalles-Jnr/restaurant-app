# Restaurant-APP

## Sobre o projeto
 
### Este projeto foi criado para treinamento de código com as seguintes tecnologias:
- Java 21
- Spring Boot 3.5.4
- Lombok
- Liquibase
- PostgreSQL
### Como executar o projeto
- Tenha em sua máquina o PostgresSQL instalado
- Crie o banco de dados com o nome `db_restaurant`
- No arquivo `application.yml`, insira o usuário e senha de PostgreSQL (certifique-se de que a porta utilizada do banco de dados é a 5432, caso for diferente altere no mesmo arquivo)
- Certifique-se de que sua IDE esteja configurada para executar o projeto em Java 21
### Boas práticas
- Utilize a extensão do `google-java-format`
- Crie issues para relatar bugs ou features
- Vincule as issues em sua branch

## Funcionalidades:
- Cadastrar clientes (cadastro de fidelidade)
- Cadastrar ingredientes
- Cadastrar categorias
- Cadastrar produtos (se possuir, quais ingredientes estão inclusos no pedido e qual categoria ele pertence)
- Cadastro de combos
- Abertura e fechamento de mesa (possibilitar não selecionar cliente)
- Cadastro de delivery
- Cadastro de receitas e despesas (custo por produto, e receita de abertura e fechamento de mesa)

## Definições das funcionalidades

> **Cadastro de cliente**

Como o sistema não tem o objetivo de ser comercializado e com outras funcionalidades além destas mencionadas acima, o mínimo e principal é ter um campo de nome

> **Cadastro de ingredientes**

Para cadastro de ingredientes, será necessário o nome do ingrediente, custo e informações de alergênicos (glúten, derivado de leite, amendoim) 

> **Cadastro de categorias**

Um cadastro simples com apenas o campo de nome para definir categorias como (bebidas, lanches, pastéis, docês, etc.)

> **Cadastro de produtos**

Neste cadastro é necessário definir o nome do produto, selecionar obrigatoriamente qual categoria ele pertence, escolher opcionalmente quais ingredientes é composto aquele produto, custo do produto e valor de venda

> **Cadastro de combos**

Definir um nome para o combo, escolher os produtos inclusos no combo e valor do desconto

> **Cadastro de mesa e abertura de comanda**

Será necessário cadastrar primeiramente a mesa e quantidade de cadeiras dessa mesa.<br>
Para abertura de comanda, será necessário selecionar a opção de local de consumo (local, viagem, entrega).<br>
**Caso a opção for local:** necessário adicionar nome de algum dos clientes (caso cadastrado selecionar o que estiver cadastrado), selecionar a mesa e alterar a situação para *em aberto*.<br>
**Caso a opção for viagem ou delivery:** necessário adicionar nome de algum dos clientes (caso cadastrado selecionar o que estiver cadastrado), alterar a situação para *em preparo* e definir endereço de entrega caso a opção for entrega.<br>
Para o cadastro de itens da comanda, será necessário informar o id do produto ou o id da promoção, bem como os valores e a descrição dos itens

> **Cadastro financeiro (receita/despesa)**

O cadastro financeiro será realizado de forma simples durante o fechamento da comanda (quando o cliente efetuar o pagamento), armazenando a data, hora e forma do pagamento, bem como os valores de venda e custo.

## Fluxo de uso

O usuário cadastra os ingredientes disponíveis e as categorias no sistema<br>
Monta os produtos disponíveis com os ingredientes caso necessário e separa por categoria<br>
Cadastra mesas disponíveis e quantidades de cadeira por mesa<br>
Cliente ao chegar no restaurante e escolher a mesa, o garçom abre uma comanda com a mesa escolhida pelo cliente<br>
Insere os itens nesta comanda<br>
Após o cliente solicitar o fechamento da conta, o garçom finalizará o pedido cadastrando a forma de pagamento<br>