O DSGTools, complemento para o QGIS, é desenvolvido pela Diretoria de Serviço Geográfico (DSG), do Exército Brasileiro (EB), a fim de fornecer ferramentas para auxílio nas atividades de preparo e emprego da tropa. Tais funcionalidades são desenvolvidas em concordância com Manual de Geoinformação e Caderno de Instrução de Geoinformação e com o _feedback_ dos alunos dos Estágios Básico e Avançado de Geoinformação para Corpo de Tropa bem como de demais usuários do plugin, visando também facilitar sua utilização por OM de Corpo de Tropa. Este manual está dividido em tópicos de acordo com suas funcionalidades. 

Atualmente o plugin conta com 18 recursos apresentados a seguir.

## BDGEx

O submenu "BDGEx" permite acesso direto a serviços geoespaciais disponibilizados pelo Banco de Dados Geográficos do Exército a partir do QGIS.

O plugin permite a visualização de:

* __Cartas Topográficas__: cartas topográficas nas escalas 1:250.000 a 1:25.000 e mosaico multiescala;
* __Camadas de cobertura terrestre__: estão disponíveis as coberturas terrestres Landsat 7, RapidEye e camadas SAR e True Color;
* __Informações de terreno__: camadas com informações de curvas de nível e modelos digitais de superfície;
* __Informações auxiliares__: informações políticas do Brasil, tais como camadas vetoriais de estados, cidades e capitais brasileiras além de uma camada matricial com as três informações presentes; e
* __Índices de produtos__: arquivos raster ilustrando as cartas topográficas e vetoriais disponíveis no BDGEx do território brasileiro nas escalas 1:25.000 a 1:250.000.

![acesso ao BDGEx pelo DSGToolsOP.](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/bdgex.png)

## Simbologia militar

Ferramenta que cria um banco de dados com local e nome definidos pelo usuário. Esse banco contém camadas com simbologia militar preestabelecidas, empregando a simbologia prevista no manual MD33-M-02. Atualmente consta com as camadas de simbologia contidas na imagem a seguir.

Com tal ferramenta também é possível carregar um banco de dados já criado anteriormente ou em outro dispositivo.

![simbologia militar](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/simbmil.png)

![camadas de simbologia](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/simblayers.png)

## Localizar folha topográfica por região

Ferramenta que permite identificar as folhas topográficas que cobrem determinada região, identificando as folhas por Índice de Nomenclatura e MI. Após determinar as folhas é possível exportar a lista em arquivo de texto em formatos .txt e .csv.

A definição da região de busca pode ser feita desenhando um retângulo sobre a área desejada, iniciando segurando no botão esquerdo do mouse arrastando sobre a área desejada e soltando o botão ao final, usando o botão `Box`, ou, selecionando uma geometria do tipo polígono já existente, usando o botão `Geometria`.

![localizar folha topográfica](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/miarea.png)

## Declinação magnética e convergência meridiana

Calcula a declinação magnética e convergência meridiana para um ponto qualquer do mapa selecionado pelo usuário.

Uma janela será aberta na lateral do QGIS com botão `Ativar`. Ao apertar o botão o mouse se tornará uma cruzeta no mapa do QGIS, clicando com botão esquerdo do mouse no mapa os valores na janela serão atualizados para os valores de declinação magnética e convergência meridiana no ponto clicado.

![calculadora de declinação magnética e convergência meridiana](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/convdecl.png)

## Traçar perfil do terreno

Ferramenta que cria o perfil do terreno no caminho definido pelo usuário, usando modelo digital de terreno escolhido. Permitindo salvar o perfil traçado em arquivo de imagem .png ou .svg.

Ao ativar a ferramenta uma janela se abre na parte inferior da tela do QGIS. No canto direito é possível escolher o modelo digital de terreno que será usado para obter os dados altimétricos. Bem como o `Modo de traçado`, que define se será usada uma linha já existente que será selecionada ou se o caminho será desenhado pelo usuário.

Caso o usuário queira desenhar a linha, o botão esquerdo adiciona novos vértices a linha, duplo clique com botão esquerdo encerra construção da linha e botão direito cancela a operação. Para o modo de seleção de linha já existente, basta clicar sob a linha desejada.

Ao clicar om botão direito a ferramenta é cancelada, sendo necessário clicar novamente no botão `Ativar` no lado esquerdo.

Na parte central é exposto o gráfico com perfil do terreno, é possível deslocar o gráfico segurando o botão esquerdo do mouse enquanto se arrasta o gráfico na direção desejada. Para alterar a escala do gráfico basta segurar o botão direito do mouse enquanto se move o mesmo. A direita do gráfico é possível definir manualmente os valores máximo e mínimo do gráfico.

Na parte inferior existem os botões de `Reenquadrar`, que volta o gráfico para sua posição e escala iniciais, e `Salvar como`, que permite exportar o gráfico gerado para arquivo de imagem em formato .png ou .svg.

![traçar perfil do terreno](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/terrainprofile.png)

## Mapa de visibilidade

A partir de um modelo digital de terreno, posição e altura do observador, e distância máxima de visibilidade, esta ferramenta gera um arquivo raster com as regiões visíveis ao observador.

Na janela que se abre ao iniciar a ferramenta é possível escolher o arquivo raster do modelo digital de terreno, a altura do observador (em metros), a distância máxima de visibilidade (em unidades do mapa, `-1` para sem limite) e o local do arquivo de saída.

Ao usar o botão `Ativar` o mouse se tornará uma cruzeta no mapa do QGIS, clicando com botão esquerdo do mouse sobre o mapa uma janela será exibida, nela o usuário deve confirmar as coordenadas entradas ou, caso deseje, digitar outras, e seu sistema de coordenadas.

Após entrar com as coordenadas o processamento será feito, com o raster de visibilidade sendo importado automaticamente no QGIS.

Os formatos aceitos de coordenadas são os seguintes.

Formato | Descrição
------------|------------------------------------
GGMMSS.S | Usado para coordenadas geográficas. Ex.: -433000 para -43º30'
Decimal | Usado para coordenadas em geral, geográficas ou projetadas, em número decimal, com separador `.`. Ex.: -43.5, 687991
GrauºMinuto'Segundo" | Usado para coordenadas geográficas. Ex.: -43º30'00", -23º00'00"

![mapa de visibilidade](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/vismap.png)

![definção do ponto de visada](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/obspoint.png)

## Sombrear terreno

Ferramenta que calcula posição do sol em dado local, em dado momento e, com base nessa posição, cria um arquivo raster do terreno sombreado.

Na janela que se abre ao iniciar a ferramenta é possível escolher o modelo digital de terreno base que será usado como base para o sombreamento, data e hora desejado para o cálculo da posição, e local de nome do arquivo de saída.

Ao clicar no botão `Ativar` o mouse se tornará uma cruzeta no mapa do QGIS, clicando com botão esquerdo do mouse no mapa o processamento será feito usando o ponto clicado e os dados de de dia e hora. O arquivo raster gerado é importado automaticamente no QGIS.

![sombrear terreno](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/terrainshader.png)

## Corredores de mobilidade

Ferramenta que, utilizando de um modelo digital de terreno, classifica automaticamente o espaço de acordo com as Diretrizes de Trafegabilidade do Exército Brasileiro para viaturas sobre rodas, viaturas sobre lagartas e tropas a pé. O objetivo é definir as regiões do terreno cujas declividades restrinjam o movimento total ou parcialmente.

Ao ativar a ferramenta uma janela será aberta, nela será escolhido o modelo digital de terreno base, lista de camadas restritivas (ex.: florestas, rios, etc), e uma tabela, a ser preenchida pelo usuário, contendo o nome do meio de deslocamento e suas inclinações mínima e máxima para classificação do terreno (ângulos em graus, nos formatos apresentados abaixo). Na parte inferior há opção de exportar a tabela preenchida para arquivo de texto em formato .csv ou importar uma tabela feita anteriormente e salva no mesmo formato .csv.

O resultado gerado será um arquivo temporário adicionado ao QGIS, podendo ser exportado pelo mesmo. Tal arquivo terá as zonas de mobilidade de cada item de tabela com seu respectivo nome preenchido anteriormente. 

Formato | Descrição
------------|------------------------------------
GGMMSS.S | Usado para coordenadas geográficas. Ex.: -433000 para -43º30'
Decimal | Usado para coordenadas em geral, geográficas ou projetadas, em número decimal, com separador `.`. Ex.: -43.5, 687991
GrauºMinuto'Segundo" | Usado para coordenadas geográficas. Ex.: -43º30'00", -23º00'00"

![corredores de mobilidade](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/mobpath.png)

## Criação de pontos por coordenadas

Cria pontos na camada selecionada a partir das coordenadas digitadas na janela que se abre.

As coordenadas devem estar em um dos formatos possíveis, sendo eles de acordo com a tabela abaixo.

Formato | Descrição
------------|------------------------------------
GGMMSS.S | Usado para coordenadas geográficas. Ex.: -433000 para -43º30'
Decimal | Usado para coordenadas em geral, geográficas ou projetadas, em número decimal, com separador `.`. Ex.: -43.5, 687991
GrauºMinuto'Segundo" | Usado para coordenadas geográficas. Ex.: -43º30'00", -23º00'00"

As coordenadas podem ser digitadas ou lidas a partir de arquivo no formato ".csv".

Após entrar as coordenadas (SRC) deve ser definido o sistema de coordenadas das mesmas, na parte inferior da janela. As opções são:

Opção| Descrição
------------|------------------------------------
Mesmo SRC do projeto | Considera que as coordenadas estão no sistema de coordenadas da tela principal do QGIS
Mesmo SRC da camada de destino  | Considera que as coordenadas estão no sistema de coordenadas da camada selecionada para geração
Outro SRC | Considera que as coordenadas estão no sistema de coordenadas que será definido pelo usuário no botão ao lado `Selecionar`

![criação de pontos por coordenadas](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/numdig.png)

![exemplo de arquivo csv](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/csvfile.png)

## Mover pontos por coordenadas

Ferramenta que permite editar a localização de um ponto escolhido pelo usuário por meio da edição de suas coordenadas.

Ao clicar na ferramenta o mouse se tornará uma cruzeta no mapa do QGIS, clicando com botão esquerdo do mouse no ponto que se deseja editar uma nova janela se abrirá contendo os valores atuais de coordenadas do ponto, conforme figura a seguir. Sendo possível também escolher o sistema de coordenadas que as coordenadas digitadas estão, usando por padrão o sistema da camada original.

Os formatos aceitos de coordenadas são os seguintes:

Formato | Descrição
------------|------------------------------------
GGMMSS.S | Usado para coordenadas geográficas. Ex.: -433000 para -43º30'
Decimal | Usado para coordenadas em geral, geográficas ou projetadas, em número decimal, com separador `.`. Ex.: -43.5, 687991
GrauºMinuto'Segundo" | Usado para coordenadas geográficas. Ex.: -43º30'00", -23º00'00"

![mover pontos por coordenadas](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/vertexedit.png)

## Criação de pontos por azimute e distância

Ferramenta permite a criação de novos pontos a partir de um ponto base, azimute e distância.

A ferramenta adiciona um botão à barra superior do QGIS, ![](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/azimuthdistanceicon.png), quando esse botão é clicado o mouse se tornará uma cruzeta no mapa do QGIS, clicando com botão esquerdo do mouse sobre um ponto já existente no mapa as serão abertas duas janelas, a primeira para entrada da distância (em unidades do mapa) e, em seguida, do azimute, nos formatos aceitos, descritos abaixo.

Formato | Descrição
------------|------------------------------------
GGMMSS.S | Usado para coordenadas geográficas. Ex.: -433000 para -43º30'
Decimal | Usado para coordenadas em geral, geográficas ou projetadas, em número decimal, com separador `.`. Ex.: -43.5, 687991
GrauºMinuto'Segundo" | Usado para coordenadas geográficas. Ex.: -43º30'00", -23º00'00"

![criação de pontos por azimute e distância](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/azimuthdistance.png)

## Geocodificação

A partir de um arquivo CSV contendo endereços (e opcionalmente outros dados), determina a localização geográfica dos mesmos, criando uma camada de pontos atributados com os valores constantes do arquivo. Realiza também o processo inverso: dada uma camada de pontos, determina o endereço de cada um, adicionando um novo atributo com estes valores à camada. É necessário que o usuário tenha uma chave para usar uma das API disponíveis.

Para geocodificação direta é necessário escolher o arquivo .csv de entrada. Em seguida, nas caixas da direita, devem ser definidos os campos do arquivo .csv que contém os dados solicitados (Logradouro, Bairro, etc) para o caso de `Endereços fragmentados em campos`, ou, escolher o campo que contém o endereço completo em único atributo `Endereço em campo único`.

Para geocodificação reversa basta escolher a camada de pontos e definir o nome do novo atributo que será gerado que conterá os endereços encontrados.

Na parte inferior é possível escolher o serviço de geocodificação e a chave de API do mesmo (a qual deve ser obtida no site do próprio serviço).

Ao apertar o botão `Geocodificar`, na parte inferior, o processamento será iniciado.

![geocodificação](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/geocode.png)

## Gerador de azimute e distância

Ferramenta que gera uma lista de azimutes e distâncias a partir de uma sequência de pontos ou de linhas e polígonos selecionados. O ponto base, azimutes e distâncias podem ser exportados para um arquivo de texto em formato .csv

Uma janela será aberta na lateral do QGIS com botão `Selecionar geometria ou pontos`. Quando esse botão é clicado o mouse se tornará uma cruzeta no mapa do QGIS, clicando com botão esquerdo do mouse sobre uma geometria do tipo polígono ou linha os azimutes e distâncias serão calculados e exibidos na área abaixo do botão. Para selecionar uma série de pontos basta clicar em todos os pontos desejados e, ao final, clicar novamente no botão `Selecionar geometria ou pontos`.

Os azimutes podem ser gerados em graus decimais ou no formato GrauºMinuto'Segundo", para escolher basta clicar na opção desejada entre os dois disponíveis abaixo do botão `Selecionar geometria ou pontos`.

Na parte inferior é possível exportar a lista de azimutes e distâncias geradas para arquivo de texto em formato .csv.

Formato | Descrição
------------|------------------------------------
GGMMSS.S | Usado para coordenadas geográficas. Ex.: -433000 para -43º30'
Decimal | Usado para coordenadas em geral, geográficas ou projetadas, em número decimal, com separador `.`. Ex.: -43.5, 687991
GrauºMinuto'Segundo" | Usado para coordenadas geográficas. Ex.: -43º30'00", -23º00'00"

![gerador de azimute e distância](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/azimuthgen.png)

## Geração de área de alcance de armamento

Ferramenta permite a criação de uma zona de tiro a partir de um ponto base, azimute, alcance do do armamento e ângulo de abertura da zona.

A ferramenta adiciona um botão à barra superior do QGIS, ![](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/arearangeicon.png), quando esse botão é clicado o mouse se tornará uma cruzeta no mapa do QGIS, clicando com botão esquerdo do mouse sobre um ponto já existente no mapa as serão abertas três janelas, a primeira para entrada do alcance (em unidades do mapa), a segunda para entrada do azimute, e a última para entrada do ângulo de abertura da zona a ser criada. Ângulo nos formatos aceitos, descritos abaixo.

Formato | Descrição
------------|------------------------------------
GGMMSS.S | Usado para coordenadas geográficas. Ex.: -433000 para -43º30'
Decimal | Usado para coordenadas em geral, geográficas ou projetadas, em número decimal, com separador `.`. Ex.: -43.5, 687991
GrauºMinuto'Segundo" | Usado para coordenadas geográficas. Ex.: -43º30'00", -23º00'00"

![geração de área de alcance de armamento](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/arearange.png)

## Plano de chamada

A partir de endereços geocodificados, pontos gerados previamente com ferramenta ‘Geocodificação’, agrupa os pontos através de algoritmos de proximidade espacial, visando subdividir o espaço em regiões de atuação e definir centros de atuação mais justos que distribuam uniformemente as distâncias entre o mesmo e cada ponto.

Na janela que se abre ao iniciar a ferramenta é possível escolher a camada de pontos e o número dos pontos de encontro. Ao usar o botão `Ativar` as regiões de atuação e pontos de encontro no centro dessas áreas são geradas e adicionadas como camadas temporárias no QGIS, `Zonas` e `Pontos de encontro`, podendo ser exportadas pelo próprio QGIS.

![plano de chamada](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/rendezvous.png)

## Calculadora de coordenadas e dimensões

Calcula as coordenadas geográficas e projetadas dos centroides de todas as feições da camada escolhida, bem como suas dimensões (comprimento, perímetro, área). Ao escolher uma camada, automaticamente serão filtradas as dimensões possíveis, conforme quadro abaixo.

Tipo de geometria | Dimensões possíveis
------------|------------------------------------
Ponto | Nenhum
Linha | Comprimento
Ponto | Perímetro e Área

No lado direito estarão exibidas caixas com opções de gerar as coordenadas dos centroídes no sistema de coordenada da camada e em coordenadas geográficas (latitude e longitude).

Em seguida, automaticamente serão filtradas as zonas UTM em que as feições da camada estão contidas. Os centroides serão calculados em tais zonas.

Caso o usuário deseje, podem ser geradas em mais zonas, marcando a opção "Gerar coordenadas em outas projeções além da mencionada acima" as caixas abaixo serão habilitadas e será possível marcar as zonas desejadas. Aparecerá também a caixa "Apenas projeções das feições selecionadas", onde serão marcadas apenas as zonas que cruzam as feições selecionadas.

![gerador de campos de dimensões](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/vfieldgen.png)

## Conversor de unidades angulares

Converte ângulos contidos na camada e atributo especificados, de graus decimais para milésimo. O ângulo convertido será salvo na mesma camada em um novo atributo com nome especificado pelo usuário.

![conversor de unidades angulares](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/angconv.png)

## Medição durante aquisição vetorial

Ferramenta que mostra as dimensões da feição enquanto está sendo construída. As dimensões mostradas são o comprimento (para camadas com geometria do tipo linha) ou área (para camadas com geometria do tipo polígono). Para linhas é mostrado o comprimento do segmento atual e o comprimento total da feição. 

A ferramenta adiciona um botão à barra superior do QGIS, ![](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/measuretoolicon.png), quando esse botão está ativo as dimensões são exibidas na tela, sendo atualizadas conforme a feição é construída.

![medição durante aquisição vetorial](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/measuretool.png)

## Mosaicar
Seleciona-se várias camadas para mosaicar, a moldura e é gerado o mosaico. Pode-se  `Associar imagem e polígonos automaticamente` usando o campo "nome" na moldura ou informando o campo da moldura que contém o nome da imagem correspondente àquele polígono. No caso de imagens com paleta pode-se corrigir automaticamente em `Corrigir paleta, se necessário`. Atenção: não corrigr paleta automaticamente quando selecionar outras camadas de apenas uma banda sem ser paleta, como imagens de MDS. 

![mosaicar](https://raw.githubusercontent.com/wiki/dsgoficial/DsgToolsOp/imagens/mosaicar.png)