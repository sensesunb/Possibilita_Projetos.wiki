## Materiais Necessários

* Mouse
* Interruptor de campainha
* Cabo USB ou extensão
* Multímetro
* Ferro de solda
* Solda (Estanho)
* Sugador de solda
* Lixa
* Chaves de fenda ou philips
* Descascador de fios ou estilete
	
## Procedimento

**1. Abertura do Mouse**
    
Praticamente todos os nossos trabalhos no mouse serão realizados na placa de circuito impressa (PCB), portanto o primeiro passo é a abertura do dispositivo.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/mouse.jpg?raw=true" width="500">
</p><p align="center"> Mouse com a tampa desencaixada </p>

    	
<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/mouse_aberto_a.jpg?raw=true" width="500">
</p>

<p align="center"> Mouse Aberto </p>
        
<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/mouse_aberto_b.jpg?raw=true" width="500">
</p>

<p align="center"> Mouse Aberto </p>

**2. Reconhecimento dos Botões de Click**

Como o objetivo é modificar os botões de click, é necessário realizar testes na placa para
saber como funcionam os contatos, ou seja, se os terminais do botão estão em curto antes do clique
(normalmente fechado) ou se depois (normalmente aberto). 

Esse teste é realizado com a ajuda de
um dispositivo de medição chamado multímetro. Utiliza-se o teste de continuidade no modo
sonoro (buzzer) que apita quando a resistência é tão baixa que pode-se considerar um curto. 
A figura abaixo demonstra como se fazer esse teste.
		
<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/mouse_teste.jpg?raw=true" width="500">
</p>

<p align="center"> Teste dos botões </p>

Especificamente no nosso mouse, foi descoberto que o botão é normalmente aberto.

**3. Retirada dos Botões**
   
Para retirar os botões, utiliza-se solda, ferro de solda e um sugador de
solda na parte posterior da placa. As figuras \ref{fig:mouse_botoes} à \ref{fig:mouse_post_0} demonstram como o mouse fica após a retirada dos
botões.
 
<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/mouse_com_botoes.jpg?raw=true" width="500">
</p>

<p align="center"> Circuito do mouse ainda com os botões de fábrica </p>


<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/parte_anterior_1botao.jpg?raw=true" width="500">
</p>

<p align="center"> Mouse com apenas um botão </p>

 <p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/parte_posterior_1botao.jpg?raw=true" width="500">
</p>

<p align="center"> Parte posterior da PCB do mouse com apenas um botão </p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/parte_anterior_0botao.jpg?raw=true" width="500">
</p>

<p align="center"> Mouse sem os botões </p>
 

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/parte_posterior_0botao.jpg?raw=true" width="500">
</p>

<p align="center"> Parte posterior da PCB do mouse com os botões removidos </p>

**4. Soldagem dos fios**

Nessa etapa é necessário cortar as pontas do cabo/extensão USB e descascar o cabo para ter acesso aos quatro fios internos. A figura abaixo mostra o cabo USB já descascado.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/Fios%20descascados.jpg" width="500">
</p>

<p align="center"> Cabo USB descascado </p>

Para adicionar os botões externos, separaram-se dois pares de cores dos fios internos do cabo USB. Na foto abaixo o fio branco e o verde fizeram o primeiro par e o fio laranja e o azul fizeram o segundo. Escolheu-se um par de cores e os dois fios desse par foram soldados nos terminais de um botão do mouse. Depois repetiu-se o processo para o segundo botão. As imagens abaixo mostram os fios soldados nos terminais da placa do mouse.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/PCB%20com%20fios.jpg" width="500">
</p>

<p align="center"> Placa do mouse com os fios soldados</p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/Detalhe%20Solda.jpg" width="500">
</p>

<p align="center"> Detalhe da solda dos fios </p>

Prenderam-se as pontas dos pares correspondentes à um interruptor, como mostrado na imagem abaixo.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/Interruptores%20com%20fios.jpg" width="500">
</p>

<p align="center"> Interruptores de campainha com os fios presos </p>

Por fim, basta remontar o mouse, primeiramente posicionando o prisma ótico, depois colocando a placa de circuito impresso com cuidado e por último encaixando a tampa superior do mouse (coloque o parafuso de volta caso o mouse tenha um).

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/Remontando.jpg" width="500">
</p>

<p align="center"> Remontando o mouse </p>

Após essa etapa, pode-se escolher uma das abordagens feitas para fazer um interruptor. Na foto abaixo, utilizou-se o interruptor com base feita em papel panamá.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/Montagem%20Completa.jpg" width="500">
</p>

<p align="center"> Montagem finalizada com interruptor papel panamá </p>