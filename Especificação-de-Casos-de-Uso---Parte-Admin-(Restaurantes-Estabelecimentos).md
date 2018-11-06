# Histórico de revisões deste documento
**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
25/10/2018 | 1.0      | Elaboração dos diagramas de Caso de Uso |  Bianca Forbeci, Estefani Fujimoto, Raphael Lima. 
27/10/2018 | 1.1      | Elaboração da especificação de Caso de Uso - Autenticar Admin|Bianca Forbeci.
27/10/2018 | 1.2      | Elaboração da especificação de Caso de Uso - Manter Produto|Bianca Forbeci.
28/10/2018 | 1.2      | Elaboração da especificação de Caso de Uso - Verificar Avaliação de Cliente|Bianca Forbeci.
28/10/2018 | 1.2      | Elaboração da especificação de Caso de Uso - Verificar Status Pedido|Bianca Forbeci.
28/10/2018 | 1.2      | Elaboração da especificação de Caso de Uso - Manter Categoria|Bianca Forbeci.
29/10/2018 | 1.2      | Elaboração da especificação de Caso de Uso - Manter Restaurante|Bianca Forbeci.
31/10/2018 | 1.3      | Elaboração da especificação de Caso de Uso - Analisar Fatura|Elaine.
29/10/2018 | 1.3      | Elaboração da especificação de Caso de Uso - Manter Ajuda|Elaine
29/10/2018 | 1.3      | Elaboração da especificação de Caso de Uso - Reporta Erro|Elaine

<p>Ao elaborar este documento os autores optaram em dividir os diagramas por ator, sobretudo, devido a extensão do projeto e também com a intensão de facilitar a visualização e entendimento do leitor. A figura a seguir ilustra o caso de uso do ator "Admin-Restaurantes/Estabelecimentos" e seus respectivos casos de uso.</p>

**Figura 01 - Diagrama de Casos de Uso - Ator: Admin-Restaurantes/Estabelecimentos**

![Caso de Uso Estabelecimento ADM](https://user-images.githubusercontent.com/39016439/47850413-deb3a600-ddb3-11e8-8286-c201dc420f32.png)


**Tabela 01 - Identificação e Priorização dos Casos de Uso**


**Identificador** | **Caso de Uso** |  **Prioridade** | 
---------|------------|------------|
UC01 | Autenticar Admin | Essencial |
UC02 | Manter Produto | Importante | 
UC03 | Verificar Avaliação de Cliente | Desejável | 
UC04 | Verificar Status Pedido | Desejável | 
UC05 | Manter Categoria | Importante | 
UC06 | Analisar Fatura |  Desejável |
UC07 | Manter Ajuda | Desejável |
UC08 | Reportar Erro | Desejável | 
UC09 | Manter Restaurante |  Importante |  


**Tabela 02 - Prioridades e suas definições**

**Priorização** | **Descrição**
---------|------------| 
Essencial | Sem o qual o sistema não entra em funcionamento.  | 
Importante | Sem o qual o sistema entra em funcionamento, mas de forma não satisfatória.  | 
Desejável | Não compromete as funcionalidades básicas do sistema, isto é, o sistema pode funcionar de forma satisfatória sem ele.   | 
# Especificação de caso de Uso
O Caso de uso é uma técnica de especificação que ilustra uma seqüência de ações que o sistema deve realizar para produzir uma resposta para um ator. A seguir faremos a especificação dos casos de uso citados na tabela 01.

## UC01 - Autenticar Admin
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa se autenticar no sistema através de login e senha.

**Regras de negócio**
* O campo login tem o preenchimento obrigatório e deve ter no mínimo 6 caracteres e no máximo 15 caracteres.
* O campo senha tem o preenchimento obrigatório e deve ter pelo menos uma letra maiúscula e um caracter especial.
* O login e a senha devem ser o mesmo disponibilizado pelo VegFood para o estabelecimento.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
* O admin do restaurante/estabelecimento tem que ter feito o pré-cadastro no VegFood e estar cadastrado no sistema pelo VegFood após aprovado a requisição.
* O admin do restaurante/estabelecimento tem que possuir login e senha para autenticar no sistema.


**Pós-Condições:** Software autenticado e disponível para o restaurante/estabelecimento utilizar.

## **Tabela 03 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator abre o sistema do VegFood destinado para o Admin do restaurante/estabelecimento.
2|O sistema abre a página de autenticação.
3|O ator insere login e senha.
4|O Admin clica no botão logar.
5|O sistema verifica se existe correspondência no banco de dados do login e senha fornecidos.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**3.1**	|O Admin clica em “Esqueceu senha ?”
3.1.1	|O sistema abre uma tela para o ator colocar o email cadastrado.
3.1.2	|O ator coloca o email cadastrado.
3.1.3	|O sistema verifica se existe o email informado cadastrado no sistema.
3.1.4	|Caso exista o email será enviado login e senha, do contrário, é informado que não existe email fornecido cadastrado.

**ID** | **Fluxo Exceção** |  
---------|------------|
**5.1**|O ator preenche incorretamente o campo login ou senha.
5.1.1|O sistema verifica os dados dos campos e retorna o alerta de login incorreto, senha incorreta ou falta de preenchimento dos campos login ou senha, dependendo da resposta da verificação.
5.1.2|O caso de uso é encerrado.






## UC01 - Manter Produto
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa se realizar o cadastro, busca, edição e exclusão de um produto.

**Tabela 04 - Especificações dos campos**

**Campos** | **Especificações** |  
---------|------------|
Nome|Preenchimento obrigatório - No mínimo 3 e no máximo 300 caracteres.|
Categoria|Preenchimento obrigatório - No mínimo 6 e no máximo 150 caracteres.
Descrição|Preenchimento opcional - Máximo 400 caracteres.
Preço|Preenchimento obrigatório – campo decimal.
Imagem do produto|Preenchimento opcional – campo .png ou .jpg 
Complementos|Preenchimento opcional – campo com retorno do banco de dados dos produtos cadastrados e com possibilidade de cadastro de mais de um produto.
Promoção|Preenchimento opcional –  campo de valor percentual de desconto.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).
*Ter cadastrado ao menos uma categoria.

**Pós-Condições:** Software realiza o cadastro, edição e exclusão do produto.

## **Tabela 05 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O Admin clica no botão “Cardápio” no menu lateral.|
2|O sistema realiza a busca de todos os produtos cadastrados referentes ao restaurante logado.
3|O sistema retorna os produtos cadastrados.
4|O Admin clica no botão “Criar Item” do menu lateral.
5|O sistema mostra um formulário com informações para cadastrar novo produto.
6|O Admin insere as informações sobre o produto.
7|O Admin clica no botão salvar.
8|O sistema salva o produto.
10|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**4.1**	|Admin clica no botão “editar” após encontrar o produto.|
4.1.1	|O sistema irá encontrar o ID correspondente ao produto.
4.1.2	|O sistema abre a tela de edição de produto com os campos correspondentes ao retorno do banco de dados preenchidos.|
4.1.3	|O Admin edita os campos que deseja alterar.|
4.1.4	|O Admin clica em editar.
4.1.5	|O sistema salva a alteração do produto.
4.1.6	|O caso de uso se encerra.
**4.2**	|O ator clica no botão “excluir” após encontrar o produto.
4.2.1	|O sistema confirma se deseja realmente excluir.
4.2.2	|O ator escolhe se deseja ou não excluir.
4.2.3	|O sistema mostra mensagem de excluído com sucesso se a opção que o Admin escolheu é sim e se for não, será retornado a página da listagem dos produtos.
4.2.4	|O caso de uso se encerra.
**4.3**	|O Admin clica no campo de busca na parte superior e digita o produto que deseja buscar.
4.3.1	|O sistema retorna o que foi correspondente ao buscado a medida que o ator digita.
4.3.2	|O caso de uso se encerra.


**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|Ocorre falha na resposta do banco de dados ou na conexão.
3.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
3.1.2|O caso de uso é encerrado.
**7.1**|O ator não preenche algum campo obrigatório.
7.1.1|O sistema retorna que deu erro de conexão com o banco de dados.
7.1.2|O caso de uso é encerrado.
**4.1.4**|O ator clica em editar sem preencher campos obrigatórios.
4.1.4.1 |O sistema retorna que algum campo obrigatório precisa ser preenchido obrigatoriamente.
**4.2.3**|O ator confirma que deseja excluir, mas ocorre erro na exclusão.
4.2.3.1|O sistema retorna mensagem de falha na exclusão do produto.

## UC01 - Verificar Avaliação de Cliente
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa visualizar as avaliações e comentários feitos pelo cliente.

**Regra de Negócio:**
1.	Os campos referentes ao comentário são nome do cliente, data e hora do envio do comentário, número de estrelas atribuídas ao estabelecimento.
2.	Cada comentário deve ter um botão de responder.
3.	As estrelas devem estar posicionadas ao lado direito do nome.
4.	Se possuir foto do cliente deve aparecer ao lado do nome, do contrário irá ter um ícone padrão de usuário.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).
*O cliente avaliar o restaurante logado.

**Pós-Condições:** Software lista os comentários dos clientes referentes ao restaurante logado e habilita possibilidade de responder comentário.


## **Tabela 06 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O sistema realiza busca no banco de dados dos últimos comentários referente ao restaurante logado.
2|O sistema apresenta os últimos comentários na página inicial.
3|O Admin visualiza os últimos comentários e avaliação de estrelas referente ao restaurante.
4|O caso de uso é encerrado.


**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**2.1**|O Admin escolhe clicar no botão “Avaliações” no menu lateral ou na seta para mostrar mais na home.
2.1.1|O sistema retorna todos os comentários dos clientes referentes ao restaurante logado.
3.1.2|O caso de uso é encerrado.


**ID** | **Fluxo Exceção** |  
---------|------------|
**2.1**|Ocorre falha na resposta do banco de dados ou na conexão.
2.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
2.1.2|O caso de uso é encerrado.
**2.1.1**|O ator escolhe ver todos os comentários, mas ocorre falha de conexão com o banco de dados.
2.1.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
2.1.1.2|O caso de uso é encerrado.

## UC01 - Verificar Avaliação de Cliente - Responder Comentário

**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa responder as avaliações feitas pelo cliente.

**Regra de Negócio:**
1.O campo comentário do Admin sobre a avaliação terá no mínimo 6 e no máximo 100 caracteres.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).
*O cliente avaliar o restaurante logado.

**Pós-Condições:** Software salva a resposta do restaurante referente ao comentário do cliente.


## **Tabela 07 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O sistema mostra a lista de comentários na home.
2|O Admin clica no botão “responder”.
3|O sistema retorna o comentário referente ao clicado com todas as informações e campo para o restaurante responder.
4|O Admin escreve a resposta do comentário no campo e clica em enviar.
5|O sistema salva a resposta do comentário.
6|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**1.1**|O ator escolhe ver todas as avaliações clicando no menu lateral “Avaliações”.
1.1.1|O sistema abre tela com todas as avaliações feitas pelos clientes.
1.1.2|O caso de uso é encerrado.
**4.1**|O ator não escreve um comentário sobre a avaliação, clicando em retornar.
4.1.1 | O sistema retorna a tela anterior.

**ID** | **Fluxo Exceção** |  
---------|------------|
**1.1**|Ocorre falha na resposta do banco de dados ou na conexão.
1.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
1.1.2|O caso de uso é encerrado.
**5.1**|Ocorre falha ao salvar o comentário no banco de dados ou na conexão.
5.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
5.1.2|O caso de uso é encerrado.
**1.1.1.1**|O ator escolhe ver todos os comentários, mas ocorre falha de conexão com o banco de dados.
1.1.1.2|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
1.1.1.2|O caso de uso é encerrado.


## UC01 - Verificar Status Pedido

**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa visualizar os pedidos efetuados pelo restaurante/estabelecimento logado.

**Regra de Negócio:**
1.O campo comentário do Admin sobre a avaliação terá no mínimo 6 e no máximo 100 caracteres.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*O ator estar autenticado no sistema.
*O cliente do restaurante ter efetuado ao menos um pedido.

**Pós-Condições:** Software demonstra os pedidos efetuados pelo restaurante logado.

## **Tabela 08 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O sistema inicializa sua home realizando uma busca no banco de dados dos últimos pedidos correspondentes ao restaurante logado.
2|O sistema mostra os últimos pedidos efetuado pelos clientes no restaurante logado.
3|O ator visualiza os últimos pedidos e seus status.
4|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**2.1**|O ator vai no campo “busque por pedido” e digita o pedido que deseja.
2.1.1|O ator clica no botão de busca.
2.1.2|O sistema procura alguma correspondência com o campo que foi digitado.
2.1.3|O sistema retorna a busca na tela principal.
2.1.4|O caso de uso de buscar pedido é encerrado
**3.1**|O ator escolhe ver todos os pedidos clicando no botão “Pedidos” no menu lateral.
3.1.1 | O sistema busca no banco de dados todos os pedidos realizados referentes ao restaurante/estabelecimento logado.
3.1.2 | O sistema mostra na tela todos os pedidos efetuados no restaurante logado.

**ID** | **Fluxo Exceção** |  
---------|------------|
**2.1**|Ocorre falha na resposta do banco de dados ou na conexão.
2.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados na área destinada para pedidos.
2.1.2|O caso de uso é encerrado.
**2.1.3.1**|Ocorre falha ao buscar o pedido no banco de dados.
2.1.3.2|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
2.1.3.3|O caso de uso é encerrado.
**3.1.2.1**|Ocorre falha ao buscar o pedido no banco de dados.
3.1.2.2|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
3.1.2.3|O caso de uso é encerrado.

## UC01 - Manter Categoria
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa se realizar o cadastro, busca, edição e exclusão de uma categoria.

**Regra de Negócio:**


**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** Software realiza o cadastro, edição e exclusão de categoria.

## **Tabela 09 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O Admin clica no botão “Categorias” no menu lateral.|
2|O sistema realiza a busca de todas as categorias cadastradas referentes ao restaurante logado.
3|O sistema retorna as categorias cadastradas.
4|O Admin clica no botão “Criar nova Categoria” do menu lateral.
5|O sistema mostra um formulário com informações para cadastrar nova categoria.
6|O Admin insere as informações sobre a categoria.
7|O Admin clica no botão salvar.
8|O sistema salva a categoria.
10|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**4.1**	|Admin clica no botão “editar” após encontrar a categoria.|
4.1.1	|O sistema irá encontrar o ID correspondente a categoria.
4.1.2	|O sistema abre a tela de edição de categoria com os campos correspondentes ao retorno do banco de dados preenchidos.|
4.1.3	|O Admin edita os campos que deseja alterar.|
4.1.4	|O Admin clica em editar.
4.1.5	|O sistema salva a alteração da categoria.
4.1.6	|O caso de uso se encerra.
**4.2**	|O ator clica no botão “excluir” após encontrar o produto.
4.2.1	|O sistema confirma se deseja realmente excluir.
4.2.2	|O ator escolhe se deseja ou não excluir.
4.2.3	|O sistema mostra mensagem de excluído com sucesso se a opção que o Admin escolheu é sim e se for não, será retornado a página da listagem dos produtos.
4.2.4	|O caso de uso se encerra.
**4.3**	|O Admin clica no campo de busca na parte superior e digita o produto que deseja buscar.
4.3.1	|O sistema retorna o que foi correspondente ao buscado a medida que o ator digita.
4.3.2	|O caso de uso se encerra.


**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|Ocorre falha na resposta do banco de dados ou na conexão.
3.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
3.1.2|O caso de uso é encerrado.
**7.1**|O ator não preenche algum campo obrigatório.
7.1.1|O sistema retorna que algum campo obrigatório precisa ser preenchido obrigatoriamente.
7.1.2|O caso de uso é encerrado.
**4.1.4**|O ator clica em editar sem preencher campos obrigatórios.
4.1.4.1 |O sistema retorna que algum campo obrigatório precisa ser preenchido obrigatoriamente.
**4.2.3**|O ator confirma que deseja excluir, mas ocorre erro na exclusão.
4.2.3.1|O sistema retorna mensagem de falha na exclusão da categoria.


## UC01 - Manter Restaurante - Alterar Tempo de Entrega
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa realizar a edição do tempo de entrega.

**Regra de Negócio:**
O campo tempo médio de entrega é obrigatório e em formato texto, aceitando no máximo 40 caracteres.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** O software realiza a edição referente ao tempo de entrega no restaurante logado.


## **Tabela 10 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O Admin escolhe no menu lateral o botão “Tempo de Entrega”.
2|O sistema busca o tempo de entrega cadastrado referente ao restaurante logado.
3|O sistema retorna o tempo de entrega cadastrado.
4|O ator clica em botão “Alterar Tempo de Entrega”.
5|O sistema habilita para edição o campo correspondente ao retorno do banco de dados do tempo médio de entrega do restaurante logado.
6|O Admin edita o campo.
7|O sistema salva a edição do tempo de entrega e mostra mensagem de editado com sucesso.
8|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|


**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|Ocorre falha na resposta do banco de dados ou na conexão.
3.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
3.1.2|O caso de uso é encerrado.
**6.1**|O ator não preenche algum campo obrigatório.
6.1.1|O sistema retorna que algum campo obrigatório precisa ser preenchido obrigatoriamente.
6.1.2|O caso de uso é encerrado.
**7.1**|O sistema não consegue editar no banco de dados a informação.
7.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
7.1.2|O caso de uso é encerrado.

## UC01 - Manter Restaurante - Alterar Horário de Atendimento
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa realizar a edição do horário de atendimento do restaurante/estabelecimento.

**Regra de Negócio:**
O campo horário de funcionamento é obrigatório.
O horário de funcionamento deve ser separado em horário de abertura e horário de fechamento.


**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** O software realiza a edição referente ao horário de atendimento do restaurante/estabelecimento logado.


## **Tabela 11 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O Admin escolhe no menu lateral o botão “Horário de Atendimento”.
2|O sistema busca o horário de atendimento cadastrado referente ao restaurante logado.
3|O sistema retorna o horário de atendimento cadastrado.
4|O ator clica em botão “Alterar Horário de Atendimento”.
5|O sistema habilita para edição o campo correspondente ao retorno do banco de dados do horário de atendimento do restaurante logado.
6|O Admin edita o(s) campo(s).
7|O sistema salva a edição do horário de atendimento e mostra mensagem de editado com sucesso.
8|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|


**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|Ocorre falha na resposta do banco de dados ou na conexão.
3.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
3.1.2|O caso de uso é encerrado.
**6.1**|O ator não preenche algum campo obrigatório.
6.1.1|O sistema retorna que algum campo obrigatório precisa ser preenchido obrigatoriamente.
6.1.2|O caso de uso é encerrado.
**7.1**|O sistema não consegue editar no banco de dados a informação.
7.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
7.1.2|O caso de uso é encerrado.





## UC01 - Manter Restaurante - Alterar Descrição e Logotipo
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa realizar a edição da descrição e(ou) logotipo do restaurante/estabelecimento.

**Regra de Negócio:**
O campo descrição é obrigatório, possui no mínimo 100 e no máximo 400 caracteres.
O campo logotipo é do tipo .png ou .jpg.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** O software realiza a edição referente a descrição e(ou) logotipo do restaurante/estabelecimento logado.


## **Tabela 12 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O Admin escolhe no menu lateral o botão “Descrição e Logotipo”.
2|O sistema busca a descrição e logotipo cadastrado referente ao restaurante logado.
3|O sistema retorna a descrição e logotipo cadastrado.
4|O ator clica em botão “Alterar a Descrição e Logotipo”.
5|O sistema habilita para edição o campo correspondente ao retorno do banco de dados da descrição e logotipo do restaurante logado.
6|O Admin edita o(s) campo(s).
7|O sistema salva a edição da descrição e logotipo e mostra mensagem de editado com sucesso.
8|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|


**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|Ocorre falha na resposta do banco de dados ou na conexão.
3.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
3.1.2|O caso de uso é encerrado.
**6.1**|O ator não preenche algum campo obrigatório.
6.1.1|O sistema retorna que algum campo obrigatório precisa ser preenchido obrigatoriamente.
6.1.2|O caso de uso é encerrado.
**7.1**|O sistema não consegue editar no banco de dados a informação.
7.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
7.1.2|O caso de uso é encerrado.



## UC01 - Reportar Erro 
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa enviar através do email disponibilizado o erro ocorrido ao utilizar o sistema.

**Regra de Negócio:** Não se aplica.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** Ter o seu erro reportado aos administradores do software.


## **Tabela 13 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O Admin escolhe no menu lateral o botão “Reportar Erro”.
2|O sistema informa na tela o email do VegFood para enviar o erro.
2|O administrador abre seu email e envia o erro para os Administradores do sistema.
3|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|


**ID** | **Fluxo Exceção** |  
---------|------------|
**2.1**|Ocorre falha na resposta do banco de dados ou na conexão.
2.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.


## UC01 - Manter Ajuda
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa enviar através do email disponibilizado o erro ocorrido ao utilizar o sistema.

**Regra de Negócio:** 
*Terá uma lista de perguntas frequentes.
*Apresentará o email para contato com o VegFood para caso o Admin deseje enviar outras dúvidas.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** Ter o seu erro reportado aos administradores do software.


## **Tabela 14 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O software exibe uma lista de perguntas frequentes.
2|O administrador seleciona uma das perguntas que tem dúvida.
2|O administrador abre seu email e envia o erro para os Administradores do sistema.
3|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**2.1**|O administrador não encontra sua dúvida e encaminha um e-mail para o software.
2.1.1|O caso de uso se encerra.


**ID** | **Fluxo Exceção** |  
---------|------------|
**1.1**|Ocorre falha na resposta do banco de dados ou na conexão.
1.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
1.1.2|O caso de uso se encerra.


## UC01 - Analisar Fatura 
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa enviar através do email disponibilizado o erro ocorrido ao utilizar o sistema.

**Regra de Negócio:** 
*Terá uma lista de perguntas frequentes.
*Apresentará o email para contato com o VegFood para caso o Admin deseje enviar outras dúvidas.

**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** O software apresentar a listagem das faturas de forma resumida.


## **Tabela 15 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O software exibe uma lista de pedidos com o valor total de cada um e a forma de pagamento.
2|O administrador verifica o valor total e a forma de pagamento de cada um.
2|O administrador abre seu email e envia o erro para os Administradores do sistema.
3|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Usuário pode fechar o sistema, deste modo, a aplicação cancela informações e encerra o caso de uso.|

**ID** | **Fluxo Exceção** |  
---------|------------|
**1.1**|Ocorre falha na resposta do banco de dados ou na conexão.
1.1.1|O sistema retorna uma mensagem que ocorreu problema de conexão com o banco de dados e pede para tentar novamente.
1.1.2|O caso de uso se encerra.





