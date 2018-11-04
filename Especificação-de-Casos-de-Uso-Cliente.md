# Histórico de revisões deste documento
**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
25/10/2018 | 1.0      | Elaboração dos diagramas de Caso de Uso |  Bianca Forbeci, Estefani Fujimoto, Raphael Lima. 
27/10/2018 | 1.1      | Elaboração da especificação de Caso de Uso - Manter Cliente|Estefani Fujimoto.
28/10/2018 | 1.2      | Elaboração da especificação de Caso de Uso - Buscar Produto|Raphael de Lima Santana.
01/11/2018 | 2.2      | Elaboração da especificação de Caso de Uso - Acompanhar Pedido, Efetuar Compra, Realizar Pagamento, Usar cupom, Ver Histórico Pedido, Manter Favorito, Manter indicação de loja, Manter avaliação, Ver aviso|Raphael de Lima Santana.

<p>Ao elaborar este documento os autores optaram em dividir os diagramas por ator, sobretudo, devido a extensão do projeto e também com a intensão de facilitar a visualização e entendimento do leitor. A figura a seguir ilustra o caso de uso do ator "Cliente" e seus respectivos casos de uso.</p>

**Figura 01 - Diagrama de Casos de Uso - Ator: Cliente**

![UC - Cliente](https://user-images.githubusercontent.com/32462258/47721668-6328ec00-dc2f-11e8-9ef3-a6e11bd59b4c.png)

**Tabela 01 - Identificação e Priorização dos Casos de Uso**


**Identificador** | **Caso de Uso** |  **Prioridade** | 
---------|------------|------------|
UC01 | Manter Cliente | Essencial |
UC02 | Autenticar Cliente | Essencial | 
UC03 | Buscar Produto | Essencial | 
UC04 | Acompanhar Pedido | Essencial | 
UC05 | Efetuar Compra | Essencial | 
UC06 | Realizar Pagamento |  Essencial |
UC07 | Usar cupom | Importante |
UC08 | Ver Histórico Pedido | Importante | 
UC09 | Manter Favorito |  Desejável |  
UC10 | Manter indicação de loja | Desejável |
UC11 | Manter avaliação |  Desejável | 
UC12 | Ver aviso | Desejável | 

**Tabela 02 - Prioridades e suas definições**

**Priorização** | **Descrição**
---------|------------| 
Essencial | Sem o qual o sistema não entra em funcionamento.  | 
Importante | Sem o qual o sistema entra em funcionamento, mas de forma não satisfatória.  | 
Desejável | Não compromete as funcionalidades básicas do sistema, isto é, o sistema pode funcionar de forma satisfatória sem ele.   | 
# Especificação de caso de Uso
O Caso de uso é uma técnica de especificação que ilustra uma seqüência de ações que o sistema deve realizar para produzir uma resposta para um ator. A seguir faremos a especificação dos casos de uso citados na tabela 01.
## UC01 - Manter Cliente
**Descrição:** O objetivo é permitir que o cliente ao utilizar o sistema na versão web ou mobile possa realizar seu cadastro, editar seus dados e excluir seu perfil.

**Regras de negócio**
* O campo nome tem o preenchimento obrigatório e deve ter no mínimo 2 caracteres e no máximo 50 caracteres
* O campo e-mail tem o preenchimento obrigatório e deve ter formato válido como no exemplo: email@exemplo.com.
* O campo senha tem o preenchimento obrigatório e deve ter no mínimo 6 caracteres e no máximo 10, aceitando caracteres especiais, letras e números.
* O campo confirmação de senha tem o preenchimento obrigatório e seu preenchimento deve ser idêntico ao do campo senha.
* O campo telefone tem o preenchimento obrigatório 
* O campo endereço tem o preenchimento obrigatório e deve ter no  máximo 90 caracteres.

**Ator:** Cliente

**Pré-Condições:** 
* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).

**Pós-Condições:** Após a execução desse caso de uso, o sistema irá  realizar o cadastro, edição e exclusão do usuário.

## **Tabela 03 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona a opção de cadastrar.|
2|A aplicação mostra o formulário de cadastro de usuário.
3|O ator preenche os campos de cadastro.
4|O usuário aperta no botão "confirmar" para enviar seus dados.
5|O sistema verifica os dados digitados.
6|O sistema guarda os dados do usuário.
7|O ator é redirecionado para página inicial e o sistema retorna mensagem de sucesso de cadastro.
8|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário seleciona cancelar, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**1.1**	|O ator seleciona a opção logar, execução do UC02 - Fluxo Principal|
1.1.1	|O ator seleciona a opção editar.|
1.1.2	|O ator edita as informações.|
1.1.3	|O usuário aperta no botão "confirmar" para enviar os dados editados.|
1.1.4	|O sistema verifica os dados digitados.|
1.1.5	|A aplicação salva as alterações de edição.|
1.1.6	|O sistema mostra uma mensagem de confirmação de edição.|
1.1.7	|O caso de uso é encerrado.|
**1.2**	|O ator seleciona a opção logar, execução do UC02 - Fluxo Principal|
1.2.1	|O ator seleciona a opção excluir perfil.|
1.2.2	|O aplicação mostra o formulário de motivo de exclusão.|
1.2.3	|O sistema verifica se o campo foi preenchido.|
1.2.4	|O sistema guarda os dados referente ao motivo de exclusão.|
1.2.5	|O cadastro é excluído.|
1.2.6	|O caso de uso é encerrado.|

**ID** | **Fluxo de Exceção** |  
---------|------------|
**1.2.1.1**|O ator seleciona a opção excluir.
1.2.1.1.1|O sistema não consegue excluir as os dados cadastras do ator no sistema.
1.2.1.1.2|O sistema alerta o usuário que não foi possível deletar seus dados e pede para: "aguardar uns minutos e tentar novamente".
1.2.1.1.3|O caso de uso é encerrado.
**4.1**|O ator preenche incorretamente os campos de cadastros.
4.1.1|O sistema verifica os dados dos campos e retorna o alerta de preenchimento incorreto ou a falta de preenchimento dos campos obrigatórios.
4.1.2|O caso de uso é encerrado.


## UC02 - Autenticar Cliente
**Descrição:** Esse caso de uso possui o objetivo de permitir que o usuário faça o login no sistema.

**Regras de negócio**
* O campo de e-mail deve ter no máximo 50 caracteres, ser um email válido e seu preenchimento é obrigatório.
* O campo senha deve ter no máximo 10 caracteres e no mínimo 6. O campo é obrigatório.
* Os dois campos, respectivamente, devem corresponder exatamente ao email e senha do usuário.

**Ator(es):** Cliente, Manter Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).


**Pós-Condições:** Após se logar no sistema o usuário vai dispor de vários outros casos de uso.

## **Tabela 04 - Fluxos UC02**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O usuário seleciona a opção de login|
2|A aplicação mostra os campos de email e senha.
3|O usuário preenche o campo de email e senha.
4|O usuário aperta o botão "Logar".
5|O sistema verifica, se os dados conferem com o email e senha do usuário.
6|O sistema redireciona para a página principal, já com o usuário devidamente autenticado.
7|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-|"A qualquer momento o Usuário seleciona cancelar, deste modo, a aplicação cancela informações e encerra o caso de uso.|
*1.1*|O ator seleciona a opção esqueci a senha.
1.1.1|O sistema redireciona para a página de "esqueci a senha".
1.1.2|O ator preenche o campo de email.
1.1.3|O sistema verifica se é dado digitado no campo é válido e envia os dados, no email do ator, para recuperação da senha.
1.1.4|O caso de uso é encerrado.
**1.2**|O ator seleciona a opção logar pelo facebook.
1.2.1|O sistema redireciona os para o facebook, fazendo a autenticação do ator.
1.2.2|O sistema loga o usuário aplicativo.
1.2.3|O caso de uso é encerrado.
**1.3**|O ator seleciona a opção logar pela conta google.
1.3.1|O sistema redireciona os para o conta google, fazendo a autenticação do ator.
1.3.2|O sistema loga o usuário aplicativo.
1.3.3|O caso de uso é encerrado.
**1.4**|O ator seleciona "Novo aqui? Cadastra-se".
1.4.1|O caso de uso UC01-Fluxo Principal é acionado.
1.4.2|O caso de uso é encerrado. 
**1.5**|O ator seleciona o check-box "Lembrar-me".
1.5.1|O ator preenche os campos de email e senha.
1.5.2|O sistema valida o email.
1.5.3|O ator clica no botão de "Login".
1.5.4|O sistema autentica e guarda as informações, para que posteriori o ator não necessite preencher os dados ao ser autenticado no sistema.
1.5.5|O caso de uso é encerrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|O ator preenche incorretamente os campos de cadastros.
3.1.1|O sistema verifica os dados dos campos e retorna o alerta de preenchimento incorreto ou a falta de preenchimento dos campos obrigatórios.
3.1.2|O caso de uso é encerrado.


## UC03 - Buscar Produto/Loja
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa buscar os produtos e lojas que estão dispostos no nosso aplicativo.

**Regras de negócio**
* O app irá dispor de botões para busca por relevância, categoria, em destaque, por avaliações dos outros clientes e lojas que estão presentes no aplicativo.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* Se o usuário for utilizar o aplicativo em versão mobile, a busca só poderá ser realizada após o usuário se logar no sistema.

**Pós-Condições:** Mostrar o que foi buscado pelo ator(Estabelecimento, produtos).

## **Tabela 05 - Fluxos UC03**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O usuário seleciona a opção de buscar.|
2|A aplicação mostra as opções de busca e o campo de digitação para a busca por caracteres
3|O usuário preenche o campo de busca.
4|O usuário aperta o botão "Buscar".
5|O sistema pesquisa pelos dados digitados no campo.
6|O sistema mostra os itens que correspondem a busca.
7|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**2.1**|O ator seleciona uma ou mais das opções de busca.|
2.1.1|O ator selecionou a opção de busca por relevância.
2.1.2|O ator digita os dados ,que deseja pesquisar, no campo de busca.
2.1.3|o sistema busca pelos dados que foram digitados no campo de busca mais por relevância.
2.1.4|O caso de uso é encerrado.
**2.2**|O ator seleciona uma ou mais das opções de busca.|
2.2.1|O ator selecionou a busca por categoria.
2.2.2|O sistema mostra as categoria que podem ser buscadas.
2.2.3|O ator seleciona uma das categorias.
2.2.4|O sistema mostra os itens que correspondem a categoria selecionada.
2.2.5|O caso de uso é encerrado.
**2.3**|O ator seleciona uma ou mais das opções de busca.|
2.3.1|O ator selecionou a opção pesquisar por itens em destaque.
2.3.2|O sistema mostra os itens de em destaque.
2.3.3|O caso de uso é encerrado.
**2.4**|O ator seleciona uma ou mais das opções de busca.|
2.4.1|O ator seleciona a busca dos itens que possuem melhor avaliação pelos clientes.
2.4.2|O sistema permite que o ator decida qual grau vai escolher. Esse grau vai de 1 a 5 estrelas.
2.4.3|O ator seleciona um dos graus de avaliação de itens.
2.4.4|O sistema mostra os itens que possuem o grau que o ator selecionou.
2.4.5|O caso de uso é encerrado.
**2.5**|O ator seleciona uma ou mais das opções de busca.|
2.5.1|O ator seleciona a busca de lojas cadastradas no aplicativo.
2.5.2|O sistema permite que o ator preencha o nome da loja no campo de busca.
2.5.3|O ator preenche o campo de busca e clica no botão buscar.
2.5.4|O sistema mostra as lojas.
2.5.5|O caso de uso é encerrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
*- |O ator preencheu o campo e selecionou os filtros desejados. O sistema não conseguiu retornar nenhum resultado ou houve erro na busca. Desse modo, o sistema alerta o usuário que: "Não foi possível achar resultados correspondentes a busca".


## UC04 - Acompanhar Pedido
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa verificar o status do pedido realizado pelo mesmo.

**Regras de negócio**
* Não se aplica.

**Ator:** Cliente

**Pré-Condições:** 

* O Caso de UC06 - deve ter sido executado.
* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O Caso de uso UC02 - deve ter sido executado.

**Pós-Condições:** Não se aplica.

## **Tabela 06 - Fluxos UC04**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O sistema redireciona o ator para o Acompanhar pedido para que o usuário possa acompanha-lo.|
2|O sistema mostra as informações sobre o pedido e qual o estado da entrega do pedido(se o pedido está em preparo, pronto pra entrega e se está à caminho).
3|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**1.1**|O sistema redireciona o ator para o Acompanhar pedido para que o usuário possa acompanha-lo.|
1.1.1|O sistema mostra um botão no menu do usuário que é o Acompanhar pedido.
1.1.2|O ator clica no botão Acompanhar pedido.
1.1.3|O sistema mostra as informações sobre o pedido e qual o estado da entrega do pedido(se o pedido está em preparo, pronto pra entrega e se está à caminho).
1.1.4|O caso de uso é encerrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
*- |O sistema mostra na tela: "Não foi possível acompanhar seu pedido, por favor entra em contato com o estabelecimento em que a compra foi realizada".|
*- |O sistema mostra na tela:"Por gentileza, entre em contato com a equipe do VegFood para que esse erro seja corrigido."


## UC05 - Efetuar Compra
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa comprar os produtos disponibilizados pelos estabelecimentos no nosso app.

**Regras de negócio**
* O campo quantidade do produto é um tipo int, esse campo não pode receber um valor menor que 0.
* O campo quantidade do produto pode ser alterado de acordo com o desejo do usuário.
* O usuário pode retirar um pedido da compra, se assim ele desejar.
* Sempre que o campo quantidade do produto for alterado isso irá refletir no preço total.
* O campo preço do produto não pode ser alterado pelo usuário.
* O campo preço só pode ser tipo decimal.
* O total da compra é tipo decimal e não pode ser alterado pelo usuário.
* O tipo de pagamento terá duas opções, cartão ou dinheiro e poderá ser trocado antes de finalizar a compra.
* O usuário pode alterar o endereço de entrega.
* Os campos do endereço de entrega são obrigatórios.
* O campo Logradouro é do tipo string que aceita 50 caracteres.
* O número da residência será do tipo int.
* O CEP será do tipo string.
* Se a forma de pagamento for em cartão, haverá os campos Número do cartão, Validade, CVV, Nome do Titular, CPF do Titular.
* Os campos do pagamento em cartão serão obrigatórios.
* O campo número do cartão é do tipo string que tem limite máximo de 16 caracteres.
* O campo validade é do tipo datetime.
* O campo CVV é do tipo int e com tamanho limite de 3 dígitos.
* O campo nome do titular é do tipo string.
* O campo CPF é do tipo string com tamanho igual à 11 dígitos.
* Os dados do cartão poderão ser trocados antes de finalizar a compra.
* O usuário pode usar cupons de descontos que influenciam no preço total da compra.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.

**Pós-Condições:** Executar o caso de uso UC06.

## **Tabela 07 - Fluxos UC05**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona um estabelecimento no app.|
2|O sistema mostra os produtos do estabelecimento e seus preços.
3|O ator seleciona os produtos que ele deseja.
4|O sistema adiciona os produtos escolhidos no carrinho.
5|O ator seleciona a opção ir para o carrinho
6|O sistema redireciona o ator para a sessão do carrinho.
7|O sistema mostra os produtos que o ator selecionou, suas quantidades, o preço final de cada produto e o preço total do carrinho.
8|O sistema permite que o usuário altere a quantidade, retire ou adicione um produto no carrinho.
9|O sistema permite que o ator adicione um endereço de entrega.
10|O ator seleciona a opção adicionar/alterar endereço de entrega.
11|O ator adiciona o endereço de entrega.
14|O sistema permite que o ator selecione um dos tipos de pagamento, cartão ou em dinheiro.
15|O ator seleciona a forma de pagamento em cartão.
16|O sistema mostra os campos que o usuário precisa preencher para adicionar um cartão.
17|O ator preenche os campos do cartão.
18|O sistema envia os dados para um banco e verifica sua validade.
19|Caso o sistema bancário confirme a validade dos dados cartão, o sistema libera para efetuar a compra.
20|O ator seleciona a opção finalizar a compra.
21|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**10.1**|O ator seleciona a opção adicionar/alterar endereço de entrega.|
10.1.1|O ator seleciona altera os dados do endereço de entrega.
10.1.2|O ator preenche os campos do endereço de entrega.
10.1.3|O sistema valida os dados de entrega.
10.1.4|O ator seleciona a opção concluir.
10.1.3|O caso de uso é encerrado.
**10.2**|O ator seleciona a opção adicionar/alterar endereço de entrega.
10.2.1|O ator seleciona a opção excluir um endereço.
10.2.2|O sistema verifica se pode há mais de um endereço cadastrado pelo ator.
10.2.3|Se o sistema verifica que há somente um endereço, ele irá impedir sua exclusão.
10.2.4|O caso de uso é encerrado.
**14.1**|O sistema permite que o ator selecione um dos tipos de pagamento, cartão ou em dinheiro.
14.1.1|O ator seleciona a forma de pagamento "em dinheiro".
14.1.2|O caso de uso é encerrado.
**15.1**|O ator seleciona a forma de pagamento em cartão.
15.1.1|O sistema permite que o ator troque o cartão.
15.1.2|O ator troca os dados do cartão.
15.1.3|O sistema valida os dados do cartão.
15.1.4|O caso de uso é encerrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
*-|A qualquer momento o Usuário seleciona cancelar, deste modo, a aplicação cancela informações e encerra o caso de uso.|
*-|Caso haja um erro inesperado, o sistema irá informar:" Houveram problemas na sua compra. Por favor, tente novamente".
**11.1**|O ator adiciona o endereço de entrega.
11.1.1|O sistema verifica que os dados do endereço digitados pelo ator são inválidos.
11.1.2|O sistema alerta os campos que foram preenchidos incorretamente, mostrando a mensagem:"Dados inválidos. Por favor, insira-os novamente.
11.1.3|O caso de uso é encerrado.
**17.1**|O ator preenche os dados do cartão.
17.1.1|O sistema verifica que os dados são inválidos ou não foram preenchidos.
17.1.2|O sistema alerta os campos que foram preenchidos incorretamente, mostrando a mensagem:"Dados inválidos. Por favor, insira-os novamente.
17.1.3|O caso de uso é encerrado.
**20.1**|Se o ator selecionou a forma de pagamento em cartão e não preencheu, o sistema impedirá que o ator finalize a compra. Assim sendo, isso resultará em uma mensagem de erro, que é:"Por favor, insira os dados do cartão corretamente ou troque a forma de pagamento para em dinheiro."
20.1.1|O caso de uso é encerrado.
**20.2**|Se o ator não adicionou um endereço, o sistema impedirá que o ator finalize a compra. Assim sendo, isso resultará em uma mensagem de erro, que é:"Por favor, insira um endereço válido para poder finalizar a compra."
20.2.1|O caso de uso é encerrado.

## UC06 - Realizar Pagamento  
**Descrição:** A finalidade desse caso de uso, na versão web ou *mobile, é finalizar a compra feita pelo usuário no UC05.

**Regras de negócio**
* Os dados do cartão que o usuário cadastrou, serão enviados para o banco para que ele possa confirmar a transação.

**Ator:** Cliente

**Pré-Condições:** 
* O caso de uso UC05 - deve ter sido executado.

**Pós-Condições:** Finalizar a compra feita pelo ator e iniciar o caso de UC04.

## **Tabela 08 - Fluxos UC06**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O sistema envia os dados do cartão para o banco e assim finalizar a transação.
2|O banco envia uma informação, para o nosso sistema, que foi possível realizar a compra.
3|O sistema envia os dados (endereço, quantidade, preço total e tipo de pagamento) para o estabelecimento aonde o ator realizou a compra.
4|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-|Não se aplica.|

**ID** | **Fluxo Exceção** |  
---------|------------|
**1.1** |O sistema envia os dados do cartão para o banco e assim finalizar a transação.
1.1|O banco envia uma informação, para o nosso sistema, que não foi possível realizar a compra.
1.2|O sistema mostra na tela: "Não foi possível finalizar sua compra. Por favor, tente novamente para finalizar a compra".|
1.3|O caso de uso UC04 não é iniciado.
1.4|O sistema retorna o ator para o menu inicial.
1.5|O caso de uso é encerrado.

## UC07 - Usar Cupom  
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa adicionar cupons de descontos na compra dos produtos no app.

**Regras de negócio**
* Os Cupons serão descontos que diminuem o valor total da compra e/ou tornam o frete grátis.
* Os Cupons serão cadastrados pelos adms do VegFood.
* Os Cupons de data de Validade, e por isso, podem expirar.
* Os atores podem retirar ou adicionar um cupom na compra portanto, os cupons não se acumulam em uma compra.
* Após o uso do cupom, ele irá expirar.


**Ator:** Cliente

**Pré-Condições:** 
* O caso de uso UC05 - deve estar em execução.

**Pós-Condições:** Adicionar um cupom na venda, diminuindo seu custo, e expirar após seu uso.

## **Tabela 09 - Fluxos UC07**

**ID** | **Fluxo Principal** |  
---------|------------|
12|O ator adiciona um cupom de desconto na compra.|
13|O sistema verifica se pode adicionar este cupom a compra.
14|O sistema aplica o desconto do cupom no valor total da compra.
15|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**12.1**|O ator adiciona um cupom de desconto na compra.|
12.1.1|O ator altera o cupom por outro cupom do seu desejo.
12.1.2|O sistema altera o desconto do antigo cupom pelo novo, alterando o valor total da compra.
12.1.3|O caso de uso é encerrado.
**12.2**|O ator adiciona um cupom de desconto na compra.
12.2.1|O ator decide retirar o cupom de desconto, que foi adicionado na compra.
12.2.2|O sistema retira o desconto no valor total da compra.
12.2.3|O caso de uso é encerrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
**12.1.1**|O ator adiciona um cupom de desconto na compra.|
12.1.1.1|Se a compra não atender os requisitos do cupom, o sistema irá mostrar uma informação de erro: "Não foi possível adicionar alterar esse cupom na sua compra."
12.1.1.2|O sistema não irá adicionar o desconto do cupom no valor total.
12.1.1.3|O caso de uso é encerrado.

## UC08 - Ver Histórico Pedido
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa ver os pedidos que ele já realizou e efetuar uma compra desses mesmos pedidos.

**Regras de negócio**
* O sistema irá guardar o pedido completo e o usuário poderá trocar os itens do pedido se ele desejar.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.
* O caso de uso UC06 - deve ter sido executado pelo menos uma vez.

**Pós-Condições:** Refazer uma compra com os pedidos que o usuário fez em compras anteriores.

## **Tabela 10 - Fluxos UC08**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona a opção "Ver Histórico de Pedido".
2|O sistema mostra o carrinho da compra que ele fez anteriormente.
3|O caso de uso UC06 é executado.
4|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**1.1**|O ator seleciona a opção "Ver Histórico de Pedido".
1.1.1|O sistema mostra o carrinho da compra que ele fez anteriormente.
1.1.2|O ator opta por excluir um dos pedidos guardados em seu histórico.
1.1.3|O sistema verifica qual é o pedido (carrinho) e o exclui.
1.1.4|O caso de uso é encerrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
*- |O sistema mostra na tela:"Por gentileza, entre em contato com a equipe do VegFood para que esse erro seja corrigido."|


## UC09 - Manter Favorito
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa favoritar um estabelecimento colocando em uma aba destinada aos favoritos, para que o cliente tenha a facilidade de encontrar estabelecimentos de sua preferência.

**Regras de negócio**
* O sistema irá guardar estabelecimentos que foram selecionados pelo cliente, portanto os estabelecimento que forem guardados ficaram em uma aba distinta do aplicativo.
* Será possível adicionar e remover esse estabelecimentos da aba.
* A opção favoritar será uma estrela.
* A estrela ficará preenchida quando o estabelecimento estiver favoritado e quando estiver vazia, o restaurante não estará nos favoritos do cliente.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.

**Pós-Condições:** Criar estabelecimentos favoritos para o cliente.

## **Tabela 11 - Fluxos UC09**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona um restaurante no aplicativo.
2|O sistema mostra os dados do estabelecimento.
3|O ator decide selecionar a opção favoritar. 
4|O sistema adiciona o estabelecimento nos favoritos e na aba dos favoritos.
5|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**4.1**|O sistema adiciona o estabelecimento nos favoritos e na aba dos favoritos.|
4.1.1|O ator seleciona a aba "Favoritos", do menu.
4.1.2|O sistema mostra os estabelecimentos favoritados pelo cliente.
4.1.3|O ator desmarca a estrela do estabelecimento.
4.1.4|O sistema retira o estabelecimento do menu "Favoritos" do cliente.
4.1.5|O caso de uso é encerrado.


**ID** | **Fluxo Exceção** |  
---------|------------|
*- |O sistema mostra na tela:"Por gentileza, entre em contato com a equipe do VegFood para que esse erro seja corrigido."|


## UC10 - Manter indicação de loja
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa indicar uma loja para se adicionada no aplicativo.

**Regras de negócio**
* Os campos: Nome do estabelecimento, Logradouro, número, CEP e motivo. Serão obrigatórios.
* O campo Nome do estabelecimento terá um limite de 50 caracteres e será um campo do tipo string..
* O campo Logradouro terá um limite de 50 caracteres e será um campo do tipo string.
* O campo número será do tipo int.
* O campo CEP será do tipo string com limite de 10 caracteres.
* O campo motivo será do tipo string e terá um limite de 150 caracteres.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.

**Pós-Condições:** Receber dados de novos possíveis parceiros para entrar no aplicativo.

## **Tabela 12 - Fluxos UC10**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona a opção "Indicar uma Loja".
2|O sistema mostra o formulário de preenchimento para a indicação.
3|O ator preenche os dados corretamente.
4|O sistema valida os dados preenchidos.
5|O ator seleciona a opção concluir.
6|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
1|Não se aplica.|


**ID** | **Fluxo Exceção** |  
---------|------------|
*- |O sistema mostra na tela:"Por gentileza, entre em contato com a equipe do VegFood para que esse erro seja corrigido."|
**1.1**|O ator seleciona a opção "Indicar uma Loja".
1.1.1|O ator deixa de preencher um campo obrigatório.
1.1.2|O sistema informa que é necessário preencher os campos, para que possa ser possível concluir a operação.
1.1.3|O caso de Uso é encerrado.
**1.2**|O ator seleciona a opção "Indicar uma Loja".
1.2.1|O ator tenta preencher superando o limite máximo de caracteres do campo.
1.2.2|O sistema informa o limite máximo do campo.
1.2.3|O caso de uso é encerrado.
**1.3**|O ator seleciona a opção "Indicar uma Loja".
1.3.1|O ator preenche o campo logradouro com dados que não batem, com nenhum logradouro existente.
1.3.2|O sistema informa que esse logradouro não existe.
1.3.3|O caso de uso é encerrado.
**1.4**|O ator seleciona a opção "Indicar uma Loja".
1.4.1|O ator preenche o campo CEP com dados inválidos.
1.4.2|O sistema informa para que o ator preencha com um CEP válido.
1.4.3|O caso de uso é encerrado.
**1.5**|O ator seleciona a opção "Indicar uma Loja".
1.5.1|O ator preenche o número do endereço com dados inválidos.
1.5.2|O sistema informa que é necessário preencher o campo número com dados válidos.
1.5.3|O caso de uso é encerrado.


## UC11 - Manter Avaliação
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa avaliar um estabelecimento em que ele realizou uma compra.

**Regras de negócio**
* A avaliação será feita com estrelas que vão de 1 a 5.
* O campo comentário não é obrigatório mas possui limite de 250 caracteres.
* A cada compra nova, mesmo sendo no mesmo estabelecimento e com os mesmos itens, o cliente poderá realizar uma nova avaliação.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.
* O caso de uso UC06 - deve ter sido executado pelo menos uma vez.

**Pós-Condições:** Receber dados da qualidade do serviço prestados, pelos estabelecimentos no aplicativo.

## **Tabela 13 - Fluxos UC11**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O sistema após uma compra, disponibiliza para que o usuário avalie o estabelecimento clicando em um botão "Avaliar Estabelecimento".
2|O sistema mostra as 5 estrelas e o campo de comentário.
3|O ator preenche os dados.
5|O ator seleciona a opção concluir.
6|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**1.1**|O sistema após uma compra, disponibiliza para que o usuário avalie o estabelecimento clicando em um botão "Avaliar Estabelecimento".
1.1.2|O sistema mostra as 5 estrelas e o campo de comentário.
1.1.3|O ator preenche somente as estrelas que ele deseja.
1.1.4|O ator seleciona a opção concluir.
1.1.5|O caso de uso é encerrado.



**ID** | **Fluxo Exceção** |  
---------|------------|
*- |O sistema mostra na tela:"Por gentileza, entre em contato com a equipe do VegFood para que esse erro seja corrigido."|
**1.1.2.1**|O sistema mostra as 5 estrelas e o campo de comentário.
1.1.2.1.1|O ator não preenche nenhuma estrela.
1.1.2.1.2|O sistema informa que ele dever pelo menos preencher uma estrela.
1.1.2.1.3|O ator preenche corretamente os dados.
1.1.2.1.4|O ator seleciona a opção concluir.
1.1.2.1.5|O caso de uso é encerrado.
**1.1.2.2**|O sistema mostra as 5 estrelas e o campo de comentário.
1.1.2.2.1|O ator supera o limite máximo de caracteres do campo comentário.
1.1.2.2.2|O sistema informa que o campo tem limite máximo de 250 caracteres.
1.1.2.2.3|O ator preenche os dados de forma correta.
1.1.2.2.4|O ator seleciona a opção concluir.
1.1.2.2.5|O caso de uso é encerrado.


## UC12 - Ver Aviso
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa receber avisos sobre atualizações do sistema, cupons de descontos e problemas que possam ocorrer com aplicativo, durante alguma adversidade do sistema.

**Regras de negócio**
* Não se aplica.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.

**Pós-Condições:** Receber problemas que possam acontecer no sistema e mostrar os avisos do sistema para o ator.

## **Tabela 14 - Fluxos UC012**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O sistema mostra na tela principal que houve algumas alterações no aplicativo, adições de cupons de desconto e problemas com o aplicativo que inviabiliza sua utilização.|
2|O sistema sinaliza no menu o "Ver aviso", colocando uma bolinha no ícone.
3|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
**1.2**|O ator seleciona a opção "Ver aviso".|
1.1.1|O sistema mostra o aviso que foi criado pelo ADM do app.
1.1.2|O sistema tira a sinalização do "Ver Aviso".
1.1.3|O caso de uso é encerrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
*- |O sistema mostra na tela:"Por gentileza, entre em contato com a equipe do VegFood para que esse erro seja corrigido."|
