# Big O Atividade do Montanha.

# Exercicio 1, Verificar primeiro.


def verificar_primeiro(lista):
    if len(lista) == 0: # Operação constante
        return None
    return lista[0]     # Acesso direto por índice (constante)


> Complexidade $O(1)$

> Justificativa : Pelo o que pesquisei nesse caso o tempo de execução não depende do tamanho da lista, ou seja independente do seu tamanho o tempo para acessar os itens da lista seria o mesmo.


# Exercicio 2, Somar_lista

def somar_lista(lista):
    total = 0
    for elemento in lista: # Executa N vezes
        total += elemento  # Operação simples
    return total

> Complexidade $O(n)$

> Justificativa : Pelo o que pesquisei, o seu funcionamento é de ponta a ponta, ou seja o laço for percorre o laço de ponta a ponta uma única vez, ou seja se dobrar de tamanho dobrará também o tempo.

# Exercicio 3 Busca_Binaria

while baixo <= alto:
    meio = (baixo + alto) // 2
    if lista[meio] == alvo:
        return meio
    elif lista[meio] < alvo:
        baixo = meio + 1 # Descarta metade da lista
    else:
        alto = meio - 1 

> Complexidade  $O(\log n)$ 

> Justificativa: Nesse caso do exercicio 3, a cada interacão feita o algoritmo reduz pela metade ( ou seja comportamento inverso da exponenciação).

# Exercicio 4 Pares_com_Soma

for i in range(len(lista)):         # Executa N vezes
    for j in range(i + 1, len(lista)): # Executa aprox. N/2 vezes
        if lista[i] + lista[j] == soma

> Complexidade $O(n^2)$

> Justificativa: Pelo que vi, tem um laço dentro de outro laço, assim o número total de comparações é dado pela soma aritmética, resultando em algo aproximado a $\frac{n^2}{2}$. Na notação Big O, descartamos constantes, sobrando $n^2$.

# Exercicio 5 Imprimir_pares_e_soma

for elemento in lista: # Parte 1: O(n)
    print(elemento)

for i in range(len(lista)):         # Parte 2: O(n^2)
    for j in range(len(lista)):
        print(lista[i], lista[j])

>Complexidade $O(n^2)$

>Justificativa: 




# Exercicio 6  Potencias_de_dois


i = 1
while i <= n:
    print(i)
    i *= 2 # O valor de i dobra a cada passo

> Complexidade $O(\log n)$

>Justificativa: Pelo o que vi,  laço comum de : soma 1 (i += 1), este multiplica por 2, para chegar no valor, a $n=1024$, são necessários apenas 10 passos ($2^{10}$).


# Exercicio 7 Fibonacci_recursivo

def fibonacci_recursivo(n):
    if n <= 1: return n
    return fibonacci_recursivo(n-1) + fibonacci_recursivo(n-2)

>Complexidade $O(2^n)$

>Justificativa: Por ser um fibonacci recursivo,  Cada chamada gera duas novas chamadas. Isso cria uma árvore que dobra de tamanho a cada nível de profundidade, resultando em um crescimento exponencial explosivo.

# Exercício 8: ordenacao_bolha (Bubble Sort)


or i in range(n):
    for j in range(0, n-i-1): # Laço interno diminui mas ainda é proporcional a N
        if lista[j] > lista[j+1]:
            lista[j], lista[j+1] = lista[j+1], lista[j] # Troca (swap)

>Complexidade $O(n^2)$

> Justificativa: Pelo o que pesquisei trata-se um clássico exemplo de dois laços aninhados percorrendo a coleção. No pior caso (lista invertida), cada elemento terá que ser comparado e movido muitas vezes.


# Exercicio 9:  produto_de_matrizes



for i in range(n):       # Linhas de A
    for j in range(n):   # Colunas de B
        for k in range(n): # Soma dos produtos (K)
            C[i][j] += A[i][k] * B[k][j]

>Complexidade: $O(n^3)$

>Justificativa: Trata-se de 3 repetições aninhadas, de maneira que : Para matrizes $n \times n$, o algoritmo realiza $n \times n \times n$ operações de multiplicação e soma.


# Exercicio 10 merge_sort


 Divisão (Recursão)
esquerda = merge_sort(lista[:meio]) # Divide a lista em log n níveis
direita = merge_sort(lista[meio:])

 Intercalação (Merge)
while i < len(esquerda) and j < len(direita): # Percorre N elementos para juntar

>Complexidade : $O(n \log n)$

>Justificativa Como trata-se de um logaritmo,  divide a lista logaritmicamente ($\log n$ vezes) e, em cada um desses níveis de divisão, ele precisa percorrer todos os $n$ elementos para reorganizá-los (o "merge"). $n \times \log n = n \log n$.





