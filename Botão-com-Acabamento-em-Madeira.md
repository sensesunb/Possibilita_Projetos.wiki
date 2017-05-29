\section{Botão com Acabamento em Madeira} \index{Botão com Acabamento em Madeira}

\subsection*{Descrição}

Este módulo tem, por objetivo, desenvolver um botão para o mouse acionado ao apertar uma placa de madeira. O dispositivo consiste em um interruptor eletrônico, ou switch, pressionado entre duas placas de madeira. Duas espumas são posicionadas em torno do interruptor para garantir seu retorno à posição original, após acionado.

O acionador não exige muita força para detectar o clique. Nos testes realizados, o simples peso da mão apoiada sobre a madeira já era capaz de acioná-lo. 

Trata-se de uma solução muito interessante para pessoas que preferem uma vasta superfície de contato, leve e de fácil acionamento.

\subsection{Materiais}

\begin{itemize}
	\item Trabalhos em madeira
	\begin{itemize}
    	\item Lápis, ou caneta para marcações;
		\item Duas Placas de Madeira MDF;
        \item Serra para madeira;
		\item Lixa de madeira;
        \item Estilete;
        \item Cola Quente;
		\item 2 pares parafuso e porca;
		\item 8 arruelas de parafusos;
        \item Espuma anti-impacto  — retirada de caixas de produtos enviados pelo correio;
		\item Furadeira com broca de espessura do parafuso e uma de \(0.80mm\);
	\end{itemize}
	\item Eletrônica
	\begin{itemize}
    	\item Multímetro;
		\item Micro Switch — Interruptor de Eletrônica;
        \item Ferro de Solda e filamento de estanho;
		\item Ponta do Módulo P2 descrita no capítulo \ref{chapter:mouse}.
	\end{itemize}
\end{itemize}

\subsection{Passo a Passo de Montagem}
\begin{enumerate}

	\item Perfurar a placa de madeira para posicionar os parafusos;
    
	\begin{itemize}
        \item Marque, com o lápis, quatro pontos nas bordas de uma das placas e dois na outra;
		\item Os furos devem estar igualmente espaçados como representado na figura %\ref{fig:int_madeira_vistainterna}
        \item Realize os furos com uma broca de espessura similar à dos parafusos escolhidos;
		\begin{itemize}
			\item A placa de quatro furos será a base do botão e a de dois furos será a parte superior.
		\end{itemize}
        \item Confirme que a espessura dos furos está coerente com o tamanho dos parafusos;
		\begin{itemize}
			\item Em caso negativo, tente aumentar o furo com uma broca mais expessa; 
		\end{itemize}
	\end{itemize}	
	
    \item Perfurar a placa de madeira para posicionar o interruptor;
	
	\begin{itemize}
		\item Posicione o interruptor de eletrônica centralizado entre dois dos quatro furos da placa base; 
		\item Marque a posição de seus terminais na madeira;
        \item Realize os furos com a broca de \(8mm\), tradicional para componentes eletrônicos;
	\end{itemize}

	\item Colocar dois parafusos na placa base;
    
	\begin{itemize}
		\item Insira dois parafusos nos furos mais próximos à posição do interruptor;
		\item Fixe-os na posição por meio de suas respectivas porcas;
	\end{itemize}

	\item Soldar interruptor ao cabo P2;
    
	\begin{itemize}
		\item Posicione o cabo P2 conforme a Figura %\ref{fig:int_madeira_switch}
		\begin{itemize}
			\item O posicionamento correto dos terminais do interruptor nesta etapa é fundamental;
            \item Realize o teste de funcionamento da seção \ref{subsub:Conectividade} para identificar quais terminais serão soldados ao cabo P2;
		\end{itemize}
        \item Realize a solda do interruptor, conforme a figura %\ref{fig:int_madeira_solda};
	\end{itemize}
	
    \item Colar espumas entre o parafuso e o interruptor;
    
	\begin{itemize}
		\item Corte dois pedaços espuma de tamanho adequado para caber entre o interruptor e o parafuso, em ambos os lados;
        \item Marque suas posições;
        \item Com a cola quente, posicione a espuma e cole-a;
        \item Ao final desta etapa, a base deve estar semelhante à mostrada na Figura %\ref{fig:int_madeira_vistainterna}
	\end{itemize}

	\item Posicione dois parafusos e suas arruelas na placa de madeira superior;
    
	\begin{itemize}
		\item Posicione 4 arruelas em cada um dos parafusos da placa superior;
        \item Deve estar semelhante à parte superior na Figura %\ref{fig:int_madeira_vistainterna}
        \item Note que as porcas desses parafusos ainda não foram utilizadas;
	\end{itemize}
    
    \item Associe a placa base à placa superior e monte o dispositivo;
    
	\begin{itemize}
		\item Posicione a placa base acima da placa superior, de forma que seus parafusos se encaixem nos furos da placa base, sem que as arruelas saiam de sua posição;
        \item Por fim, feche ambos os parafusos com a porca;
	\end{itemize}

\end{enumerate}

\subsection{Testes de Funcionamento}

\subsubsection*{Teste de Conectividade do Botão}\label{subsub:Conectividade}
Este teste tem, como objetivo, verificar quais dos terminais do botão são conectados após o seu acionamento. Dessa forma, podemos identificar quais botões soldar ao cabo P2 no dispositivo.

\begin{enumerate}
	\item Coloque o multímetro em modo voltímetro;
	\item Posicione os terminais do multímetro em duas pernas lado a lado do botão
	\begin{itemize}
		\item Neste momento, não nos interessa testar os terminais em diagonal do botão;
	\end{itemize}
    \item Certifique-se de que não está presionando o botão e olhe a tela do multímetro;
	\begin{itemize}
		\item Caso o valor mostrado seja 0, este não é o par de terminais que nos interessa, repita o passo anterior para outros dois terminais lado a lado;
        \item Caso o valor seja diferente de 0, pressione o botão e olhe a tela do multímetro;  
		\begin{itemize}
			\item Caso, ao apertar o botão, o valor se reduza para 0, são estes os terminais que procuramos.
            \item Recomenda-se marcá-los com a caneta, ou alguma fita adesiva;
		\end{itemize}
	\end{itemize}
\end{enumerate}

%Figuras a serem incluídas
		\begin{figure}[H]
		\center
		\includegraphics[scale=0.05]{int_madeira_vistainterna.jpg}
		\caption{Vista interna do botão com acabamento em madeira. Na imagem, pode-se notar o posicionamento dos furos em ambas as placas. Atenção, também para a disposição do interruptor e da espuma na placa base, à esquerda}
		\label{fig:int_madeira_vistainterna}
		\end{figure}
% int_madeira_vistainterna
% \label{fig:int_madeira_vistainterna}
% \caption{Vista interna do botão com acabamento em madeira. Na imagem, pode-se notar o posicionamento dos furos em ambas as placas. Atenção, também para a disposição do interruptor e da espuma na placa base, à esquerda}
		\begin{figure}[H]
		\center
		\includegraphics[scale=0.05]{int_madeira_switch.jpg}
		\caption{Posicionamento adequado de conexão do botão e do cabo P2 na placa base de madeira. Recomenda-se realizar o teste descrito na seção \ref{subsub:Conectividade} para verificar quais os terminais do botão devem ser soldados ao cabo P2}
		\label{fig:int_madeira_switch}
		\end{figure}
% int_madeira_switch
% \label{fig:int_madeira_switch}
% \caption{Posicionamento adequado de conexão do botão e do cabo P2 na placa base de madeira. Recomenda-se realizar o teste descrito na seção \ref{subsub:Conectividade} para verificar quais os terminais do botão devem ser soldados ao cabo P2.
		\begin{figure}[H]
		\center
		\includegraphics[scale=0.05]{int_madeira_vistainterna.jpg}
		\caption{Momento de solda do botão na placa base de madeira. Antes de realizar este passo, lembre-se de verificar a posição correta do botão, expressa na Figura \ref{fig:int_madeira_switch} e na seção \ref{subsub:Conectividade}}
		\label{fig:int_madeira_vistainterna}
		\end{figure}
% int_madeira_solda
% \label{fig:int_madeira_vistainterna}
% \caption{Momento de solda do botão na placa base de madeira. Antes de realizar este paso, lembre-se de verificar a posição correta do botão, expressa na Figura \ref{fig:int_madeira_switch} e na seção \ref{subsub:Conectividade}
		\begin{figure}[H]
		\center
		\includegraphics[scale=0.05]{int_madeira_vistainterna.jpg}
		\caption{Momento de solda do botão na placa base de madeira. Antes de realizar este passo, lembre-se de verificar a posição correta do botão, expressa na Figura \ref{fig:int_madeira_switch} e na seção \ref{subsub:Conectividade}}
		\label{fig:int_madeira_vistainterna}
		\end{figure}
        
        \begin{figure}[H]
		\center
		\includegraphics[scale=0.3]{madeira_final.jpg}
		\caption{Resultado final do acionador}
		\label{fig:fim_madeira}
		\end{figure}

