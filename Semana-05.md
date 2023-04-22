ATIVIDADE PROPOSTA:

Faça uma pesquisa em livros, artigos científicos e materiais de eventos de Computação Gráfica e Visão Computacional e procure pelo menos um trabalho em que as pessoas usaram o filtro de suavização (blur) como uma das etapas para resolver um problema nas áreas de Computação Gráfica ou Visão Computacional.

Descreva o problema, a solução do problema e como o uso do filtro de suavização ajudou na solução. Procure incluir imagens que mostram o processo durante a solução do problema.

Não se esqueça de incluir as referências na pesquisa.

Publique o resultado dessa atividade no seu blog.

PESQUISA

Um exemplo de aplicação do filtro de suavização (blur) na área de Visão Computacional é na detecção e reconhecimento de caracteres em imagens de placas de veículos. O problema consiste em extrair os caracteres das imagens das placas de veículos capturadas por câmeras instaladas em ruas e rodovias. O desafio é que as imagens podem ter baixa qualidade devido a vários fatores, como distorções, iluminação, sombras e movimento do veículo. Além disso, os caracteres podem estar distorcidos ou obscurecidos devido a esses fatores.

Uma solução para esse problema é aplicar uma sequência de etapas de pré-processamento de imagem para melhorar a qualidade da imagem e destacar os caracteres. Uma dessas etapas é a suavização (blur) da imagem, que ajuda a reduzir o ruído e os artefatos da imagem. O filtro de suavização é aplicado em várias direções para reduzir a sensibilidade a bordas e melhorar a detecção de bordas e contornos dos caracteres.

Achamos um exemplo de trabalho que usa o filtro de suavização citados nos artigos "Automatic Brazilian Mercosur License Plate Recognition: an Approach With Synthetic Images", em "DELP-DAR System for License Plate Detection and Recognition" e em "A Robust License Plate Detection Algorithm Based on Multi-features", que propõe um algoritmo para detecção de placas de veículos. O algoritmo consiste em quatro etapas principais: segmentação de cor, suavização, binarização e detecção de bordas. Na etapa de suavização, é usado um filtro de suavização Gaussiano para reduzir o ruído da imagem e melhorar a detecção de bordas.

![image](https://user-images.githubusercontent.com/53943197/226756511-bf93bf96-eac6-4b1e-9bb8-b3602fafec19.png)
![image](https://user-images.githubusercontent.com/53943197/226756541-4c4ac90d-dd38-4e73-b5ec-28021dc1e0fa.png)
![image](https://user-images.githubusercontent.com/53943197/226756573-a31d4a76-799c-4c33-a45d-6268e7355607.png)
![image](https://user-images.githubusercontent.com/53943197/226756604-9c69ec71-d6de-465a-b566-9cb261ac2e86.png)


As figuras acima mostram as etapas do processo desde o começo, passando pela aplicação do filtro e depois a sua imagem final. 

Exemplo de aplicação do filtro de suavização em detecção de placas de veículos

Referências:

file:///C:/Users/DELL/Downloads/AutomaticBrazilianMercosur_Ribeiro_2019.pdf

https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=5451298

https://arxiv.org/ftp/arxiv/papers/1910/1910.01853.pdf