# Atividade Proposta
Faça uma pesquisa sobre a técnica de toon/cel shading e escreva um resumo sobre como essa técnica funciona.

Além da descrição da técnica, inclua em seu resumo:

* Quais são as semelhanças e diferenças entre o toon/cel shading e o Gouraud e Phong shading?
* Inclua imagens que mostrem modelos 3D renderizados usando toon/cel shading.
* Inclua imagens que comparem o toon/cel shading com Gouraud/Phong shading.



# Resultado

## Resumo

Cel Shading é uma técnica de renderização onde a cor mais escura é aplicada sobre a cor base de uma folha de celuloide, com o objetivo de criar a aparência de que um objeto é feito de células tridimensionais de cores planas, sem ter um sombreamento suave e nem gradiente de cor, passando a impressão de que o objeto foi desenhado à mão em um estilo de animação mais tradicional. 
<br>Cel shading é frequentemente confundida com toon shading, visto que a proposta do toon shading é fazer gráficos 3D parecerem 2D.
<br><br> 
Toon shading é um estilo de NPR (non-photorealistic rendering) para fazer gráficos 3D enquanto mantém o efeito 2D, emulando a aparência de um desenho animado, com bordas definidas e shading um pouco mais suave, fazendo o objeto, e diferente do cel shading que enfatiza um efeito mais cartunesco, o toon shading pode ser mais realista ou mais estilizado de acordo com o objetido da aplicação e estilo pretendido.
<br><br>
Gourad Shading conhecido como sombreamento por interpolação de intensidade ou sombreamento por interpolação de cor, ele elimina descontinuidades de intensidade, sem eliminar completamente as mudanças de intensidade e estende o conceito de sombreamento interpolado, considerando a superfície e não cada polígono individualmente.
Phong Shading também conhecido como interpolação do vetor normal, ele interpola a normal da superfície ao invés da intensidade. As normais são obtidas a partir das normais dos vértices.
<br>Os resultados obtidos com o Phong shading são mais realistas que o Gourand.
<br><br>

![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/60cd9ec5-f420-4e7b-b6af-145ce654dd32)


### Toon shading
![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/0c237c5e-ffc5-4e6f-a1c9-a364be56482b)

![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/4c50ca8c-7ae3-4f62-9e80-cbd2945a95fb)

### Cell shading
![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/6cbfeafa-b5d1-4f5d-bb29-5087898aeeeb)
![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/9a057d33-4a3a-4b27-8907-6481e16c805c)
![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/11f4b169-a169-45db-a610-504c05287659)

### Gourad Shading
![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/689aea73-7659-4038-9e39-3517becc220e)

### Phong Shading
![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/c211cf19-f208-4439-8927-cec0a240d2ce)

### Comparação entre todos os modos apresentados
![image](https://github.com/ikeda1/Computa-o-Visual---07G/assets/64491246/00d137fc-1f5a-43fc-a978-57af389d995d)


# Fontes
- https://torchinsky.me/cel-shading/
- https://okuha.com/what-is-cel-shading/
- https://developer.download.nvidia.com/CgTutorial/cg_tutorial_chapter09.html
- https://www.inf.pucrs.br/~smusse/FCG/PDF_2017_1/Iluminacao.pdf
- https://www.youtube.com/watch?v=dHfu3VkoZ5U
