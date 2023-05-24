# Atividade Proposta
Nessa semana, foi apresentada a seguinte pergunta durante a aula:

Por que obtemos resultados diferentes nas operações tex1 * tex2 e mul(tex1, tex2), considerando que tex1 e tex2 são duas texturas, que o operador * é o operador de multiplicação e que mul() é uma função de multiplicação da linguagem de shader HLSL?

Faça uma pesquisa sobre as diferenças entre as duas operações e responda à pergunta acima.

Não se esqueça de incluir as referências na pesquisa.

Publique o resultado dessa atividade no seu blog.

Nesse link de tarefa do Moodle, envie um arquivo txt contendo o link do seu blog referente ao texto dessa atividade.

# Resultado
O operador de multiplicação (*), assim como a maioria dos operadores, funciona por componente, ou seja, a operação é executada independentemente para cada componente de cada variável. Por exemplo, uma variável de 1 componente tem uma operação executada, enquanto uma variável de 4 componentes tem 4 operações executadas. 

A função mul(tex1, tex2) da linguagem de shader HLSL faz a multiplicação de tex1 e tex2 usando matemática de matriz. As colunas tex1 da dimensão interna e as linhas tex2 devem ser iguais, retornando o resultado de tex1 vezes tex2, onde o resultado tem a dimensão tex1-rows e tex2-columns.

# Fontes
https://learn.microsoft.com/pt-br/windows/win32/direct3dhlsl/dx-graphics-hlsl-mul

https://learn.microsoft.com/pt-br/windows/win32/direct3dhlsl/dx-graphics-hlsl-operators