ATIVIDADE PROPOSTA:

Faça uma pesquisa em livros, artigos científicos e materiais de eventos de Computação Gráfica e Visão Computacional e procure pelo menos um trabalho em que as pessoas usaram o filtro de suavização (blur) como uma das etapas para resolver um problema nas áreas de Computação Gráfica ou Visão Computacional.

Descreva o problema, a solução do problema e como o uso do filtro de suavização ajudou na solução. Procure incluir imagens que mostram o processo durante a solução do problema.

Não se esqueça de incluir as referências na pesquisa.

Publique o resultado dessa atividade no seu blog.

PESQUISA

Um exemplo de aplicação do filtro de suavização (blur) na área de Visão Computacional é na detecção e reconhecimento de caracteres em imagens de placas de veículos. O problema consiste em extrair os caracteres das imagens das placas de veículos capturadas por câmeras instaladas em ruas e rodovias. O desafio é que as imagens podem ter baixa qualidade devido a vários fatores, como distorções, iluminação, sombras e movimento do veículo. Além disso, os caracteres podem estar distorcidos ou obscurecidos devido a esses fatores.

Uma solução para esse problema é aplicar uma sequência de etapas de pré-processamento de imagem para melhorar a qualidade da imagem e destacar os caracteres. Uma dessas etapas é a suavização (blur) da imagem, que ajuda a reduzir o ruído e os artefatos da imagem. O filtro de suavização é aplicado em várias direções para reduzir a sensibilidade a bordas e melhorar a detecção de bordas e contornos dos caracteres.

Um exemplo de trabalho que usa o filtro de suavização é o artigo "A robust license plate detection algorithm based on fuzzy logic for Brazilian vehicles" de Araújo et al. (2016), que propõe um algoritmo para detecção de placas de veículos brasileiros. O algoritmo consiste em quatro etapas principais: segmentação de cor, suavização, binarização e detecção de bordas. Na etapa de suavização, é usado um filtro de suavização Gaussiano para reduzir o ruído da imagem e melhorar a detecção de bordas.

![image](https://user-images.githubusercontent.com/53943197/226229624-354d1d1e-df7c-48de-a1a0-34c082faad96.png)


A figura abaixo mostra a imagem original de uma placa de veículo (a), a imagem após a etapa de suavização (b) e a imagem após a etapa de binarização (c). A etapa de suavização ajuda a remover o ruído da imagem e destacar os caracteres, o que facilita a etapa de binarização.

Exemplo de aplicação do filtro de suavização em detecção de placas de veículos

Referência:

Araújo, F. A. D., Oliveira, G. M. D., & de Albuquerque, V. H. C. (2016). A robust license plate detection algorithm based on fuzzy logic for Brazilian vehicles. Journal of Electronic Imaging, 25(2), 023009. https://doi.org/10.1117/1.JEI.25.2.023009