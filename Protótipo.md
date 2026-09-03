# Protótipo do Aplicativo

---

## Tela 1: Dados e Sinopse do Filme

<img width="360" height="640" alt="pagina1" src="https://github.com/user-attachments/assets/5040f760-5023-4d26-b05d-c9ca70a756f7" />

A Tela 1 apresenta as informações fundamentais e a sinopse da obra. No topo, exibe-se um container centralizado funcionando como barra de título (Text, Filme.titulo) mostrando "Serviços de entrega da kiki". Logo abaixo, posiciona-se a imagem da capa do filme com Image.asset. Na sequência, exibe-se um Card com fundo azul claro contendo o rótulo "sinopse" em destaque (Text) e, logo abaixo, o texto descritivo da sinopse (Text, Filme.sinopse). Em seguida, outro Card com o mesmo padrão visual traz o rótulo "informações" (Text) detalhando os dados técnicos como data de lançamento, direção e roteiristas (Text, Filme.informacoesTecnicas). Na parte inferior da tela, um ícone decorativo fixo do gato Jiji (Image.asset) enfeita o layout. O toque em qualquer elemento de informação dispara o direcionamento para o link oficial do IMDb (Filme.linkImdb) através do url_launcher. No canto superior esquerdo da tela, há uma seta de navegação que permite ao usuário retornar facilmente à página anterior ou navegar entre as telas do aplicativo.

---

## Tela 2: Visão do Diretor

<img width="360" height="640" alt="pagina2" src="https://github.com/user-attachments/assets/d019eb0c-fce0-4228-b927-d4ec67714177" />

A Tela 2 é voltada para a apresentação do criador da obra. O topo traz o título grande centralizado (Text, Diretor.nome) com "TÍTULO (nome do diretor)". Logo abaixo, a tela se divide em uma estrutura lado a lado (Row): do lado esquerdo fica a foto do diretor carregada com Image.asset, e do lado direito um container de texto com a seção "apresentando o diretor" (Text, Diretor.biografia) descrevendo sua trajetória. Na parte central da tela, a imagem da Kiki voando em sua vassoura (Image.asset) atua como elemento decorativo de transição do design. Abaixo dela, encontra-se o bloco "visão do diretor" dentro de um Card azul (Text, Diretor.visaoSobreFilme) detalhando seu conceito sobre o filme. Por fim, um botão na parte inferior em formato de barra ("link") combina o texto com uma ação de clique para executar Diretor.abrirLinkProducao(), abrindo o vídeo do processo de produção no YouTube via url_launcher. No canto superior esquerdo da tela, há uma seta de navegação que permite ao usuário retornar facilmente à página anterior ou navegar entre as telas do aplicativo.

---

## Tela 3: Avaliações do Filme

<img width="360" height="640" alt="pagina3" src="https://github.com/user-attachments/assets/546f7cd6-edb8-42d1-bb26-71993aed15c8" />

A Tela 3 reúne a recepção do público sobre a animação. O topo exibe uma imagem de cena de destaque da Kiki no balcão da padaria, carregada com Image.asset. O corpo da tela é estruturado em uma lista rolável (ListView.builder) percorrendo os itens carregados do arquivo JSON. Cada avaliação é renderizada dentro de um Card retangular azul contendo o texto da crítica e pontuação do espectador (Text, Avaliacao.comentario). Na parte inferior, um botão retangular em destaque com o rótulo "link" utiliza um ElevatedButton que, ao ser clicado, dispara o método AvaliacaoService.abrirLinkAdoroCinema(), abrindo a página de críticas dos leitores no site do AdoroCinema via url_launcher. No canto superior esquerdo da tela, há uma seta de navegação que permite ao usuário retornar facilmente à página anterior ou navegar entre as telas do aplicativo.

