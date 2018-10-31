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
UC12 | Manter aviso | Desejável | 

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
