# Atividade Proposta
Faça uma pesquisa sobre como é possível:

1. Realizar a limiarização de uma imagem usando Python e scikit-image.
1. Plotar o histograma de uma imagem tons de cinza usando Python, scikit-image e matplotlib.
1. Plotar o histograma de uma imagem colorida (um histograma por canal de cor) usando Python, scikit-image e matplotlib.
1. Equalizar o histograma de uma imagem usando Python e scikit-image.
1. Detectar (concluir) que uma foto está subexposta ou que está superexposta, analisando o histograma.
1. Detectar (concluir) se uma imagem está com baixo contraste ou alto contraste, analisando o histograma.

Para cada item acima, inclua um exemplo de código que exemplifica cada tarefa e uma imagem resultante do código (por exemplo, no item 2, a imagem deve conter a imagem em tons de cinza e o histograma da imagem).

Não se esqueça de incluir as referências na pesquisa.

# Resultado
## 1. Limiarização de imagem
Imagem original

![image](https://user-images.githubusercontent.com/64491246/228387671-05351624-671f-4c06-aaf0-658bf3b5f6f6.png)


Código

```from skimage import data
from skimage import filters
from skimage import io
from skimage.color import rgb2gray
import os
import matplotlib.pyplot as plt
  

filename = os.path.join('img.jpeg')
img = io.imread(filename)
grayImg = rgb2gray(img)

plt.figure(figsize=(40, 10))
  
for i in range(10):
  # Iterating different thresholds
  binarized_gray = (grayImg > i*0.1)*1
  plt.subplot(2,5,i+1)
    
  # Rounding of the threshold
  # value to 1 decimal point
  plt.title("Threshold: >"+str(round(i*0.1,1)))
    
  # Displaying the binarized image
  # of various thresholds
  plt.imshow(binarized_gray, cmap=plt.cm.gray)
    
plt.tight_layout()
plt.show()
```

Resultado:
![image](https://user-images.githubusercontent.com/64491246/228387617-129bfa34-dc48-4ac9-a2f0-d3b75f4c7bd2.png)


## 2. Histograma de imagem cinza


Usamos os valores do array da imagem cinza para definir os valores que serão usados no histograma. 
O eixo X representa a intensidade que pode variar de 0 a 255, enquanto o eixo y representa a quantidade de ocorrências dessa intensidade.



Imagem original

![image](https://user-images.githubusercontent.com/64491246/228387849-42ca1fc5-6522-41dc-86ce-d50c2c1317ae.png)

Código

```
from skimage import data
from skimage import filters
from skimage import io
from skimage.color import rgb2gray
import os
import matplotlib.pyplot as plt
  

filename = os.path.join('grayImg.jpeg')
img = io.imread(filename)

print(img)
plt.xlabel('Intensity')
plt.ylabel('Ocurrency')
plt.title("Grayscale histogram")
ax = plt.hist(img.ravel(), bins = 256)

plt.show()
    
```

Resultado

![image](https://user-images.githubusercontent.com/64491246/228387964-7eb4349f-0729-41ec-863e-5ff8468568a8.png)

Fonte:
https://danielmuellerkomorowska.com/2020/06/17/analyzing-image-histograms-with-scikit-image/

## 3. Histograma de imagem colorida RGB


Semelhante ao anterior, para imagens coloridas nós separamos os 3 canais de cores do RGB para criar 3 planos diferentes do histograma, um para cada canal. 


Imagem original

![image](https://user-images.githubusercontent.com/64491246/228388132-ea1d968f-4540-4b76-aaff-de9a6a528b59.png)


Código

```
from skimage import data
from skimage import filters
from skimage import io
from skimage.color import rgb2gray
import os
import matplotlib.pyplot as plt
  

filename = os.path.join('img.jpeg')
img = io.imread(filename)

print(img)
plt.xlabel('Intensity')
plt.ylabel('Ocurrency')
plt.title("RGB histogram")
# ax = plt.hist(img.ravel(), bins = 256, rwidth=0.5)
_ = plt.hist(img.ravel(), bins = 256, color = 'orange', )
_ = plt.hist(img[:, :, 0].ravel(), bins = 256, color = 'red', alpha = 0.5)
_ = plt.hist(img[:, :, 1].ravel(), bins = 256, color = 'Green', alpha = 0.5)
_ = plt.hist(img[:, :, 2].ravel(), bins = 256, color = 'Blue', alpha = 0.5)
_ = plt.xlabel('Intensity Value')
_ = plt.ylabel('Count')
_ = plt.legend(['Total', 'Red_Channel', 'Green_Channel', 'Blue_Channel'])

plt.show()
```

Resultado:

![image](https://user-images.githubusercontent.com/64491246/228388179-20b9acd2-6af2-499a-82af-ea765c52999f.png)


Fonte:
https://danielmuellerkomorowska.com/2020/06/17/analyzing-image-histograms-with-scikit-image/


## 4. Equalização de histograma

A equalização de histograma é uma técnica de processamento de imagem que melhora o contraste em uma imagem, redistribuindo os valores de intensidade dos pixels. A biblioteca scikit-image fornece a função "equalize_hist" para realizar essa tarefa.

Exemplo de código:

```
import matplotlib.pyplot as plt
from skimage import io, exposure

# carregar a imagem
img = io.imread('imagem.jpg')

# equalizar o histograma da imagem
img_eq = exposure.equalize_hist(img)

# mostrar a imagem original e a imagem equalizada
fig, (ax1, ax2) = plt.subplots(ncols=2, figsize=(10, 5))
ax1.imshow(img, cmap=plt.cm.gray)
ax1.set_title('Imagem Original')
ax2.imshow(img_eq, cmap=plt.cm.gray)
ax2.set_title('Imagem Equalizada')

plt.show()

```
Resultado:

![image](https://user-images.githubusercontent.com/53943197/228397241-c98be703-3383-4013-8de9-69bd74a371c8.png)

Fonte:

https://medium.com/data-hackers/equaliza%C3%A7%C3%A3o-de-histograma-em-python-378830368d60

## 5. Detecção, analisando o histograma, se a foto está subexposta ou está superexposta

A subexposição e superexposição ocorrem quando a imagem é capturada com pouca ou muita luz, respectivamente. Uma maneira de detectar esses problemas é analisando o histograma da imagem. Se a maioria dos pixels estiver concentrada nas regiões mais escuras da imagem, a imagem pode estar subexposta. Por outro lado, se a maioria dos pixels estiver concentrada nas regiões mais claras da imagem, a imagem pode estar superexposta.

Exemplo de código:

```
import matplotlib.pyplot as plt
from skimage import io, exposure

# carregar a imagem
img = io.imread('imagem.jpg')

# calcular o histograma da imagem
hist, bins = exposure.histogram(img)

# mostrar o histograma da imagem
plt.bar(bins, hist)
plt.title('Histograma da Imagem')
plt.show()

# verificar se a imagem está subexposta ou superexposta
if hist[0] > hist[-1]:
    print('A imagem está subexposta.')
elif hist[0] < hist[-1]:
    print('A imagem está superexposta.')
else:
    print('A imagem tem exposição adequada.')

```

Imagem resultante:

![image](https://user-images.githubusercontent.com/53943197/228397771-83491479-d99d-4860-a510-3bbd446bc806.png)

A imagem está subexposta.

Fonte:

https://fotografiamais.com.br/histograma-na-fotografia

## 6. Detecção, através da analise de histograma, se está com baixo contraste ou alto contraste

O contraste em uma imagem é a diferença entre as regiões mais claras e mais escuras da imagem. Uma maneira de detectar baixo contraste é verificar se o histograma da imagem está concentrado em uma região estreita, indicando que a imagem tem pouca variação de intensidade. Por outro lado, um histograma espalhado indica que a imagem tem alto contraste.

Código:

```

import matplotlib.pyplot as plt
from skimage import io, exposure

# carregar a imagem
img = io.imread('imagem.jpg')

# calcular o histograma da imagem
hist, bins = exposure.histogram(img)

# mostrar o histograma da imagem
plt.bar(bins, hist, width=1)
plt.title('Histograma da Imagem')
plt.show()

# verificar se a imagem tem baixo contraste ou alto contraste
if hist.std() < 0.1 * hist.mean():
    print('A imagem tem baixo contraste.')
else:
    print('A imagem tem alto contraste.')

```

Imagem resultante:

![image](https://user-images.githubusercontent.com/53943197/228398147-4ffba1b9-7760-4ba2-894f-5dc5c36ef08e.png)

A imagem tem alto contraste.

Fonte:

https://www.cambridgeincolour.com/pt-br/tutoriais/histograms1.htm
