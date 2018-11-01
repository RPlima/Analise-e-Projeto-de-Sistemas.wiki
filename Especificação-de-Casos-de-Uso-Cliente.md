# Histórico de revisões deste documento
**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
25/10/2018 | 1.0      | Elaboração dos diagramas de Caso de Uso |  Bianca Forbeci, Estefani Fujimoto, Raphael Lima. 
27/10/2018 | 1.1      | Elaboração da especificação de Caso de Uso - Manter Cliente|Estefani Fujimoto.
28/10/2018 | 1.2      | Elaboração da especificação de Caso de Uso - Buscar Produto|Raphael de Lima Santana.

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

**Pós-Condições:** Não se aplica.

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

**Pós-Condições:** Não se aplica.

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
* O campo quantidade do produto é um int, esse campo não receber um valor menor que 0.
* O 

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.

**Pós-Condições:** Não se aplica.

## **Tabela 14 - Fluxos UC012**

**ID** | **Fluxo Principal** |  
---------|------------|




## UC12 - Ver Aviso
**Descrição:** A finalidade é permitir que o cliente ao utilizar o sistema ,na versão web ou *mobile, possa receber avisos sobre atualizações do sistema, cupons de descontos e problemas que possam ocorrer com aplicativo, durante alguma adversidade do sistema.

**Regras de negócio**
* Não se aplica.

**Ator:** Cliente

**Pré-Condições:** 

* Se o usuário for utilizar a versão mobile, o aplicativo deve estar devidamente instalado em seu aparelho.
* O aparelho/dispositivo deve estar conectado a internet (Móvel / Wi-Fi).
* O caso de uso UC02 - deve ter sido executado.

**Pós-Condições:** Não se aplica.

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
*- |O sistema mostra na tela: "Não foi possível ver o aviso, por favor entra em contato com o estabelecimento em que a compra foi realizada".|
*- |O sistema mostra na tela:"Por gentileza, entre em contato com a equipe do VegFood para que esse erro seja corrigido."
