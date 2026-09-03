Esta página descreverá o que foi utilizado dentro do protótipo.

PagInicial
O ponto de entrada do nosso protótipo.

main() e MainApp
Função: Inicializa a aplicação através da classe MainApp, que configura o MaterialApp global.

Propriedades Notáveis:

debugShowCheckedModeBanner: false: Remove a faixa de *debug* do canto superior direito da tela.

home: PagInicial(): Define qual widget será carregado primeiro ao abrir o app.

2. PagInicial (StatelessWidget)

A tela principal do aplicativo. Como o seu estado visual não muda após renderizado, ela herda de StatelessWidget.
Utiliza um Scaffold como base da tela.

Scaffold: Fornece a estrutura visual padrão do Material Design (fundo da tela, barra superior, etc.).

backgroundColor: Color(0xFF1A1A1A): Define um fundo escuro personalizado (cinza bem escuro).
AppBar: A barra de navegação superior do aplicativo.
leading: Icon(Icons.movie): Adiciona um ícone de filme à esquerda da barra.
title: Exibe o texto "Sobre Deu a Louca na Chapeuzinho" em cor branca.
backgroundColor: Colors.red.shade700: Dá um tom de vermelho temático à barra superior.

Body (Corpo da Página): O conteúdo centralizado da tela.
Center: Centraliza os elementos filhos horizontalmente.
Column: Organiza os elementos filhos em uma coluna vertical.
SizedBox(height: 30): Cria um espaçamento fixo de 30 pixels no topo.
Row: Organiza os botões lado a lado na horizontal.
mainAxisAlignment: MainAxisAlignment.spaceAround: Distribui os elementos horizontalmente deixando espaços iguais ao redor deles.

3. Botões de Navegação (FloatingActionButton)
Dois botões flutuantes personalizados permitem acesso para as outras seções do aplicativo.

Botão 1: "Sobre o filme"
backgroundColor: Colors.blueGrey: Define a cor de fundo cinza-azulado.
onPressed: Utiliza a função (Navigator.push) para transicionar o usuário para a página Filme ao ser pressionado.
child: Text("Sobre o filme"): O texto exibido dentro do botão.

Botão 2: "Curiosidades"

backgroundColor: Colors.blueGrey: Define a cor de fundo cinza-azulado.
onPressed: Utiliza a função (Navigator.push) para navegar até a página Curiosidades.

child: Text("Curiosidades"): O texto exibido dentro do botão.
