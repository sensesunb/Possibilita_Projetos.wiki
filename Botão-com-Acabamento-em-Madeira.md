## Descrição

Este módulo tem, por objetivo, desenvolver um botão para o mouse acionado ao apertar uma placa de madeira. O dispositivo consiste em um interruptor eletrônico, ou switch, pressionado entre duas placas de madeira. Duas espumas são posicionadas em torno do interruptor para garantir seu retorno à posição original, após acionado.

O acionador não exige muita força para detectar o clique. Nos testes realizados, o simples peso da mão apoiada sobre a madeira já era capaz de acioná-lo. 

Trata-se de uma solução muito interessante para pessoas que preferem uma vasta superfície de contato, leve e de fácil acionamento.

## Materiais

* Trabalhos em madeira
   * Lápis, ou caneta para marcações;
   * Duas Placas de Madeira MDF;
   * Serra para madeira;
   * Lixa de madeira;
   * Estilete;
   * Cola Quente;
   * 2 pares parafuso e porca;
   * 8 arruelas de parafusos;
   * Espuma anti-impacto  — retirada de caixas de produtos enviados pelo correio;
   * Furadeira com broca de espessura do parafuso e uma de \(0.80mm\);
* Eletrônica
   * Multímetro;
   * Micro Switch — Interruptor de Eletrônica;
   * Ferro de Solda e filamento de estanho;
   * Ponta do Módulo P2.

## Passo a Passo de Montagem

1. Perfurar a placa de madeira para posicionar os parafusos;
   * Marque, com o lápis, quatro pontos nas bordas de uma das placas e dois na outra;
   * Os furos devem estar igualmente espaçados como representado na figura abaixo;
   * Realize os furos com uma broca de espessura similar à dos parafusos escolhidos;
     * A placa de quatro furos será a base do botão e a de dois furos será a parte superior.
   * Confirme que a espessura dos furos está coerente com o tamanho dos parafusos;
     * Em caso negativo, tente aumentar o furo com uma broca mais expessa; 

2. Perfurar a placa de madeira para posicionar o interruptor;
   * Posicione o interruptor de eletrônica centralizado entre dois dos quatro furos da placa base; 
   * Marque a posição de seus terminais na madeira;
   * Realize os furos com a broca de 8mm, tradicional para componentes eletrônicos;
	
3. Colocar dois parafusos na placa base;
   * Insira dois parafusos nos furos mais próximos à posição do interruptor;
   * Fixe-os na posição por meio de suas respectivas porcas;
	
4. Soldar interruptor ao cabo P2;
   * Posicione o cabo P2;
     * O posicionamento correto dos terminais do interruptor nesta etapa é fundamental;
     * Realize o teste de funcionamento de conectividade para identificar quais terminais serão soldados ao cabo P2;
   * Realize a solda do interruptor;
	
5. Colar espumas entre o parafuso e o interruptor;
    * Corte dois pedaços espuma de tamanho adequado para caber entre o interruptor e o parafuso, em ambos os lados;
    * Marque suas posições;
    * Com a cola quente, posicione a espuma e cole-a;
    * Ao final desta etapa, a base deve estar semelhante à mostrada na Figura;

6. Posicione dois parafusos e suas arruelas na placa de madeira superior;
    * Posicione 4 arruelas em cada um dos parafusos da placa superior;
    * Deve estar semelhante à parte superior;
    * Note que as porcas desses parafusos ainda não foram utilizadas;
	
7. Associe a placa base à placa superior e monte o dispositivo;
    * Posicione a placa base acima da placa superior, de forma que seus parafusos se encaixem nos furos da placa base, sem que as arruelas saiam de sua posição;
    * Por fim, feche ambos os parafusos com a porca;
	
## Testes de Funcionamento

### Teste de Conectividade do Botão
Este teste tem, como objetivo, verificar quais dos terminais do botão são conectados após o seu acionamento. Dessa forma, podemos identificar quais botões soldar ao cabo P2 no dispositivo.

1. Coloque o multímetro em modo voltímetro;
2. Posicione os terminais do multímetro em duas pernas lado a lado do botão
   * Neste momento, não nos interessa testar os terminais em diagonal do botão;
3. Certifique-se de que não está presionando o botão e olhe a tela do multímetro;
   * Caso o valor mostrado seja 0, este não é o par de terminais que nos interessa, repita o passo anterior para outros dois terminais lado a lado;
   * Caso o valor seja diferente de 0, pressione o botão e olhe a tela do multímetro; 
     * Caso, ao apertar o botão, o valor se reduza para 0, são estes os terminais que procuramos.
     * Recomenda-se marcá-los com a caneta, ou alguma fita adesiva;

***

# Figuras

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/int_madeira_vistainterna.jpg?raw=true" width="500">
</p><p align="center"> Vista interna do botão com acabamento em madeira. Na imagem, pode-se notar o posicionamento dos furos em ambas as placas. Atenção também para a disposição do interruptor e da espuma na placa base à esquerda. </p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/int_madeira_switch.jpg?raw=true" width="500">
</p><p align="center"> Posicionamento adequado de conexão do botão e do cabo P2 na placa base de madeira. Recomenda-se o teste descrito na sessão acima para verificar quais os terminais do botão devem ser soldados ao cabo P2.</p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/int_madeira_vistainterna.jpg?raw=true" width="500">
</p><p align="center"> Momento de solda do botão na placa base de madeira. Antes de realizar este passo, lembre-se de verificar a posição correta do botão. </p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/madeira_final.jpg?raw=true" width="500">
</p><p align="center"> Resultado final do acionador. </p>   
 