# Display Flex

    Vamos fazer um aprendizado pratico sobre
    Display Flex para poder organizar nossos sites
    e tornalos responsivos de fato.

## FlexBox

    O Flexbox é diferente pois tem propriedades que se 
    aplicam apenas ao elemnto pai  e outras que se aplicam 
    apenas nos elementos filhos para poder distribuir da maneira que queremos.

    Mas os elemntos Pai podem ser avós e os elemntos filhos podem ser pai...
    Voce vai entender com o decorrer da explicação. Respira

        - A GRANDE FAMILIA -


### Container - Elemento Pai

    Propriedades que vão dentro do elemento pai: 

#### Display Flex

    Por regra o Display: Flex; inicia sendo Row (linha)
    mas atraves do flex-direction podemos mudar essa distribuição para Column (Coluna),
    e tambem para row-reverse e column reverse. 

#### Wrap 

    Os itens filhos não crescem mais do que o Elemento Pai,
    porque ele ja vem por padrão como Flex-warp: nowarp;
    mas se mudarmos para Flex-warp: warp; essa regra não se aplica
    e aí sim os elementos filhos crescem conforme seus tamanhos desejados
    e no warp-reverse inverte a ordem apenas. 

#### Flow

    O flex-flow:  é um atalho para utilizar a direção, e o Warp;
    Bem dessa forma que expliquei hehe

#### Justify - Content 

    Pense como a formatação de texto: Justificado a Esquerda, Centralizado, Justificado a Direita...
    É basicamente isso mas com nomenclaturas diferentes
    
    Center: Centralizado 
    Flex-Start: Da esquerda para direita (Como se lê)
    Flex-End: Da direita para a esquerda (Como se lê mangá)

    Mas tambem temos os espaços ou Spaces - 

    Space-Between: Da espaçamento para todo mundo ao maximo
    Space-Around: Cria um espaço entre os itens 
    Space-Envely: Cria um espaçamento igualmente entre os itens.

    Sempre vai ir na direção do eixo principal, isso é definido no flex-direction
    Column = Vertical    ...  Row = Horizontal 

#### Align - Items

    Acaba sendo meio parecido com o Justify-Content,
    mas ele alinha conforme o eixo secundario... Como assim?

    No column o eixo principal é vertical então nesse caso... 
    O eixo secundario = horizontal 

    No Row o eixo principal é horizontal... voce ja entendeu né...
    O eixo secundario = vertical

    Na duvida vai fuçando e tentando que vai dar bom hehe

    Lembre se tiver uma quebra de linha, ele vai jogar o item para tentar encaixar
    ele e pode vir a criar um espaçamento entre eles. 

#### Align - Content 

    Segue a mesma fórmula do seu irmão Align-items, 
    mas ele é mais inclusivo... então leva todo mundo junto e não
    cria o espaçamento entre eles. 

#### Gap

    O Gap ele cria um espaçamento padrão entre os itens. 


### Elementos Filhos

    Propriedades que vão dentro do elemento filho: 

#### Flex - Basis

    Nos permite colocar o tamanho exato de item,
    cria uma classe especifica para ele antes...
    A mudança de tamanho se da conforme a base do eixo principal
    (Ja falamos sobre o eixo.)

#### Flex - Grow e Shrink 

    O Flex-Grow determina quanto o(s) item(s) vai crescer na responsividade 
    da tela 1 - Uniforme, 2 - Dobro, 3 - Triplo... 

    Agora o Flex-Shrink é o contrario, ele define o quanto vai diminuir.

#### Flex

    O Flex é um atalho para os três acima, 
    Se escreve bem na order que esta Flex: Basis Grow Shrink;

#### Order 

    Ele ajuda a inverter as ordens dos Items 
    Usado caso tenha muitos items

### Align-Self 

    O Align-Self é importante porque ele muda apenas um dos items (Self)
    Então pensa... nós temos 20 itens e queremos mudar apenas o 12
    Não precisa fazer todo um processo pra isso, apenas usar o Align-self
    As suas variaveis são: Center, Flex-Start, Flex-End... 


