# Análise do projeto Flutter — Deu a Louca no Aplicativo

Esta página serve para citar e explicar cada elemento utilizado para o desenvolvimento da aplicação.

Documentação do aplicativo

## Aplicativo Deu a Louca no Aplicativo

 O aplicativo foi desenvolvido para apresentar informações sobre o filme _Deu a Louca na Chapeuzinho_ de forma organizada e interativa. O conteúdo textual, os títulos, as imagens e os links utilizados pelas páginas são armazenados em um arquivo JSON, permitindo separar os dados da estrutura da interface. As páginas compartilham uma identidade visual baseada em fundo escuro, elementos em vermelho e cartões em tons de cinza.

 ### Página inicial

<img width="623" height="610" alt="Captura de tela 2026-09-23 010346" src="https://github.com/user-attachments/assets/5727ca03-4820-481a-8acc-72138c4a98ba" />

 A página inicial funciona como ponto central de navegação do aplicativo. Ela apresenta o nome do aplicativo na parte superior e disponibiliza três opções para acessar as principais áreas de conteúdo: informações sobre o filme, elenco e curiosidades.

 Os textos dos botões e o título da aplicação são obtidos diretamente do arquivo JSON. Dessa forma, a interface não depende de textos fixos no código para apresentar essas informações. Os três botões são organizados horizontalmente e cada um realiza a navegação para sua respectiva página.

 A página também possui um estado de carregamento. Enquanto os dados necessários ainda não foram obtidos do arquivo JSON, o conteúdo principal é substituído por um indicador visual, evitando que a interface tente utilizar informações que ainda não foram carregadas.

 ### Página sobre o filme

<img width="623" height="886" alt="Captura de tela 2026-09-23 010314" src="https://github.com/user-attachments/assets/011f1bc4-2c2f-4b52-9ab8-f08069321f38" />


 A página sobre o filme concentra as informações gerais da produção. Ela apresenta a ficha técnica e, posteriormente, uma seção dedicada ao enredo.

 A ficha técnica combina uma imagem do filme com as principais informações da produção, enquanto a seção de enredo utiliza outra imagem acompanhada de um resumo da história. As duas partes seguem uma estrutura semelhante, mas apresentam conteúdos diferentes.

 Os dados utilizados nessas seções são obtidos do JSON, incluindo os textos, títulos e caminhos das imagens. Isso permite que o conteúdo seja alterado no arquivo de dados sem que seja necessário modificar a estrutura da página.

 ### Página de elenco

 A página de elenco é dividida em duas partes principais. A primeira apresenta os responsáveis pela produção, enquanto a segunda apresenta os personagens e seus respectivos dubladores.

 As informações dos produtores são geradas a partir da lista existente no JSON. Além da imagem e do nome, esses itens possuem links externos para as páginas correspondentes no IMDb. O nome apresentado ao lado da imagem funciona, portanto, como uma área interativa.

 A segunda parte utiliza a mesma estrutura visual para apresentar os personagens, mas sem links externos. Dessa forma, o mesmo componente pode ser reutilizado para diferentes tipos de conteúdo, recebendo ou não um endereço para navegação externa.

 A quantidade de itens não é definida individualmente na interface: a página percorre as listas presentes no arquivo JSON e cria uma seção para cada registro encontrado.

 ### Página de curiosidades

<img width="622" height="881" alt="Captura de tela 2026-09-23 010254" src="https://github.com/user-attachments/assets/5cbdd1ed-c03e-42c3-bc38-fe436648bf93" />

 A página de curiosidades apresenta quatro informações adicionais sobre a produção do filme. Cada item possui um título, uma imagem e uma descrição.

 Os títulos são associados às curiosidades por meio da posição de cada item nas listas. Um índice inicial define onde começam os títulos específicos das curiosidades no JSON e, conforme cada curiosidade é percorrida, seu índice é utilizado para encontrar o título correspondente.

 Cada curiosidade é apresentada separadamente, com o título fora do cartão e o conteúdo dentro dele. Essa divisão cria uma hierarquia visual entre o título da informação e seu conteúdo, facilitando a leitura de várias curiosidades consecutivas.

 Assim como nas outras páginas, os dados são carregados do JSON antes de serem apresentados. A página também verifica se as informações necessárias estão disponíveis antes de construir seu conteúdo.

 ### Widgets utilizados

 - **Scaffold:** fornece a estrutura geral de cada página. É utilizado para estabelecer o fundo da aplicação, receber a AppBar e definir a área principal de conteúdo. Dessa forma, todas as telas seguem uma estrutura comum.
- **AppBar:** cria a barra superior das páginas. Além de apresentar os títulos correspondentes a cada seção, na página inicial recebe um ícone de filme para reforçar visualmente o tema do aplicativo. As diferentes cores utilizadas nas barras também ajudam a manter a identidade visual.
- **Icon:** utilizado especificamente na página inicial para representar o aplicativo por meio de um símbolo relacionado ao cinema.
- **Center:** utilizado em situações nas quais o alinhamento central é importante, como os títulos das seções, as linhas decorativas e os botões da página inicial. Também é usado para manter os cartões de determinadas páginas centralizados.
- **Column:** organiza os conteúdos principais verticalmente. Nas páginas de filme e curiosidades, permite apresentar sucessivamente títulos, elementos decorativos, cartões e espaçamentos. Também é usado dentro de componentes para agrupar informações que pertencem à mesma seção.
- **Row:** organiza elementos horizontalmente. Na página inicial, permite colocar os três botões de navegação na mesma linha. No widget Secao, divide o espaço entre a imagem e o texto, criando o padrão visual utilizado nas diferentes páginas.
- **SingleChildScrollView:** permite que páginas com grande quantidade de conteúdo sejam percorridas verticalmente. É especialmente importante no elenco e nas curiosidades, onde o número de elementos pode ultrapassar facilmente o espaço disponível na tela.
- **Container:** utilizado para criar as áreas visuais que agrupam informações. Além de funcionar como cartão para fichas, personagens e curiosidades, também é utilizado para criar as linhas vermelhas decorativas. Suas propriedades de cor, borda, espaçamento e arredondamento são responsáveis por grande parte da aparência visual da aplicação.
- **Text:** apresenta todo o conteúdo textual da aplicação. Além de informações comuns, é utilizado para títulos de diferentes tamanhos e pesos, permitindo estabelecer uma hierarquia entre o nome da página, os subtítulos e as descrições.
- **ElevatedButton:** utilizado exclusivamente como elemento de navegação na página inicial. Cada botão possui uma ação própria que direciona o usuário para uma das três páginas principais.
- **CircularProgressIndicator:** representa visualmente o carregamento dos dados. Ele aparece quando as listas necessárias ainda estão vazias, impedindo que a página tente apresentar informações que ainda não foram carregadas.
- **Image.asset:** utilizado pelo Secao para carregar imagens armazenadas como recursos locais do aplicativo. O caminho de cada imagem vem do arquivo JSON, permitindo que diferentes imagens sejam utilizadas sem alterar a estrutura do widget.
- **GestureDetector:** utilizado no Secao quando existe um link associado ao conteúdo. Nesse caso, o texto pode receber uma ação de toque e abrir o endereço correspondente. Quando não existe link, o mesmo componente apresenta o texto normalmente, sem comportamento interativo.
- **Secao:** é um widget reutilizável criado para padronizar a apresentação de uma imagem acompanhada de texto. Ele recebe o caminho da imagem, o texto, o tamanho da imagem e, opcionalmente, um link. Essa última propriedade permite que o mesmo widget seja usado tanto para conteúdos comuns, como personagens e informações do filme, quanto para conteúdos interativos, como os produtores.
- **Navigator:** realiza a navegação entre as páginas. É acionado pelas opções da página inicial e permite substituir a tela atual pela página escolhida pelo usuário.
- **MaterialPageRoute:** define a transição utilizada durante a navegação realizada pelo Navigator, criando uma nova rota para cada página selecionada.
- **setState:** utilizado após o carregamento do arquivo JSON para informar ao Flutter que os dados da interface foram atualizados. Isso faz com que a tela seja reconstruída utilizando as informações obtidas.
- **rootBundle:** utilizado para acessar o arquivo JSON armazenado nos recursos do aplicativo. Ele permite que as páginas obtenham seus dados sem precisar armazená-los diretamente na estrutura dos widgets.
- **json.decode:** transforma o conteúdo textual do arquivo JSON em estruturas que podem ser utilizadas pelo Dart. As páginas então acessam essas listas para construir dinamicamente seus conteúdos.
- **map e asMap:** utilizados para transformar os dados do JSON em elementos da interface. O map permite criar uma seção visual para cada item de uma lista, enquanto asMap também disponibiliza o índice do item, sendo utilizado nas curiosidades para relacionar cada conteúdo ao seu título correspondente.
- **url\_launcher:** utilizado pelo Secao para abrir links externos. Quando um item possui um endereço, o aplicativo verifica se ele pode ser aberto e então solicita ao sistema que o execute em um aplicativo externo.