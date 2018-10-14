## App VegFood

**Histórico de Revisão**

**Data** | **Versão** | **Descrição** | **Autor(es)**
---------|------------|---------------|---------------
02/10/2018 | 0.1      | Inicio do Projeto |  Bianca Forbeci, Estefani Fujimoto, Elaine Pelizari, Raphael Lima. 
02/10/2018 | 0.2      | Definição da Justificativa, Concorrentes e a Pesquisa de Mercado | Bianca Forbeci, Estefani Fujimoto, Elaine Pelizari, Raphael Lima. 
03/10/2018 | 0.3      | Elucidação das Técnicas de Levantamentos de Requisitos e Estabelecimentos dos Stakeholders| Bianca Forbeci, Estefani Fujimoto, Elaine Pelizari, Raphael Lima. 
09/10/2018 | 0.4      | Definição da Apresentação dos WorkShops e criação dos questionários para os Clientes e Estabelecimentos| Bianca Forbeci, Elaine Pelizari, Raphael Lima. 
14/10/2018 | 0.5      | Definição dos Requisitos Funcionais e não Funcionais| Bianca Forbeci, Elaine Pelizari, Raphael Lima. 

## Sumário
 
1. [Justificativa](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#1-justificativa)
2. [Concorrentes](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#2-concorrentes)
3. [Pesquisa de Mercado](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#3-pesquisa-de-mercado)
4. [Stakeholders](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#4-stakeholders)
5. [Técnicas para Levantamento de Requisitos](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#5-t%C3%A9cnicas-para-levantamento-de-requisitos)
6. [Requisitos](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#6requisitos)    
  6.1. [Requisitos Funcionais](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#61requisitos-funcionais)   
  6.2. [Requisitos não Funcionais](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#62requisitos-n%C3%A3o-funcionais)
7. [Referência Bibliográfica](https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#6-refer%C3%AAncia-bibliogr%C3%A1fica)

 # 1. Justificativa

<p aling="justify">
  O número de veganos cresceu consideravelmente nos últimos anos, porém existem grandes dificuldades em encontrar opções de alimentações, mesmo quando os locais especializados existem nem chegam ao conhecimento de todos.
 O projeto VegFood será um app que tem por finalidade atingir o nicho de mercado que está em alta. Além disso, promover uma alimentação mais saudável e um convívio mais Humano com os outros seres vivos em nosso planeta. Através desta ferramenta os restaurantes conveniados poderão receber, confirmar e despachar pedidos feitos através do app e da web. Já os usuários poderão pedir os seus pratos preferidos sem ter que ligar para os restaurantes, ficarão por dentro das feiras veganas que acontecem na cidade e também terão acesso a produtos exclusivos com o Selo Vegano da SVB
<a href="https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#6-refer%C3%AAncia-bibliogr%C3%A1fica">¹</a>.</p>


 # 2. Concorrentes

<p aling="justify"> Havia uma grande concorrência localizada em Curitiba com um app mobile conhecido como VegFood, esse software foi criado em 2015 porém já está desativado por falta de investimento. Portanto, não há uma única concorrência focada somente em alimentos veganos. Há existência de outros app's mas não são focados na venda dos alimentos veganos como<a href="https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#6-refer%C3%AAncia-bibliogr%C3%A1fica">³</a>:

- VegSafe
- Receitas Veganas
- Vegetarian and Vegan Recipes
- Vgan

</p>

<p align="justify">Por esse motivo o nosso software é focado em algo que os citados anteriormente não possuem, que é a venda de alimentos veganos(alimentos sem origem animal).</p>


# 3. Pesquisa de Mercado

<p align="justify">No Brasil, 14% da população se declara vegetariana, segundo pesquisa do IBOPE Inteligência conduzida em abril de 2018.

Nas regiões metropolitanas de São Paulo, Curitiba, Recife e Rio de Janeiro este percentual sobe para 16%. A estatística representa um crescimento de 75% em relação a 2012, quando a mesma pesquisa indicou que a proporção da população brasileira nas regiões metropolitanas que se declarava vegetariana era de 8% . Hoje, isto representa quase 30 milhões de brasileiros que se declaram adeptos a esta opção alimentar – um número maior do que as populações de toda a Austrália e Nova Zelândia juntas<a href="https://github.com/RPlima/Analise-e-Projeto-de-Sistemas/wiki#6-refer%C3%AAncia-bibliogr%C3%A1fica">²</a>.</p>

# 4. Stakeholders

* Usuários
* Restaurantes/Estabelecimentos 
* Comércio/Artesãos
 

# 5. Técnicas para Levantamento de Requisitos

2 Workshop's - Um voltado para os usuários e outro para os estabelecimentos(empresários).
Nestes workshop's ocorrerá um brainstorming  com os participantes além de um questionário que terá 3 protótipos de tela para escolha da melhor opção para o design do produto. O questionário estará disposto em um totem durante o coffee break. 

# 6.Requisitos
   ## 6.1.Requisitos Funcionais
  - CRUD dos alimentos que iram aparecer no aplicativo e de estabelecimentos/lojas que vão expor seus produtos.
  - Venda dos produtos feita via cartão de crédito ou débito, podendo escolher a forma de pagamento como cartão ou em dinheiro.
  - CRUD dos usuários no sistema.
  - CRUD das feiras veganas que terão na região (no momento Curitiba).

   ## 6.2.Requisitos não Funcionais.
  - Será desenvolvido um app para celular com a linguagem Java, ASP.NET para versão web, futuramente irá ter uma versão para IOS.
  - O app terá integração com os bancos afim de promover o pagamento dos produtos via Cartões.
  - Os produtos terão que ter o selo da SVB(Sociedade Vegetariana Brasileira) para poderem ser expostos no aplicativo.
  - O sistema terá o banco de dados feito em SQL.
  - Um relatório de vendas, por estabelecimento, será feito todo final de semana.
  - Os dados do banco de dados serão armazenados na nuvem pela Azure.
 
## 7. Referência Bibliográfica

* **¹** SVB. **Sociedade Vegetariana Brasileira**. Disponível em <[https://www.svb.org.br/index.php](https://www.svb.org.br/index.php)> Acesso em 02/09/2018

* **²** SVB. **Pesquisa de Mercado**. Disponível em <[https://www.svb.org.br/vegetarianismo1/mercado-vegetariano](https://www.svb.org.br/vegetarianismo1/mercado-vegetariano)> Acesso em 02/09/2018

* **³** Blog VegSite. **8 aplicativos que facilitam a vida de quem é vegano**. Disponível em <[http://blog.vegasite.com.br/8-aplicativos-que-facilitam-vida-de-quem-e-vegano/](http://blog.vegasite.com.br/8-aplicativos-que-facilitam-vida-de-quem-e-vegano/)> Acesso em 02/09/2018


* Link destinado aos clientes googleForms https://docs.google.com/forms/d/1g5Rco71vK8Xa-V9TRsysSOnZvVHOlJJCrTSRdMuET8A/edit

* Link destinado aos investidores\estabelecimentos o googleForms https://goo.gl/forms/q3ZW7Osrin8ApU7L2