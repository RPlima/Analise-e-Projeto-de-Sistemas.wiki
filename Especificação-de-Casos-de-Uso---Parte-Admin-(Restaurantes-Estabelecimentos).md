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
COLOCAR  | 1.2      | Elaboração da especificação de Caso de Uso - Analisar Fatura|Elaine.
COLOCAR  | 1.2      | Elaboração da especificação de Caso de Uso - Manter Ajuda|Elaine
COLOCAR  | 1.2      | Elaboração da especificação de Caso de Uso - Reporta Erro|Elaine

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

## **Tabela 03 - Fluxos UC01**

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





## UC01 - Manter Categoria
**Descrição:** O objetivo é permitir que o administrador do restaurante/estabelecimento possa se realizar o cadastro, busca, edição e exclusão de uma categoria.

**Regra de Negócio:**


**Ator:** Admin (Restaurante/Estabelecimento)

**Pré-Condições:** 
*Estar autenticado no sistema do VegFood destinado para o Admin (Restaurante/Estabelecimento).


**Pós-Condições:** Software realiza o cadastro, edição e exclusão de categoria.

## **Tabela 03 - Fluxos UC01**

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


## **Tabela 03 - Fluxos UC01**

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


## **Tabela 03 - Fluxos UC01**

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


## **Tabela 03 - Fluxos UC01**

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

