# Histórico de revisões deste documento
**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
25/10/2018 | 1.0      | Elaboração dos diagramas de Caso de Uso |  Bianca Forbeci, Estefani Fujimoto, Raphael Lima. 
04/10/2018 | 1.1      | Elaboração da especificação de Caso de Uso - Manter Admin, Manter Aviso e Manter Cupom|Raphael Lima.

<p>Ao elaborar este documento os autores optaram em dividir os diagramas por ator, sobretudo, devido a extensão do projeto e também com a intensão de facilitar a visualização e entendimento do leitor. A figura a seguir ilustra o caso de uso do ator "Cliente" e seus respectivos casos de uso.</p>

**Figura 01 - Diagrama de Casos de Uso - Ator: Admin Geral do App**

![UC - Admin](https://user-images.githubusercontent.com/39016439/47971721-215ad400-e07b-11e8-8cfc-b2392d1772ea.png)

**Tabela 01 - Identificação e Priorização dos Casos de Uso**


**Identificador** | **Caso de Uso** |  **Prioridade** | 
---------|------------|------------|
UC01 | Manter Admin| Essencial |
UC02 | Manter Aviso| Desejável  | 
UC03 | Manter Cupom| Desejável| 

**Tabela 02 - Prioridades e suas definições**

**Priorização** | **Descrição**
---------|------------| 
Essencial | Sem o qual o sistema não entra em funcionamento.  | 
Desejável | Não compromete as funcionalidades básicas do sistema, isto é, o sistema pode funcionar de forma satisfatória sem ele.| 

## UC01 - Manter Admin
**Descrição:** O objetivo é permitir que o admin ao utilizar o sistema, na versão web, possa realizar o cadastro dos admins dos estabelecimentos, edição dos dados e exclusão do perfil desses admins.

**Regras de negócio**
* O campo nome tem o preenchimento obrigatório e deve ter no mínimo 2 caracteres e no máximo 50 caracteres
* O campo e-mail tem o preenchimento obrigatório e deve ter formato válido como no exemplo: email@exemplo.com.
* O campo senha tem o preenchimento obrigatório e deve ter no mínimo 6 caracteres e no máximo 10, aceitando caracteres especiais, letras e números.
* O campo confirmação de senha tem o preenchimento obrigatório e seu preenchimento deve ser idêntico ao do campo senha.
* O campo telefone tem o preenchimento obrigatório.
* O campo endereço tem o preenchimento obrigatório e deve ter no  máximo 90 caracteres.
* O campo tipo do estabelecimento tem o preenchimento obrigatório.
* O campo CNPJ tem o preenchimento obrigatório.
* O campo Nome do Estabelecimento tem o seu preenchimento obrigatório.

**Ator:** Admin VegFood

**Pré-Condições:** 
* Não se Aplica

**Pós-Condições:** Após a execução desse caso de uso, o sistema irá  realizar o cadastro, edição e exclusão do Admin dos Estabelecimentos.

## **Tabela 03 - Fluxos UC01**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona a opção de Admins no VegFood.|
2|A aplicação mostra a aba de edição dos admins presentes no VegFood (Os admins que administram seus estabelecimentos).
3|O ator seleciona a opção Cadastrar um Novo Admin.
4|A aplicação mostra o formulário de cadastro de Admin.
5|O ator preenche os campos de cadastro.
6|O ator aperta no botão "confirmar" para enviar seus dados.
7|O sistema verifica os dados digitados.
8|O sistema guarda os dados do novo Admin.
9|O ator é redirecionado para página inicial e o sistema retorna mensagem de sucesso de cadastro.
10|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-	|"A qualquer momento o Admin seleciona cancelar, deste modo, a aplicação cancela informações e encerra o caso de uso.|
**2.1**	|A aplicação mostra a aba de edição dos Admins presentes no VegFood (Os admins que administram seus estabelecimentos).|
2.1.1	|O ator seleciona a opção editar.|
2.1.2	|O ator edita as informações.|
2.1.3	|O ator aperta no botão "confirmar" para enviar os dados editados.|
2.1.4	|O sistema verifica os dados digitados.|
2.1.5	|A aplicação salva as alterações de edição.|
2.1.6	|O sistema mostra uma mensagem de confirmação de edição.|
2.1.7	|O caso de uso é encerrado.|
**2.2**	|A aplicação mostra a aba de edição dos admins presentes no VegFood (Os admins que administram seus estabelecimentos).
2.2.1	|O ator seleciona a opção excluir perfil.|
2.2.2	|O aplicação mostra o formulário de motivo de exclusão.|
2.2.3	|O sistema verifica se o campo foi preenchido.|
2.2.4	|O sistema guarda os dados referente ao motivo de exclusão.|
2.2.5	|O cadastro é excluído.|
2.2.6	|O caso de uso é encerrado.|

**ID** | **Fluxo de Exceção** |  
---------|------------|
**1.2.1.1**|O ator seleciona a opção excluir.
1.2.1.1.1|O sistema não consegue excluir as os dados cadastras do ator no sistema.
1.2.1.1.2|O sistema alerta o usuário que não foi possível deletar seus dados e pede para: "aguardar uns minutos e tentar novamente".
1.2.1.1.3|O caso de uso é encerrado.
**5.1**|O ator preenche incorretamente os campos de cadastros.
5.1.1|O sistema verifica os dados dos campos e retorna o alerta de preenchimento incorreto ou a falta de preenchimento dos campos obrigatórios.
5.1.2|O caso de uso é encerrado.

## UC02 - Manter Avisos.
**Descrição:** Esse caso de uso possui o objetivo de permitir que o Admin do VegFood cadastre os Avisos no Sistema.

**Regras de negócio**
* O Campo mensagem é obrigatório.
* O Campo tempo da mensagem é obrigatório.

**Ator(es):** Admin VegFood

**Pré-Condições:** 

* Não se Aplica.

**Pós-Condições:** Avisar os usuários do aplicativo sobre as atualizações e alguns problemas decorrentes com o app.

## **Tabela 04 - Fluxos UC02**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona a opção Enviar Aviso.
2|O sistema mostra o formulário para envio do Aviso.
3|O ator preenche os campos.
4|O sistema verifica os dados e envia eles para todos os usuários.
5|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-|"A qualquer momento o Admin seleciona cancelar, deste modo, a aplicação cancela informações e encerra o caso de uso.|


**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|O ator preenche incorretamente os campos de cadastros.
3.1.1|O sistema verifica os dados dos campos e retorna o alerta de preenchimento incorreto ou a falta de preenchimento dos campos obrigatórios.
3.1.2|O caso de uso é encerrado.

## UC03 - Manter Cupons.
**Descrição:** Esse caso de uso possui o objetivo de permitir que o Admin do VegFood envie os Cupons de desconto para os usuários do VegFood.

**Regras de negócio**
* O Campo desconto é obrigatório.
* O Campo tempo do desconto é obrigatório.
* O Campo descrição do desconto é obrigatório.
* O Campo tipo desconto é obrigatório.

**Ator(es):** Admin VegFood

**Pré-Condições:** 

* Não se Aplica.

**Pós-Condições:** O envio de cupons para os usuários presentes no aplicativo. .

## **Tabela 05 - Fluxos UC03**

**ID** | **Fluxo Principal** |  
---------|------------|
1|O ator seleciona a opção Enviar Cupon.
2|O sistema mostra o formulário para envio do Cupon.
3|O ator preenche os campos.
4|O sistema verifica os dados e envia eles para todos os usuários.
5|O caso de uso é encerrado.

**ID** | **Fluxo Alternativo** |  
---------|------------|
*-|"A qualquer momento o Admin seleciona cancelar, deste modo, a aplicação cancela informações e encerra o caso de uso.|


**ID** | **Fluxo Exceção** |  
---------|------------|
**3.1**|O ator preenche incorretamente os campos de cadastros.
3.1.1|O sistema verifica os dados dos campos e retorna o alerta de preenchimento incorreto ou a falta de preenchimento dos campos obrigatórios.
3.1.2|O caso de uso é encerrado.