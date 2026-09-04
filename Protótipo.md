# Análise do projeto Flutter — Deu a Louca na Chapeuzinho

Esta página serve para citar e explicar cada elemento utilizado para o desenvolvimento da aplicação.

## Arquivo principal — main.dart

### Importações
import 'package:flutter/material.dart'; <br>
import 'package:trabalho_chapeuzinho/filme.dart'; <br>
import 'package:trabalho_chapeuzinho/curiosidades.dart'; <br>


package:flutter/material.dart importa os componentes visuais e funcionais do Flutter, como Scaffold, AppBar, Text, Column, Row, ElevatedButton e Colors. filme.dart importa a classe Filme, responsável pela página com as informações do filme e o elenco, enquanto curiosidades.dart importa a classe Curiosidades, responsável pela página de curiosidades. Dessa forma, a página inicial consegue navegar para as outras duas páginas.

### Função main()
void main() {
  runApp(const MainApp());
}


A função main() é o ponto de entrada do aplicativo Flutter e é executada quando o programa é iniciado. runApp() recebe o widget que será a raiz da aplicação, neste caso MainApp(). O const indica que o widget pode ser construído como uma instância constante, pois seus valores não precisam ser modificados.

### Classe MainApp
class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      debugShowCheckedModeBanner: false,
      home: PagInicial(),
    );
  }
}


MainApp é o widget principal do aplicativo e herda de StatelessWidget, pois não possui informações que precisam ser alteradas durante sua execução. O MaterialApp fornece a estrutura básica de um aplicativo baseado no Material Design do Flutter. debugShowCheckedModeBanner: false remove a faixa "DEBUG" exibida durante o desenvolvimento, enquanto home: PagInicial() define a página inicial do aplicativo.

## Página inicial — PagInicial

<img width="1917" height="911" alt="Captura de tela 2026-09-03 235513" src="https://github.com/user-attachments/assets/609cfca2-38ed-4da5-8b1c-0a96d940d536" />

Declaração da classe
class PagInicial extends StatelessWidget {
  const PagInicial({super.key});

  @override
  Widget build(BuildContext context) {


A classe PagInicial representa a tela inicial do aplicativo. Ela utiliza StatelessWidget porque não possui informações que precisam ser atualizadas dinamicamente. O método build() constrói a interface visual da página, enquanto BuildContext context fornece informações sobre a posição do widget na árvore de widgets e é utilizado posteriormente na navegação.

### Estrutura principal da página
return Scaffold(
  backgroundColor: const Color(0xFF1A1A1A),
  appBar: AppBar(
    ...
  ),
  body: Center(
    ...
  ),
);


O Scaffold fornece a estrutura visual básica da página e, neste projeto, organiza a cor de fundo, a barra superior (AppBar) e o conteúdo principal (body). backgroundColor define o fundo da tela usando a cor hexadecimal #1A1A1A, um tom de cinza muito escuro.

### Barra superior — AppBar
appBar: AppBar(
  leading: const Icon(Icons.movie, color: Colors.white),
  title: const Text(
    "Sobre: Deu a Louca na Chapeuzinho",
    style: TextStyle(color: Colors.white, fontWeight: FontWeight.bold),
  ),
  backgroundColor: Colors.red.shade800,
),


O AppBar cria a barra superior da aplicação. O leading coloca um elemento no lado esquerdo da barra; nesse caso, foi utilizado Icons.movie na cor branca. O title apresenta o nome da aplicação com texto branco e negrito por meio de TextStyle e FontWeight.bold. Já backgroundColor define a cor vermelha escura da barra.

### Organização do conteúdo inicial
body: Center(
  child: Column(
    children: [
      const SizedBox(height: 40),
      Row(
        mainAxisAlignment: MainAxisAlignment.spaceEvenly,
        children: [
          ...
        ],
      ),
    ],
  ),
),


O body contém o conteúdo principal. Center centraliza o conteúdo na tela, enquanto Column organiza os elementos verticalmente. O SizedBox(height: 40) cria um espaço vertical de 40 pixels antes dos botões. A Row organiza os botões horizontalmente e MainAxisAlignment.spaceEvenly distribui o espaço de maneira uniforme entre eles e as extremidades.

### Botão "Sobre o filme"
ElevatedButton(
  style: ElevatedButton.styleFrom(
    backgroundColor: Colors.indigo[500],
    foregroundColor: Colors.white,
    padding: const EdgeInsets.symmetric(
      horizontal: 25,
      vertical: 18,
    ),
    side: const BorderSide(color: Colors.white, width: 2),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(12),
    ),
    elevation: 6,
  ),
  onPressed: () {
    Navigator.push(
      context,
      MaterialPageRoute(builder: (context) => const Filme()),
    );
  },
  child: const Text(
    "Sobre o filme",
    style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
  ),
),


ElevatedButton cria um botão que pode ser pressionado pelo usuário. ElevatedButton.styleFrom() permite personalizar sua aparência, definindo cor de fundo, cor dos elementos internos, espaçamento, borda, formato, arredondamento dos cantos e nível de sombra. O onPressed define o que acontece quando o botão é pressionado.

Navegação para a página do filme
Navigator.push(
  context,
  MaterialPageRoute(builder: (context) => const Filme()),
);


Navigator.push() adiciona uma nova página à pilha de navegação. context identifica o local atual da aplicação, MaterialPageRoute cria a rota utilizando o padrão do Material Design e Filme() representa a página que será aberta. Assim, ao pressionar "Sobre o filme", o usuário é direcionado para a classe Filme.

### Botão "Curiosidades"

O segundo botão possui praticamente a mesma estrutura visual do primeiro:

ElevatedButton(
  style: ElevatedButton.styleFrom(
    backgroundColor: Colors.indigo[500],
    foregroundColor: Colors.white,
    padding: const EdgeInsets.symmetric(
      horizontal: 25,
      vertical: 18,
    ),
    side: const BorderSide(color: Colors.white, width: 2),
    shape: RoundedRectangleBorder(
      borderRadius: BorderRadius.circular(12),
    ),
    elevation: 6,
  ),
  onPressed: () {
    Navigator.push(
      context,
      MaterialPageRoute(
        builder: (context) => const Curiosidades(),
      ),
    );
  },
  child: const Text(
    "Curiosidades",
    style: TextStyle(fontSize: 16, fontWeight: FontWeight.bold),
  ),
),


A diferença está na ação executada ao pressionar o botão:

builder: (context) => const Curiosidades(),


Nesse caso, o usuário é direcionado para a página Curiosidades.

## Página Filme

<img width="1917" height="908" alt="Captura de tela 2026-09-03 235522" src="https://github.com/user-attachments/assets/18a81dd6-6712-4491-a201-5cd0365c28d9" />

### Importações
import 'dart:convert'; <br>
import 'package:flutter/material.dart'; <br>
import 'package:flutter/services.dart'; <br>
import 'package:trabalho_chapeuzinho/secao.dart';


dart:convert é utilizado para converter o conteúdo JSON em estruturas que o Dart consegue manipular. material.dart disponibiliza os widgets visuais do Flutter, services.dart permite acessar o arquivo JSON armazenado nos assets através do rootBundle e secao.dart importa o widget personalizado Secao.

### Classe Filme
class Filme extends StatefulWidget {
  const Filme({super.key});

  @override
  State<Filme> createState() => _FilmeState();
}


Filme utiliza StatefulWidget porque os dados da página são carregados de maneira assíncrona. Inicialmente, as listas estão vazias e, depois que o JSON é carregado, a interface precisa ser reconstruída para mostrar as informações. Por isso é utilizado o estado _FilmeState.

Listas que armazenam os dados
class _FilmeState extends State<Filme> {
  List<dynamic> imagens = [];
  List<dynamic> conteudo = [];


São utilizadas duas listas: imagens, que armazena os dados das imagens provenientes do JSON, e conteudo, que armazena textos e títulos. dynamic permite que os elementos tenham estruturas variadas, como os objetos obtidos após a decodificação do JSON. Inicialmente, ambas as listas estão vazias.

initState()
@override
void initState() {
  super.initState();
  readJson();
}


initState() é executado quando o StatefulWidget é inicializado. Nesse projeto, ele chama readJson(), fazendo com que o arquivo JSON comece a ser carregado assim que a página é aberta.

### Leitura do JSON
Future<void> readJson() async {
  final String response =
      await rootBundle.loadString('assets/midias.json');

  final List<dynamic> data = json.decode(response);

  setState(() {
    imagens = data[0]['imagens'];
    conteudo = data[0]['conteudo'];
  });
}


Esse é um dos principais trechos do projeto, pois o método readJson() é responsável por carregar, interpretar e armazenar os dados do arquivo midias.json.

Future<void> indica que o método executa uma operação que pode ser concluída posteriormente, enquanto async permite executar operações assíncronas. rootBundle.loadString() carrega o arquivo assets/midias.json e armazena seu conteúdo como uma String. Em seguida, json.decode(response) converte o texto JSON em uma estrutura que pode ser manipulada pelo Dart. Por fim, setState() atualiza as listas imagens e conteudo e faz o Flutter reconstruir a interface para apresentar os dados carregados.

### Indicador de carregamento
if (conteudo.isEmpty || imagens.isEmpty) {
  return const Scaffold(
    backgroundColor: Color(0xFF1A1A1A),
    body: Center(
      child: CircularProgressIndicator(color: Colors.red),
    ),
  );
}


Esse trecho verifica se os dados ainda não foram carregados. A condição conteudo.isEmpty || imagens.isEmpty verifica se uma das listas está vazia. Enquanto isso acontece, é exibido um CircularProgressIndicator, que apresenta um círculo vermelho de carregamento ao usuário.

### Seleção do conteúdo
final txtConteudo = conteudo[0];


O projeto utiliza índices para acessar os diferentes conteúdos armazenados no JSON. O índice 0 corresponde à Ficha técnica, portanto txtConteudo passa a representar esse objeto específico. Dessa forma, é possível acessar txtConteudo['titulo'] e txtConteudo['texto'].

### Estrutura da página Filme
return Scaffold(
  backgroundColor: Color(0xFF1A1A1A),

  appBar: AppBar(
    title: Text(
      "Sobre: Deu a Louca na Chapeuzinho",
      style: TextStyle(
        color: Colors.white,
        fontWeight: FontWeight.bold,
      ),
    ),
    backgroundColor: Colors.red.shade800,
  ),

  body: SingleChildScrollView(
    ...
  ),
);


O Scaffold estrutura a página e o AppBar mantém o mesmo padrão visual da página inicial. O SingleChildScrollView permite que o conteúdo seja rolado verticalmente, algo necessário porque a página possui ficha técnica e vários personagens.

SingleChildScrollView
body: SingleChildScrollView(
  padding: EdgeInsets.all(16),
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.start,
    children: [


O SingleChildScrollView permite rolar a página quando seu conteúdo ultrapassa o espaço disponível. padding: EdgeInsets.all(16) cria um espaço de 16 pixels entre o conteúdo e as bordas da tela. Dentro dele, um Column organiza os elementos verticalmente.

### Título "Ficha técnica"
Center(
  child: Text(
    txtConteudo['titulo'],
    style: TextStyle(
      color: Colors.white,
      fontSize: 30,
      fontWeight: FontWeight.bold,
    ),
  ),
),


O Text apresenta o título armazenado no JSON. Como txtConteudo representa o primeiro objeto de conteudo, txtConteudo['titulo'] retorna "Ficha técnica". O Center centraliza o título, enquanto o TextStyle define a cor branca, tamanho 30 e negrito.

### Linha decorativa
Center(
  child: Container(
    height: 4,
    width: 80,
    decoration: BoxDecoration(
      color: Colors.red,
      borderRadius: BorderRadius.circular(10),
    ),
  ),
),


Esse Container possui função puramente decorativa e cria uma pequena linha vermelha abaixo do título. height: 4 define sua altura, width: 80 define sua largura e borderRadius arredonda suas extremidades.

### Cartão da ficha técnica
Container(
  width: double.infinity,
  padding: EdgeInsets.all(12),
  decoration: BoxDecoration(
    color: Color(0xFF292929),
    borderRadius: BorderRadius.circular(15),
    border: Border.all(
      color: Colors.red.shade700,
      width: 2,
    ),
  ),
  child: Secao(
    endereco: [imagens[0]['endereco']],
    texto: txtConteudo['texto'],
    tamanho: 300,
  ),
),


Esse Container funciona como um cartão visual para apresentar a ficha técnica. width: double.infinity faz o cartão ocupar toda a largura disponível, enquanto padding cria 12 pixels de espaço interno. BoxDecoration define o fundo cinza escuro, as bordas arredondadas e a borda vermelha de 2 pixels.

O conteúdo é fornecido pelo widget personalizado Secao. A imagem é obtida por imagens[0]['endereco'], sendo o índice 0 correspondente à imagem filme.jpg. O texto vem de txtConteudo['texto'] e o tamanho da imagem é definido como 300.

### Título do elenco
Center(
  child: Text(
    conteudo[1]['titulo'],
    style: TextStyle(
      color: Colors.white,
      fontSize: 26,
      fontWeight: FontWeight.bold,
    ),
  ),
),


O índice 1 da lista conteudo corresponde ao objeto Elenco no JSON. Por isso, conteudo[1]['titulo'] retorna "Elenco". O título é centralizado e recebe tamanho 26, cor branca e negrito.

### Geração dinâmica dos personagens
if (imagens.isNotEmpty)
  ...imagens.skip(1).map((personagem) {
    return Center(
      child: Container(
        width: 1000,
        margin: EdgeInsets.only(bottom: 15),
        padding: EdgeInsets.all(8),
        decoration: BoxDecoration(
          color: Color(0xFF292929),
          borderRadius: BorderRadius.circular(15),
          border: Border.all(color: Colors.grey.shade700),
        ),
        child: Secao(
          endereco: [personagem['endereco']],
          texto: personagem['legenda'],
          tamanho: 100,
        ),
      ),
    );
  }),


Esse é outro dos trechos mais importantes do projeto. Em vez de criar manualmente um bloco para cada personagem, o código gera os blocos automaticamente a partir das informações existentes no JSON.

imagens.isNotEmpty verifica se a lista possui algum elemento. imagens.skip(1) ignora o primeiro item, pois o índice 0 corresponde à imagem filme.jpg, enquanto os itens seguintes correspondem aos personagens. O map() percorre cada personagem e cria um widget para ele. Dessa maneira, se um novo personagem for adicionado ao JSON, ele poderá aparecer automaticamente na página. O operador ... permite inserir todos os widgets gerados pelo map() dentro da lista children do Column.

### Bloco visual de cada personagem
Center(
  child: Container(
    width: 1000,
    margin: EdgeInsets.only(bottom: 15),
    padding: EdgeInsets.all(8),
    decoration: BoxDecoration(
      color: Color(0xFF292929),
      borderRadius: BorderRadius.circular(15),
      border: Border.all(color: Colors.grey.shade700),
    ),
    child: Secao(
      endereco: [personagem['endereco']],
      texto: personagem['legenda'],
      tamanho: 100,
    ),
  ),
),


Cada personagem é apresentado dentro de um Container. Center centraliza o bloco, width: 1000 define a largura desejada, margin cria 15 pixels de espaço abaixo de cada personagem e padding cria 8 pixels de espaço interno. BoxDecoration define o fundo escuro, as bordas arredondadas e a borda cinza. O widget Secao organiza a imagem e o texto do personagem.

A imagem é obtida através de personagem['endereco'], enquanto a descrição é obtida por personagem['legenda'].

## Widget personalizado — Secao (Seção)

###Importação
import 'package:flutter/material.dart';


Essa importação disponibiliza os widgets e recursos visuais do Flutter utilizados pelo componente.

Declaração
class Secao extends StatelessWidget {
  final List<String> endereco;
  final String texto;
  final double tamanho;


Secao é um widget personalizado criado para evitar a repetição da estrutura de imagem + texto. Ele recebe três informações: endereco, que contém os caminhos das imagens; texto, que será exibido ao lado da imagem; e tamanho, que define a altura da imagem. O uso de final significa que esses valores não são alterados depois que o widget é criado.

### Construtor
const Secao({
  super.key,
  required this.endereco,
  required this.texto,
  required this.tamanho,
});


O construtor define os valores que precisam ser fornecidos quando Secao é utilizado. required indica que os três parâmetros são obrigatórios.

Por exemplo:

Secao(
  endereco: [imagens[0]['endereco']],
  texto: txtConteudo['texto'],
  tamanho: 300,
)

## Estrutura do Secao
return Row(
  children: [
    ...
  ],
);


O Row organiza os elementos horizontalmente. A intenção é apresentar a imagem de um lado e o texto do outro.

### Área das imagens
Expanded(
  flex: 1,
  child: Row(
    children: endereco.map((image) {
      return Expanded(
        child: Image.asset(
          image,
          height: tamanho,
          fit: BoxFit.fitHeight,
        ),
      );
    }).toList(),
  ),
),


O primeiro Expanded reserva uma parte do espaço horizontal para as imagens. flex: 1 define a proporção desse espaço em relação ao Expanded utilizado para o texto. O map() percorre os caminhos armazenados em endereco.

Como as imagens são locais e estão dentro da pasta assets, é utilizado Image.asset() em vez de Image.network(). A propriedade height recebe o valor passado para o widget, sendo 300 para a ficha técnica e 100 para os personagens. BoxFit.fitHeight dimensiona a imagem de acordo com sua altura, mantendo sua proporção.

### Espaçamento e área do texto
const SizedBox(width: 10),


Cria 10 pixels de espaço horizontal entre a imagem e o texto.

Expanded(
  flex: 1,
  child: Text(
    texto,
    style: const TextStyle(
      fontSize: 16,
      color: Colors.white,
    ),
  ),
),


O segundo Expanded reserva a outra parte do espaço para o texto. Como ambos possuem flex: 1, a área disponível é dividida igualmente entre imagem e texto. O Text apresenta o conteúdo recebido pelo parâmetro texto, com fonte tamanho 16 e cor branca.

## Página Curiosidades

<img width="1917" height="911" alt="Captura de tela 2026-09-03 235533" src="https://github.com/user-attachments/assets/6b112310-b644-4912-a1cf-c28b0ca93de7" />

### Importações
import 'dart:convert'; <br>
import 'package:flutter/material.dart'; <br>
import 'package:flutter/services.dart'; <br>
import 'package:trabalho_chapeuzinho/secao.dart';


As importações são praticamente as mesmas da página Filme. Elas permitem interpretar o JSON, carregar o arquivo dos assets, utilizar os widgets do Flutter e utilizar o widget personalizado Secao.

### Estrutura inicial
class Curiosidades extends StatefulWidget {
  const Curiosidades({super.key});

  @override
  State<Curiosidades> createState() => _CuriosidadesState();
}


A página utiliza StatefulWidget porque também precisa carregar os dados do JSON de maneira assíncrona.

### Armazenamento dos dados
class _CuriosidadesState extends State<Curiosidades> {
  List<dynamic> imagens = [];
  List<dynamic> conteudo = [];


Assim como na página Filme, são utilizadas duas listas: imagens, que armazena os caminhos e informações das imagens, e conteudo, que armazena textos e títulos.

### Carregamento do JSON
@override
void initState() {
  super.initState();
  readJson();
}


Quando a página é criada, initState() chama readJson() para carregar os dados.

### Método readJson()
Future<void> readJson() async {
  final String response =
      await rootBundle.loadString('assets/midias.json');

  final List<dynamic> data = json.decode(response);

  setState(() {
    imagens = data[0]['imagens'];
    conteudo = data[0]['conteudo'];
  });
}


Esse método possui a mesma função da página Filme: abre o arquivo midias.json, lê seu conteúdo, converte o JSON, obtém as listas imagens e conteudo e atualiza o estado da página.

### Verificação do carregamento
if (conteudo.isEmpty || imagens.isEmpty) {
  return const Scaffold(
    backgroundColor: Color(0xFF1A1A1A),
    body: Center(
      child: CircularProgressIndicator(color: Colors.red),
    ),
  );
}


Enquanto o JSON não foi carregado, o aplicativo apresenta o indicador circular vermelho. Isso evita tentar acessar informações que ainda não estão disponíveis.

### Seleção das curiosidades
final txtConteudo = conteudo[2];


No JSON, os três objetos da lista conteudo são organizados da seguinte maneira: índice 0 corresponde à Ficha técnica, índice 1 ao Elenco e índice 2 às Curiosidades. Por isso, conteudo[2] é utilizado para obter o conteúdo da seção de curiosidades.

### Estrutura visual da página
return Scaffold(
  backgroundColor: const Color(0xFF1A1A1A),
  appBar: AppBar(
    title: const Text(
      "Sobre: Deu a Louca na Chapeuzinho",
      style: TextStyle(
        color: Colors.white,
        fontWeight: FontWeight.bold,
      ),
    ),
    backgroundColor: Colors.red.shade800,
  ),
  body: SingleChildScrollView(
    padding: const EdgeInsets.all(16),
    child: Column(
      children: [


A estrutura segue o mesmo padrão visual das demais páginas: Scaffold como estrutura principal, AppBar como barra superior, SingleChildScrollView para permitir rolagem e Column para organizar os elementos verticalmente.

### Título das curiosidades
Text(
  txtConteudo['titulo'],
  style: const TextStyle(
    color: Colors.white,
    fontSize: 30,
    fontWeight: FontWeight.bold,
  ),
),


O título é obtido diretamente do JSON através de txtConteudo['titulo']. Nesse caso, o resultado é "Curiosidades". O texto é apresentado em branco, com tamanho 30 e negrito.

### Cartão das curiosidades
Container(
  width: double.infinity,
  padding: const EdgeInsets.all(12),
  decoration: BoxDecoration(
    color: const Color(0xFF292929),
    borderRadius: BorderRadius.circular(15),
    border: Border.all(
      color: Colors.red.shade700,
      width: 2,
    ),
  ),
  child: Secao(
    endereco: [imagens[0]['endereco']],
    texto: txtConteudo['texto'],
    tamanho: 300,
  ),
),


Esse Container cria o cartão onde ficam as curiosidades. Sua aparência é configurada por BoxDecoration, utilizando fundo cinza escuro, bordas arredondadas e borda vermelha. O widget Secao é reutilizado para apresentar a imagem do filme e o texto das curiosidades. A imagem utilizada é imagens[0]['endereco'], pois o primeiro item do array de imagens corresponde à imagem principal do filme.

## Estrutura do JSON

O arquivo midias.json funciona como uma fonte de dados para o aplicativo. Sua estrutura principal é:

[
    {
        "imagens": [...],
        "conteudo": [...]
    }
]


O JSON possui uma lista principal contendo um objeto, e esse objeto possui duas propriedades principais: imagens e conteudo.

### Array imagens
"imagens": [
    {
        "endereco": "assets/filme.jpg",
        "legenda": "",
        "origem": "https://www.imdb.com/pt/title/tt0443536/"
    },
    {
        "endereco": "assets/chapeuzinho.webp",
        "legenda": "Chapeuzinho Vermelho Puckett - Mabel Cezar/Roberta Di Angellis",
        "origem": "https://dublagem.fandom.com/wiki/Deu_a_Louca_na_Chapeuzinho"
    }
]


O array imagens armazena as informações relacionadas às imagens utilizadas no aplicativo. Cada objeto possui três propriedades: endereco, que indica o caminho do arquivo de imagem; legenda, que contém a descrição associada à imagem; e origem, que informa a fonte utilizada para obter a informação ou imagem.

No projeto, o campo endereco é utilizado pelo Image.asset() para carregar as imagens locais.

### Imagens locais
"endereco": "assets/filme.jpg"


O caminho indica que a imagem está armazenada localmente dentro da pasta assets. Por isso, no widget Secao, é utilizado:

Image.asset(image)


em vez de:

Image.network(image)


Image.asset é apropriado para arquivos que fazem parte do próprio aplicativo.

### Legenda dos personagens
"legenda": "Chapeuzinho Vermelho Puckett - Mabel Cezar/Roberta Di Angellis"


O campo legenda armazena o texto apresentado ao lado da imagem do personagem. Esse conteúdo é passado para o widget Secao através de:

texto: personagem['legenda']


Assim, cada personagem recebe automaticamente sua própria descrição.

### Array conteudo
"conteudo": [
    {
        "titulo": "Ficha técnica",
        "texto": "Título: Hoodwinked! ..."
    },
    {
        "titulo": "Elenco",
        "texto": ""
    },
    {
        "titulo": "Curiosidades",
        "texto": "Orçamento independente: ..."
    }
]


O array conteudo armazena os textos utilizados nas diferentes páginas e seções do aplicativo. Os objetos estão organizados por índice: 0 para ficha técnica, 1 para elenco e 2 para curiosidades. O aplicativo acessa essas informações utilizando conteudo[0], conteudo[1] e conteudo[2].

## Funcionamento geral do projeto

O aplicativo começa pelo main.dart, que abre a página inicial. Nela, o usuário pode escolher entre "Sobre o filme" e "Curiosidades". As duas páginas carregam as informações do mesmo arquivo midias.json, que fornece caminhos das imagens, legendas dos personagens, textos e títulos.

O widget personalizado Secao organiza a apresentação de imagem + texto, evitando a necessidade de repetir a mesma estrutura de código em diferentes partes do aplicativo.

### Resumo dos principais elementos utilizados
* MaterialApp:	Estrutura principal do aplicativo <br>
* Scaffold:	Estrutura das páginas <br>
* AppBar:	Barra superior com título e ícone <br>
* Column:	Organização vertical dos elementos <br>
* Row:	Organização horizontal <br>
* Center:	Centralização de elementos <br>
* Container:	Criação dos cartões e elementos decorativos <br>
* Text:	Exibição de títulos e informações <br>
* TextStyle:	Formatação dos textos <br>
* ElevatedButton:	Botões da página inicial <br>
* Navigator.push:	Navegação entre páginas <br>
* MaterialPageRoute:	Criação das rotas de navegação <br>
* SingleChildScrollView:	Permite rolagem das páginas <br>
* SizedBox:	Criação de espaçamentos <br>
* Expanded:	Divisão do espaço entre imagem e texto <br>
* Image.asset:	Carregamento das imagens locais <br>
* BoxDecoration:	Fundo, bordas e arredondamento dos cartões <br>
* StatefulWidget:	Páginas que carregam dados do JSON <br>
* StatelessWidget:	Widgets sem estado mutável <br>
* rootBundle.loadString():	Leitura do arquivo JSON <br>
* json.decode():	Conversão do JSON em dados Dart <br>
* setState():	Atualização da interface após carregar o JSON <br>
* map():	Criação dinâmica dos blocos dos personagens <br>
* skip(1):	Ignora a primeira imagem, que é a imagem do filme <br>
* Secao:	Widget personalizado para reutilizar a estrutura imagem + texto <br>
* List<dynamic>:	Armazenamento dos dados provenientes do JSON


