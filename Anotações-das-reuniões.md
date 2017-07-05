<h2>Reunião 05/07</h2>
<br>Novo layout da home (apenas com a busca centralizada): VALIDADO</br>
<br>Novo layout dos cards (com o fundo mais escuro): VALIDADO</br>
<br>Os cards ficarão sem logo, para que não haja conflitos entre as imagens com fundo vazado e branco</br>
 
<h3>Tarefas:</h3>
Arrumar o “filtre por” da maneira mais simples possível (a princípio, com uma mensagem que impedirá a pessoa de buscar até que ela não preencha o “filtre por”).
<br>Deixar o site o mais usual possível.</br>
<br>Refatorar o layout.</br>
<br>Priorizar a busca, em seguida, fazer as alterações necessárias do layout. Caso sobre tempo, concluir as demais histórias.</br>
 
<h3>P.O:</h3>
Ligará para a Famecos, caso eles não enviem os logos e o layout.






<h2>Reunião 28/06</h2>

<h3>Histórias</h3>

**#13** https://github.com/aceleradora-TW/conecta/issues/33
<br>Ok.</br>

**#18** https://github.com/aceleradora-TW/conecta/issues/33
<br>Ok.</br>

Arrumar história **#12**: Admin poderá cadastrar empresas
<br>Situação: Colocar campos obrigatórios, deixar mais claro em que passo a pessoa está no cadastro, não poder trocar a aba se estiver faltando preencher os campos obrigatórios.</br>
<h3>Próxima Etapa de desenvolvimento:</h3>
Empresa poderá visualizar o seu perfil.
<br>Ok</br>

Estrutura de pesquisa poderá visualizar o seu perfil.
<br>Ok.</br>

Empresa e estrtura de pesquisa poderá atualizar o seu cadastro.
<br>Ok.</br>


<h3>Dados necessários para aprimorar a plataforma:</h3>

-  Preencher planilha com dados das empresas (nome de contato, email, telefone, site e descrição).
-  Planilha com equivalência de segmentos (empresa e centros de pesquisa)

<h3>Outras informações</h3>

 - Link do staging: http://conectatw-staging.herokuapp.com/

<br></br>
<h2>Reunião 21/06</h2>

<h3>Validação de Historias</h3>

**#10** https://github.com/aceleradora-TW/conecta/issues/29
<br>Ok.</br>



**#11** https://github.com/aceleradora-TW/conecta/issues/31
<br>Ok.</br>
 

Obs: Dar destaque maior ao titulo da página (Listagem das instituições cadastradas)

<h3>Mudanças solicitadas na semana anterior</h3>

1. Filtro de pesquisa:

   - Separação de empresas / estruturas de pesquisa
   - Validado

1. Resultado da busca
   - Exibir o que foi buscado
   - Validado

<h3>Será desenvolvido na próxima semana (21 à 28/06)</h3>

**Histórias:**

**#18** Pesquisar estrutura de pesquisa por competência

1. Cenários:
   - Filtro competências em estruturas de pesquisa;
      - Habilidades em português seriam as competências;
   - Listagem mostra competências com match;
      - Avaliações não são mostradas;
      - Deixar mais claro que são competências;

**#12** Admin poderá cadastrar empresas

1. Cenários:
   - Quando eu entrar no sistema com um login de admin, poderei cadastrar empresas.
1. Tarefas:
   - Adicionar opção de adicionar uma nova instituição na listagem de empresas
   - Criar cadastro em 3 passos para empresas.
   - Criar cadastro em 3 passos para estrutura de pesquisas.


**#13** Usuário poderá fazer login (se houver tempo)
 
1. Cenários:
   - Eu poderei entrar no sistema com um login de empresa.
   - Eu poderei entrar no sistema com um login de estrutura de pesquisa.


**Entrará para nosso backlog a história #19**
 
**#19** Buscar estrutura de pesquisa por segmento (trancada)
 
1. Cenários:
   - Filtro segmentos em estruturas de pesquisa;
      - Eixo temático será mapeado para segmento pelo Everton (pendente);
   - Listagem mostra segmentos com match;
      - Mesma forma de exibição das empresas;

<h3>Itens pendentes</h3>

1. Logos empresas 
   - Everton falará com Clarice para mandar e-mail para as empresas solicitando os logos.
   - Caso as empresas não enviem, pegaremos os logos na internet.
 
1. Logos colaboradores
   - Everton enviará os logos assim que receber o retorno do Gabriel.
 
1. Dados empresas
   - Everton encaminhará a tabela via e-mail.
 
1. Planilha com mapeamento de eixo temático e segmento
   - Everton fará e enviará por e-mail.

<h3>Outras informações</h3>
 
Na tabela de estruturas de pesquisa, apenas os laboratórios e centros serão importados.

<br><br><br>


<h2>Reunião 14/06</h2>

<h3>Já desenvolvido</h3>

1. Visual da Página Inicial (Home);
   - Situação: Ok/Validado;

1. Visual dos Cards das empresas/estruturas de pesquisa;
   - Situação: Ok/Validado;

1. Botão Contatar empresa (Envia email);
   - Situação: Ok/Validado;

1. Busca e exibição dos segmentos nos cards;
   - Situação: Ok/Validado;

1. Listagem da Busca:
   - Situação: Precisa informar o que foi buscado;
   - Exemplo: Filtrando Empresas por Segmento Varejo;

1. Filtro da Pesquisa:
   - Situação: O filtro deve deixar mais claro se a pesquisa é para empresa ou estruturas de pesquisa;

1. Logos para estruturas de pesquisa:
   - Situação: Atualmente não é necessário a exibição dos logos nos cards(resultado da busca);


<h3>Próxima Etapa de desenvolvimento</h3>

**Área de Administrador**

 1. Pode ser em um link diferente para o acesso. Exemplo: site.com/admin. 
    - Situação Ok

1. Botão Ativar/Desativar  instituição será feito em uma etapa (semana) posterior
    - Situação Ok

1. Possibilidade de Ordenar Instituições por nome ou tipo (empresa ou estrutura de pesquisa).
    - Situação Ok

<h3>Dados necessários para aprimorar a paltaforma</h3>

1. Logos empresas
1. Completar a tabela das empresas com nome contato, email, telefone, site e descrição.

<h3>Outras informações</h3>

Contato Elizabete da Agt para testes da plataforma.

<br><br><br>


<h2>Reunião 07/06</h2>

<h3>MVP2</h3>

**Admin**
1. Login
1. Gerenciar conta usuarios
1. CRUD
1. Ativar/Desativar empresas
1. Enviar convites

**Empresa/Estruturas de Pesquisa**
1. Login
1. Atualizar cadastro (dados do usuário, contatos do usuário, cadastro das competências)
1. Auto-avaliação


<h3>Resultados da pesquisa / Cards</h3>

1. Layout validado.
1. Está faltando: 
	- Contato direto (botão mágico)
 	- Contato da empresa e responsável
 	- Seta que indique que as competências são clicáveis e expansíveis para baixo


<h3>Slogan não foi validado nos testes</h3>

Conforme acordado com o PO, manteremos o mesmo texto apenas trocando a palavra “Colaboradores” por “Parceiros” enquanto aguardamos o retorno da Famecos.
 
<h3>Sobre não foi validado nos testes</h3>
Conforme acordado com o PO, manteremos o mesmo texto enquanto aguardamos pelo retorno da Famecos.


<h3>Como funciona não foi validado nos testes</h3>

1. Fizemos uma modificação na quarta etapa do “Como funciona”, testamos novamente e recebemos aprovação. O PO também aprovou a nova forma.
1. "Como funciona" validado.


<h3>Botão "Back to top"</h3>
Botão "Back to top" validado.


<h3>Área de Colaboradores não foi validado nos testes</h3>

Utilizamos sugestões de adicionar os logos no lugar do texto dos colaboradores, testamos e foi validado. 
 
**Ação**: O PO se comprometeu a conseguir os logos com fundo transparente para adicionarmos no projeto. Feito isto iremos adicionar os logos na plataforma seguindo uma hierarquia inversa.


<h3>Novos testes da plataforma com usuarios reais</h3>

Iremos dar inicio nos testes da plataforma com usuarios reais de empresas do TecnoPuc.

<br><br><br>


<h2>Reunião 31/05</h2>

<h3>Questões com P.O.:</h3>

1. Enviar link oficila do site: Enviado;

2. Estruturas de pesquisa não possuem CNPJ;

3. CNPJ no cadastro das empresas é interessante, mas não é obrigatório;

4. Adicionar a listagem das empresas e das estruturas de pesquisa na página inicial;

5. Colocar uma busca por necessitade é viavél, porém não é prioridade;

<h3>Alterações que o P.O. quer:</h3>

1. Alterar "slogan" do site para ficar mais explícito o objetivo do site;

2. Dividir o "sobre" para ficar mais compreensível;

3. Adcionar a logo das estruturas de pesquisa na página inicial assim que nos enviarem;

<br><br><br>


<h2>Reunião 24/05</h2>

1. Email para Famecos: Enviado;

2. Podemos testar o modelo de “Sobre” em tópicos? Podemos;

3. Novos dados das estruturas de pesquisa: Enviar modelo do banco por email para inserir dados no padrão correto;

<h3>Histórias:</h3>

**#6:** https://github.com/aceleradora11/Conecta/issues/6

Exibir todas as empresas que tenham avaliação igual ou maior de 3. Significado dos numeros:
1) N/A - não aplica;
2) Ouvimos falar e temos curiosidade;
3) Capacidade Iniciante;
4) Capacidade boa;
5) Capacidade muito boa;
6) Capacidade excelente;

- Quando pesquisado por segmento: colocar segmentos pesquisado no card.
- Padronizar rating 1 a 6

**#7:** https://github.com/aceleradora11/Conecta/issues/7

1) Mandar o "Sobre" por email para Clarice conferir o texto;
2) Layout: Criar layout enquanto a Famecos não envia o definitivo;

<h3>Problemas encontrados:</h3>

1) Dificuldade de comparação visual das competências das empresas em primeira vista;
2) Dificuldade de localização de empresas com grau de competências específicas;

<h3>Tarefas para o MVP 2:</h3>

1) Encontrar ideias;
2) Dashbord Tecnocpuc;
3) Login de empresas;
4) A empresas poderem gerir seu próprio perfil;

<br><br><br>


<h2>Reunião 17/05</h2>

<h3>Histórias</h3>

**#6:** https://github.com/aceleradora-TW/conecta/issues/6

Ok.

**#7:** https://github.com/aceleradora-TW/conecta/issues/7

Ok.

**#8:** https://github.com/aceleradora-TW/conecta/issues/8

Reformular a história: mudar o quero para algo mais descritivo (ex: "encontrar parcerias a partir das competências agrupadas").

<h3>Layout</h3>
Everton vai buscar informações na FAMECOS sobre o design de um novo layout e entrará em contato. Caso não haja retorno, iremos usar o layout que foi feito no protótipo.
Precisamos de um prazo para este retorno da FAMECOS (o quanto antes, melhor).

<h3>Validações com o P.O.</h3>

1. **Falta a informações de contato e descrição das empresas;**

   - Precisamos de um prazo para a entrega destas informações.

2. **Atualização das informações na plataforma;**

   - A atualização poderá ser feito pelo usuário e pela pessoa responsável pela manutenção da plataforma.

3. **Precisamos importar a autoavaliação das empresas para a plataforma?** 

   - Sim, porém isto não será um critério de ordenação neste primeiro momento.

<br><br><br>


<h2>Reunião 05/05</h2>

<h3>Alterações a fazer no protótipo:</h3>
 
1) [Index] Inserir uma forma de retornar a Home;

2) [Index] Revisar a fonte do Sobre;

3) [Index] Alterar o texto para "no ecossistema TECNOPUC";

4) [Index] Tirar vírgula do "Centro de Inovação, Microsoft";

5) [Cards] Destacar a competência buscada sobre as demais;

6) [Cards] Destacar a ordenação;

7) [Cards] Revisar o botão Enviar (mudar o nome, talvez);

8) [Cards] Avaliações (estrelas) PARA a competência;

9) [Modal] Colocar no máximo 2 dias para a empresa entrar em contato;
 
<h3>Sugestões:</h3>

1) Filtro na lateral do site na página dos cards (AIRBNB);

2) Colocar as áreas do  TECNOPUC no filtro de categorias;
 
<h3>Empresas para realizar os testes:</h3>

1) Winnova;

2) Diego da Real Network;

3) Mais alguém da DBServer (incerto);

<h3>Histórias:</h3> 

**#4:** https://github.com/aceleradora11/Conecta/issues/4

Ok.

**#5:** https://github.com/aceleradora11/Conecta/issues/5

1) Reconsiderar a adição do "ver mais";

2) Seria interessante mudar a persona da Clarice;