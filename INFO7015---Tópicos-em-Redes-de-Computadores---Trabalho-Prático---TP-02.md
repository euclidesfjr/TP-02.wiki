**# TP-02 Disciplina ...: INFO-7015**
**# UNIVERSIDADE FEDERAL DO PARANÁ - UFPR**
**# Programa de Pós-Graduação em Informática da UFPR**
**# Aluno..: Euclides Peres Farias Junior**
**##############################################################**
**#**

***

Esta é a documentação pertinete ao trabalho da disciplina denominado TP-02, bem como as instruções de como o mesmo foi efetuado e construído:
**Exercício de aquecimento A [10%]:** Varie o tamanho da janela fixa editando "controller.cc" para ver o que acontece.
    • Faça um gráfico 2D de taxa de transferência versus um atraso no sinal com percentil de 95% à medida que você altera esse valor. 

***
    • Qual é o melhor tamanho de janela única que você pode encontrar para maximizar a potência (taxa de transferência/atraso)? 
**RESPOSTA ...:** Para os meus experimentos, o melhor tamanho de janela única é = 10.
    
***
• Quão repetíveis são as medições feitas com o mesmo tamanho de janela em várias execuções? 
**RESPOSTA ...: **No meu experimento foi construído um shell script “gerar_exercA.sh” para que o sistema pudesse fazer suas repetições de simulação, neste caso foram feitas as seguintes repetições:
Gráfico - Janela ------ Gráfico - Throughput ------ Relatório gerado pelas execuções.
COMENTÁRIOS ......: Como pode ser observado nos links abaixo, este exercício gerou dois gráficos (Janela e Throughput), estes gráficos apresentam o comportamento das gerações que foram feitas da seguinte forma: - Geradas 20 Simulações para cada Janela, que foram escolhidas de 10 em 10 até 100 janelas, o qual apresentou o melhor resultado para a seguinte simulação entre todas: JANELA = 10 --- SIMULAÇÃO = 18 10-1-7-54 1.787 152.000 11.757 -- [[Relatório Oficial - gerado pelas simulações.]](https://drive.google.com/open?id=1OJHHnqdGiR7Nu7HqJuktDBJC8Ko7Dxmu) este resultado pode ser observado no link a seguir intitulado "Relatório gerado pelas execuções".
Alguns pontos interessantes, foram possíveis detectar no momento das gerações, pois com a variação do tamanho da janela de congestionamento feita pelas sequências escolhidas, não obtive bons resultados (poderia até suavisar a curva), mas resolvi apresentá-la da forma natural para não descaracterizar o experimento, uma vez que me parece que aumenta o atraso da rede, mas, ainda assim, foi possível identificar a melhor janela (citada como Janela 10 com 18 simulações), uma vez que ela obteve o melhor Throughput da lista e também apresentou um Delay aceitável ao meu entendimento, frente aos outros resultados.

**GRÁFICOS GERADOS PELO EXERCÍCIO**

[Gráfico 1 - Power](https://drive.google.com/open?id=1rR8XdkoEas_v7g37Gki--yg_wG08pQ-l)   ![Gráfico 2 - Throughput](https://drive.google.com/open?id=1WZ9POyeSp-qAKpxrqdVpkbmrrfqdNnfi) 

***
**Exercício de aquecimento B [40%]:** Implemente um esquema AIMD simples, semelhante à fase de prevenção de congestionamento do TCP.
    • Quão bem isso funciona? 
**RESPOSTA ...:** Para este exercício AIMD simples, foram feitas as implementações básicas para o funcionamento do sistema dentro do programa controller.cc, e através do shell script “gerar_exercB.sh” é que se pode fazer as simulações desejadas, cujas quais foram:
JANELA = valor fixo, como nos experimentos do exercício A a melhor janela foi a com valor = 10, então foi decidido aumentar esta janela, em função da característica da Implementação do AIMD proposto por Greg Hill em [[ Código - Disponível]](https://github.com/greghill/koho_cc) . Entretanto, o que se pode observar 
que o programa respeita o algoritmo AIMD, que o mecanismo de controle de congestionamento do TCP baseado no “Aumento Aditivo, Diminuição Multiplicativo”, mantém a conexão do TCP em dois estados:
    1. Partida lenta (slow start – SS), onde a conexão TCP deve estar neste estado quando a janela de congestionamento for inferior ao limiar (threshold). Desta forma, cada confirmação que se obtiver do (ack) recebida em sequência o tamanho da janela de congestionamento é acrescido do tamanho do MSS, o que resulta da duplicação da janela de congestionamento a cada RTT (Round Trip Time);
    2. Deve haver uma prevenção de congestionamento (congestion avoidance – CA), onde a conexão TCP está neste estado quando a janela de congestinamento (congwin) for igual ou superior ao limiar (threshold), com isto, cada confirmação (ack) recebida em sequência, o tamanho da janela de congestionamento é acrescido. 
       Estas interações pode ser observadas durante as execuções, o qual definiu-se valores para alfa = 0.25; 0.5; 0.75; 1.15 e valores para beta = 0.125 acrescentando a cada 5 simulações + 0.15 até atingir o máximo que foi de 0.85. Um ponto importante a ser observado neste experimento, é que ao atingir o valor de beta = 0,85 na próxima iteração, o sistema gerou um timout exagerado e provocando a parada geral do sistema operacional. Isto ocorreu, em função das múltiplas interações automáticas via script. Honestamente não consegui tempo hábil para analisar e corrigir tal problema, mas minha suspeita foi que no momento em que o beta é >= 0,85 o sistema reduz drasticamente o timeout de 1000 para 1.15 é o meu maior beta e alfa. Acho que é um problema da solução proposta, talvez melhorar a Prevenção de Congestionamento para solucionar este problema, por este motivo que nos relatórios se apresentam beta de 0.25 até 0.85. Outro ponto importante a ser analisado se deu em função das escolhas das janelas, onde foram as seguinte mais relevantes:

**- com janela = 10**
10.0	0.25	0.25	4.538	657.000	**6.907**

**- com janela = 16**
16.0	0.5	0.25	0.840   90.000   **9.337**

Através destes dois exemplos de resultados, pode se observar que a janela = 16 e com Alpha maior que o Beta é o melhor exemplo de força (Power), já com a janela = 10, ocorreu no momento em que houve igualdade de valor entre alfa e beta, porém menor que o alfa da janela 16, o que resulta em um desempenho melhor em se tratando de força, onde deve-se usar uma janela maior.


RELATÓRIO GERADO PELO EXERCÍCIO - [[Relatório Oficial - gerado pelas simulações.]](https://drive.google.com/open?id=1dKBnXlP01d6AXHKW7QQwRjBzPjRWobUP) [Relatório Oficial - gerado pelas simulações. - teste com Janela = 16](https://drive.google.com/open?id=1V4EgS6Y5TxLU2q0KqBW7kiSaokhif2Hl)

***
    • Quais constantes você escolheu? 
**RESPOSTA ...:** As constantes escolhidas foram  alfa = 0.25; 0.5; 0.75; 1.15 e  Beta = 0.125; 0.25; 0.5; 0.75; 1.15 e o Timeout com um total de 100.

***

**Exercício D [50%]:** Tente diferentes abordagens e trabalhe para maximizar a potência (compare com os resultados dos demais colegas da sala e tente melhorar).
    • Em seu relatório, explique sua abordagem, incluindo as decisões importantes que você teve que tomar e como você as fez.
**RESPOSTA ...:** Nesta etapa, foi efetuada a alteração no controller.cc o qual o objetivo foi usar o algoritmo BBR (“Bottleneck Bandwidth and Round-trip propagation time") ou (Gargalo de Largura de Banda e Tempo de Propagação de Ida e Volta), [ proposto por: https://github.com/greghill/koho_cc]. Trata-se de um algoritmo que usa medições recentes da taxa de entrega de uma conexão de transporte e do tempo de ida e volta para criar um modelo explícito que inclui a largura de banda máxima disponível para essa conexão e seu atraso mínimo de ida e volta recente. Este então foi o motivo da utilização deste código. As iterações efetuadas neste ambiente, foram rodados duas simulações uma com 49 rodadas contendo como parâmetro um timeout de 50 e 20 rodadas com timeout de 80. O objetivo deste experimento éra analisar qual é o melhor resultado com um parâmetro mínimo executado, bem como foi utilizado o valor da Janela = 10, uma vez que este valor foi o que apresentou o melhor resultado durante o exercício A. Entretanto, foram executados também outros testes com uma Janela maior, neste caso foi com a Janela = 16, mas na primeira iteração com uma janela menor, o valor obtido já foi superior ao com uma janela 16, então por característica do algoritmo, não seria conveniente dar continuidade neste teste, por levar muito tempo cada iteração. Então, finalizei o trabalho com a janela padrão = 10, uma vez que o objetivo era maximizar a potência.

Gráfico Gerado pelas simulações: [[Gráfico 3 - Grafo gerado (timeou = 50 e 80)]](https://drive.google.com/open?id=1c-ZbxAXWf2ZIOoUSrkVja_aL92JdSoDY)


