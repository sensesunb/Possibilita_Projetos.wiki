## Materiais Necessários

* Mouse
* Interruptor de campainha
* Fio de cobre maleável
* Plug macho P2 (um para cada interruptor)
* Plug fêmea P2 (um para cada interruptor)
* Multímetro
* Ferro de solda
* Solda (Estanho)
* Sugador de solda
* Lixa
* Chaves de fenda ou philips
	
## Procedimento

**1. Abertura do Mouse**
    
Praticamente todos os nossos trabalhos no mouse serão realizados na placa de circuito impressa (PCB), portanto o primeiro passo é a abertura do dispositivo.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/mouse.jpg?raw=true" width="500">
</p>

<p align="center"> Mouse com a tampa desencaixada </p>

    	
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
 
  
**4.Solda dos plugs e dos fios**
    
O objetivo da retirada dos botões do mouse foi para podermos substituí-los por um plug P2
fêmea que será a entrada para os outros módulos (como exemplo a campainha que pode servir como
um botão alternativo). É necessário soldar os fios nesse dispositivo como observa-se nas figuras abaixo.
	
<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/p2.jpg?raw=true" width="500">
</p>

<p align="center"> Plug P2 fêmea </p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/p2_soldado_fio.jpg?raw=true" width="500">
</p>

<p align="center"> Plug P2 fêmea soldado com os fios </p>
   
O passo seguinte é soldar os fios do plug P2 no lugar que estavam os botões na PCB. A figura a seguir demonstra a maneira correta de efetuar esse procedimento.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/p2_soldado_placa.jpg?raw=true" width="500">
</p>

<p align="center"> Plug P2 fêmea soldado com na PCB </p>
		   
Apesar de na figura acima estar soldado somente um plug P2, deve-se utilizar outro correspondente ao outro botão do mouse, totalizando dois plugues P2 soldados à PCB. Na caixinha do mouse de onde foi tirada a placa, faz-se um furo com uma broca para ser a entrada P2. A seguir, temos uma imagem que mostra a broca usada para esse fim. Para dar um melhor acabamento no mouse, lixa-se a parte externa também.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/broca.jpg?raw=true" width="500">
</p>

<p align="center"> Broca utilizada para fazer o furo do plug P2 na carcaça do mouse </p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/furo.jpg?raw=true" width="500">
</p>

<p align="center"> Furo feito na carcaçã do mouse para o encaixe do plug P2 </p>

Na parede interna do mouse, cola-se o plug P2 com cola quente para fixá-lo melhor como observa-se na figura:


<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/cola_quente.jpg?raw=true" width="500">
</p>

<p align="center"> Aplicação da cola quente nos plugs p2 </p>


Ao fim dessa etapa a modificação no mouse está concluída.

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/final1.jpg?raw=true" width="500">
</p>

<p align="center"> Montagem final do mouse </p>

<p align="center"><img src="https://github.com/sensesunb/Possibilita_Projetos/blob/master/mouse_adaptado/pictures/final2.jpg?raw=true" width="500">
</p>

<p align="center"> Montagem final do mouse (outro ângulo) </p>
