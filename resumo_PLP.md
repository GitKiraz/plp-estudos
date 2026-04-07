# 📚 Resumo Completo — Paradigmas e Linguagens de Programação (PLP)
> Material de estudos consolidado das 7 aulas teóricas + 6 aulas de laboratório

---

## 🗂️ Índice Rápido
1. [Teoria 1 — Introdução às LPs](#teoria-1)
2. [Teoria 2 — Paradigmas e Compilação](#teoria-2)
3. [Teoria 3 — Nomes, Variáveis e Vinculação](#teoria-3)
4. [Teoria 4 — Tipos de Dados](#teoria-4)
5. [Teoria 5 — Expressões e Atribuição](#teoria-5)
6. [Teoria 6 — Estruturas de Controle](#teoria-6)
7. [Teoria 7 — Parâmetros de Funções](#teoria-7)
8. [Lab 1 — Evolução das LPs + Intro C](#lab-1)
9. [Lab 2 — Ponteiros em C](#lab-2)
10. [Lab 3 — C++ e POO](#lab-3)
11. [Lab 4 — Python](#lab-4)
12. [Lab 5 — Avaliação de Modelos / Julia](#lab-5)
13. [Lab 6 — Detecção de Faces com OpenCV](#lab-6)

---

## Teoria 1 — Introdução às LPs {#teoria-1}

### O que é uma Linguagem de Programação?
> "Um método padronizado para comunicar instruções a um computador — conjunto de regras sintáticas e semânticas."

**Por que estudar LPs?**
- Aumentar capacidade de expressar ideias
- Saber escolher a linguagem certa para cada problema
- Facilitar aprendizado de novas linguagens (há muitas similaridades)
- Aproveitar ao máximo os recursos de cada LP

### Domínios de Programação
| Domínio | Linguagens típicas |
|---|---|
| Científico | FORTRAN, C, ALGOL |
| Sistemas | C, Assembly |
| Comercial | COBOL, Java, C# |
| Web | JavaScript, Java |
| Inteligência Artificial | Prolog, Lisp, Python |
| Jogos / Propósito Geral | C, Java, Python |

### Critérios de Avaliação das LPs
1. **Legibilidade** — facilidade de entender o código
   - Simplicidade (poucas formas de fazer a mesma coisa)
   - Ortogonalidade (poucas primitivas + muitas combinações)
   - Projeto da sintaxe (palavras reservadas, indentação)
2. **Facilidade de escrita** — adequação ao domínio, expressividade
3. **Confiabilidade** — verificação de tipos, tratamento de exceções
4. **Custo** — treinamento, escrita, compilação, manutenção
5. **Portabilidade** — capacidade de rodar em diferentes plataformas

### Arquitetura de von Neumann
- Programas e dados ficam na mesma memória
- Execução sequencial
- Base das linguagens imperativas

### Linguagens atuais de destaque
- **Python** — versatilidade, ciência de dados, IA
- **JavaScript / TypeScript** — Web front-end e back-end (React, Node.js)
- **Java** — aplicações empresariais, Android
- **C# / C++** — jogos (Unity), sistemas, alto desempenho
- **Go / Rust / Swift / Kotlin** — linguagens emergentes / específicas
- **SQL** — banco de dados relacionais
- **CUDA** — programação paralela em GPU (imperativo + paralelo)

---

## Teoria 2 — Paradigmas e Compilação {#teoria-2}

### Graus de Abstração
| Nível | Descrição | Exemplo |
|---|---|---|
| Baixo (Assembly) | Próximo ao hardware, mnemônicos | MOV, ADD |
| Médio | Mistura alto e baixo nível | C |
| Alto | Próximo ao ser humano, portável | Python, Java |

### O que é um Paradigma?
> "Identidade de uma linguagem — conjunto de características que definem como ela opera e resolve problemas."

### Paradigma Imperativo
- Foco em **como** fazer
- Programa = sequência de mudanças de estado na memória
- Influenciado pela arquitetura von Neumann
- **Subtipos:**
  - **Procedural/Estruturado:** COBOL, FORTRAN, C, Pascal
  - **Orientado a Objetos (POO):** Smalltalk, C++, Python, Java, C#

### Paradigma Declarativo
- Foco em **o que** fazer (não em como)
- **Funcional:** programa é uma função composta de funções menores
  - Exemplos: Lisp, Haskell, Scheme, Elixir, F#
  - Usa recursão em vez de laços
- **Lógico:** programa implementa relações (não mapeamentos)
  - Exemplos: Prolog, Gödel
  - Usa proposições + regras de inferência + busca

### Linguagens Compiladas vs Interpretadas
| Característica | Compilada | Interpretada |
|---|---|---|
| Tradução | Antes da execução | Durante a execução |
| Velocidade | Mais rápida | Mais lenta |
| Exemplos | C, Java, Go | Python, JavaScript |
| Híbrida | Java (bytecode → JVM) | — |

---

## Teoria 3 — Nomes, Variáveis e Vinculação {#teoria-3}

### Nomes (Identificadores)
- Cadeia de caracteres para identificar entidades (variáveis, funções, etc.)
- **Palavras reservadas** — não podem ser usadas como identificadores (Python, Java)
- **Palavras-chave** — especiais apenas em certos contextos (FORTRAN)
- Case sensitive em C, C++, Java (GATO ≠ Gato ≠ gato)

### Variáveis — 6 Atributos
| Atributo | Descrição |
|---|---|
| **Nome** | Identificador da variável |
| **Endereço** | Localização na memória (l-value) |
| **Valor** | Conteúdo armazenado (r-value) |
| **Tipo** | Define faixa de valores e operações permitidas |
| **Tempo de vida** | Período em que a memória permanece alocada |
| **Escopo** | Partes do programa onde a variável é acessível |

### Vinculação (Binding)
> "Associação de um identificador a sua declaração no programa"

- **Estática:** ocorre antes da execução e não muda (mais eficiente)
- **Dinâmica:** ocorre durante a execução e pode mudar (mais flexível)

**Momentos de vinculação:**
- Projeto da linguagem (`*` = multiplicação)
- Implementação da linguagem (tamanho do INTEGER)
- Compilação (tipo de variável em Java)
- Ligação/Link (subprogramas de biblioteca)
- Carregamento (célula de armazenamento)
- Execução (variáveis dinâmicas)

### Tipagem
| Tipo | Descrição | Exemplos |
|---|---|---|
| **Estática** | Tipo declarado antes da execução | C, C++, Java, Go, Rust |
| **Dinâmica** | Tipo inferido em runtime | Python, JavaScript, PHP, Ruby |
| **Forte** | Erros de tipo sempre detectados | ML, Ada |
| **Fraca** | Coerções implícitas frequentes | C, C++ |

### Categorias de Variáveis por Tempo de Vida
1. **Estáticas** — existem durante todo o programa; eficientes mas sem recursão (FORTRAN 77, `static` em C)
2. **Dinâmicas na Pilha** — criadas/destruídas conforme escopo; permitem recursão (variáveis locais em C/Java)
3. **Dinâmicas no Monte (Heap) Explícitas** — alocadas manualmente (`malloc`/`new`); acessadas via ponteiros
4. **Dinâmicas no Monte Implícitas** — alocadas automaticamente ao receberem valor (JavaScript arrays, Perl)

---

## Teoria 4 — Tipos de Dados {#teoria-4}

### Tipos Primitivos
| Tipo | Características |
|---|---|
| **Inteiro** | Reflete o hardware; Java: byte, short, int, long |
| **Ponto Flutuante** | Aproximação de reais; float e double (IEEE 754) |
| **Decimal** | Precisão exata; para aplicações financeiras (COBOL, C# decimal) |
| **Booleano** | true/false; melhora legibilidade |
| **Caractere** | ASCII (8-bit) ou Unicode (16-bit, usado em Java) |
| **Cadeia (String)** | Sequência de caracteres; tamanho estático, dinâmico limitado ou dinâmico |

### Arrays (Matrizes)
Conjunto homogêneo de dados. Classificados por quando e onde são alocados:
1. **Estático** — faixas e armazenamento vinculados antes da execução (mais eficiente)
2. **Fixo Dinâmico na Pilha** — faixas estáticas, armazenamento em execução
3. **Dinâmico na Pilha** — faixas e armazenamento em execução, fixos após vinculação
4. **Dinâmico no Heap Fixo** — igual ao anterior mas memória no heap (`new` em Java)
5. **Dinâmico no Heap** — cresce e diminui durante execução (listas Python)

### Matrizes Associativas (Dicionários)
- Coleção de pares **chave → valor**
- Python: `dict` — `{"Mon": 77, "Tue": 79}`
- Perl: hashes com `%`
- Também em Java (HashMap), C++, C#, Ruby, Lua

### Registros (Structs)
- Agregado **heterogêneo** de elementos com nomes individuais
- `struct` em C, C++, C#
- Útil para modelar entidades: aluno (nome, matrícula, média)

### Ponteiros
- Variável que armazena **endereço de memória**
- Permite endereçamento indireto e gerenciamento dinâmico (heap)
- Valor especial `nil/null` = ponteiro inválido

### Tuplas e Listas (Python)
- **Tupla** — imutável: `myTuple = (3, 5.8, 'apple')`
- **Lista** — mutável: `myList = [3, 5.8, "grape"]`; indexada a partir de 0

### Verificação de Tipos
- **Coerção** — conversão implícita automática (int → float em Java)
- **Cast** — conversão explícita: `(int) numero` em C
- **Fortemente tipada** — todos os erros de tipo são detectados (ML, Ada)
- Detectar erros em **compilação** é melhor (mais barato) que em execução

---

## Teoria 5 — Expressões e Atribuição {#teoria-5}

### Operadores em Python
| Categoria | Exemplos |
|---|---|
| Aritméticos | `+`, `-`, `*`, `/`, `//`, `%`, `**` |
| Atribuição composta | `+=`, `-=`, `*=`, `/=` |
| Relacionais | `==`, `!=`, `<`, `>`, `<=`, `>=` |
| Lógicos | `and`, `or`, `not` |

### Precedência de Operadores
- Define qual operador é avaliado primeiro quando há diferentes níveis
- Exemplo: `a + b * c` → primeiro `b * c`, depois `+ a`
- Parênteses sempre substituem as regras de precedência

### Regras de Associatividade
- Definem a ordem quando operadores têm o **mesmo nível** de precedência
- Maioria das linguagens: **esquerda para direita**
- Exponenciação: **direita para esquerda** (Fortran, Ruby, Python)
  - `A ** B ** C` = `A ** (B ** C)`

### Notações
- **Infix** (convencional): `a + b` — operador entre os operandos
- **Prefix** (polonesa): `+ a b`
- **Postfix** (polonesa inversa): `a b +`

### Efeitos Colaterais
- Ocorrem quando uma função modifica parâmetros ou variáveis globais
- Podem causar resultados imprevisíveis em expressões como `a + fun(a)`
- Java garante avaliação **da esquerda para a direita**, evitando o problema

### Operadores Sobrecarregados
- Usar o mesmo operador para múltiplos propósitos
- `+` para int e float: normal e aceitável
- `&` em C: operador lógico E (binário) E endereço de variável (unário) — perigoso

### Conversões de Tipos
- **Alargamento (widening):** int → float (seguro)
- **Estreitamento (narrowing):** float → int (pode perder dados)
- **Coerção (implícita):** feita automaticamente pelo compilador
- **Cast (explícita):** `(int) x` em C; `Float(soma)` em Ada

### Avaliação em Curto-Circuito
- Resultado determinado sem avaliar todos os operandos
- `(a >= 0) && (b < 10)` — se `a < 0`, não avalia `b < 10`
- C, C++, Java: usam curto-circuito em `&&` e `||`

---

## Teoria 6 — Estruturas de Controle {#teoria-6}

### Sentenças de Seleção

#### Seleção de Duas Vias (if-else)
```python
# Python — indentação define os blocos
if x > y:
    x = y
    print("x era maior")
else:
    print("y é maior ou igual")
```

**Problema do else pendente (dangling else):** em linguagens como C/Java, um `else` é associado ao `if` mais próximo. Solução: usar chaves `{}` para deixar o bloco explícito.

#### Seleção Múltipla (switch/match)
- **C/C++:** `switch` com `case` e `break` (sem break, continua executando)
- **C#:** não permite queda implícita; strings são aceitas
- **Python:** usa `if/elif/else` encadeados (ou `match` no Python 3.10+)
- **Ada:** `case` com cobertura obrigatória de todos os casos

### Sentenças de Iteração (Laços)

#### Laços controlados por contador (for)
```c
// C — flexível: qualquer expressão nas 3 partes
for (int i = 0; i < 10; i++) { ... }
```
```python
# Python — itera sobre sequência
for i in range(10): ...
```

#### Laços controlados logicamente (while / do-while)
```c
while (cond) { ... }    // pré-teste: pode não executar nenhuma vez
do { ... } while (cond); // pós-teste: executa pelo menos uma vez
```

#### Iteração baseada em estrutura de dados (for-each)
```java
for (String s : lista) { ... }  // Java
```

### Desvio Incondicional (goto)
- Transfere controle para um local específico do programa
- Considerado prejudicial à legibilidade (Dijkstra, 1968)
- **Linguagens SEM goto:** Java, Python, Ruby
- C# mantém goto (usado em switch)

### Comandos Guardados (Dijkstra, 1975)
- Construção não-determinística: executa qualquer cláusula cuja guarda seja verdadeira
- Usado em programação concorrente (Ada)
- Garante corretude durante o desenvolvimento

---

## Teoria 7 — Parâmetros de Funções {#teoria-7}

### Conceitos Básicos
- **Parâmetro formal** — usado na **declaração** da função
- **Parâmetro efetivo** — valor passado na **chamada** da função

### Modos de Passagem de Parâmetros

#### Por Valor
- Uma **cópia** do valor é passada para a função
- Alterações dentro da função **não afetam** a variável original
- Mais seguro, mais simples

```c
void dobra(int x) { x *= 2; }  // não altera variável original
```

#### Por Referência (Ponteiro)
- A função recebe o **endereço** da variável original
- Alterações **afetam** a variável original
- Necessário para retornar múltiplos valores ou modificar estruturas

```c
void dobra(int *x) { *x *= 2; }  // altera variável original
dobra(&numero);                   // passa o endereço
```

#### Em Python — simulando referência
Python não tem ponteiros nativos. Para passar por referência, usa-se uma lista:
```python
maximo = [-1]          # "truque" com lista
soma_max(a, b, maximo) # lista é passada por referência
print(maximo[0])       # valor atualizado dentro da função
```

#### Em C# — modificadores de parâmetro
| Modificador | Direção | Descrição |
|---|---|---|
| *(nenhum)* | Entrada | Cópia do valor (default) |
| `out` | Saída | Referência, só devolve valor |
| `ref` | Entrada + Saída | Referência bidirecional |
| `params` | Entrada | Array de tamanho variável |

### Registro de Ativação
Bloco de informação criado a cada chamada de função, contendo:
- Parâmetros e variáveis locais da função
- Endereço de retorno
- Cópia dos registros salvos
- Valores temporários
- Valor de retorno (se houver)
- Ponteiro de ligação dinâmica (para o registro da função chamadora)

---

## Lab 1 — Evolução das LPs + Intro a C {#lab-1}

### Gerações de Linguagens (Henri Bal & Dick Grune)
- 1ª → Linguagem de máquina
- 2ª → Assembly
- 3ª → Linguagens de alto nível (C, Pascal, FORTRAN)
- 4ª → Linguagens de propósito específico (SQL)
- 5ª → Linguagens de IA (Prolog)
- 6ª → Linguagens visuais e agentes

### Linguagem C — Características
- Criada por **Dennis Ritchie** nos anos 1970 (DEC PDP-11)
- Linguagem de **médio nível** (combina alto e baixo nível)
- Base para C++, Java e C#
- Usada em: sistemas operacionais (Linux), jogos (Quake II), sistemas embarcados

### Estrutura de um Programa em C
```c
#include <stdio.h>       // diretiva de pré-processador

int main() {             // função principal
    int n, cubo;         // declaração de variáveis locais
    scanf("%d", &n);     // leitura de entrada
    cubo = n * n * n;    // cálculo
    printf("%d\n", cubo); // saída
    return 0;
}
```

---

## Lab 2 — Ponteiros em C {#lab-2}

### O que são Ponteiros?
> "Variável que armazena o endereço de outra variável na memória"

```c
int numero = 42;
int *ponteiro;           // declaração: * indica ponteiro
ponteiro = &numero;      // & pega o endereço da variável
printf("%d", *ponteiro); // * desreferencia: acessa o valor no endereço
```

### Ponteiros e Vetores
- O nome de um vetor **é** um ponteiro para o primeiro elemento
```c
int numeros[] = {21, 52, 33};
int *p = numeros;      // aponta para numeros[0]
printf("%d", *(p+1));  // acessa numeros[1] = 52
```

### Passagem por Ponteiro (por Referência em C)
```c
void duplicaValor(int *x) { *x *= 2; }

int main() {
    int numero = 5;
    duplicaValor(&numero);    // passa endereço
    printf("%d", numero);     // imprime 10
}
```

### Alocação Dinâmica de Memória
```c
#include <stdlib.h>

int *ptr = malloc(sizeof(int));   // aloca memória para 1 inteiro
if (ptr == NULL) { /* sem memória */ }
*ptr = 90;
free(ptr);                        // SEMPRE liberar após uso
```

### Ponteiro para Ponteiro (Referência Indireta)
```c
int a = 231;
int *pd = &a;     // ponteiro direto
int **pi = &pd;   // ponteiro para ponteiro
printf("%d", **pi); // dois * para chegar ao valor de a
```

---

## Lab 3 — C++ e POO {#lab-3}

### Histórico
- Criado por **Bjarne Stroustrup** (Bell Labs, década de 1980)
- Objetivo: adicionar POO ao C mantendo desempenho
- Inspirado em Simula (POO) + C (velocidade)
- Influenciou: Java, C#, CORBA IDL

### Estrutura de um Programa C++
```cpp
#include <iostream>      // biblioteca de E/S
using namespace std;     // evita escrever std:: em tudo

int main(void) {
    cout << "Olá, mundo" << endl;  // saída
    // cin >> variavel;             // entrada
    return 0;
}
```

### Elementos Importantes
| Elemento | Descrição |
|---|---|
| `#include <iostream>` | Inclui biblioteca de entrada/saída |
| `using namespace std;` | Dispensa prefixo `std::` |
| `cout <<` | Fluxo de saída (tela) |
| `cin >>` | Fluxo de entrada (teclado) |
| `endl` | Insere nova linha na saída |
| `//` | Comentário de linha |
| `/* */` | Bloco de comentário |

---

## Lab 4 — Python {#lab-4}

### Características
- **Criador:** Guido van Rossum (1991)
- Alto nível, interpretada, propósito geral
- Multiparadigma: procedural, OO e funcional
- Tipagem dinâmica e forte

### Linha do Tempo
- 1991 → Python 1.0
- 2000 → Python 2 (Unicode)
- 2008 → Python 3 (melhorias, sem redundâncias)

### Vantagens e Desvantagens
| Vantagens | Desvantagens |
|---|---|
| Código legível e conciso | Mais lento que C/C++ |
| Multiplataforma | Alto consumo de memória |
| Grande comunidade | GIL limita multithreading |
| Extensa biblioteca padrão | Não ideal para sistemas embarcados |
| Fácil integração com outras tecnologias | — |

### Principais Bibliotecas
| Área | Bibliotecas |
|---|---|
| Manipulação de dados | NumPy, Pandas |
| Visualização | Matplotlib, Seaborn |
| Machine Learning / IA | Scikit-learn, TensorFlow, PyTorch |
| Web | Flask, Django, FastAPI |
| Automação / Scraping | Selenium, BeautifulSoup |
| Banco de Dados | SQLAlchemy, PyMySQL |

---

## Lab 5 — Avaliação de Modelos de ML + Julia {#lab-5}

### Métricas de Avaliação de Classificação

**Matriz de Confusão:**
- **VP (Verdadeiro Positivo)** — classificado positivo, é positivo
- **VN (Verdadeiro Negativo)** — classificado negativo, é negativo
- **FP (Falso Positivo)** — classificado positivo, é negativo
- **FN (Falso Negativo)** — classificado negativo, é positivo

**Métricas:**

| Métrica | Fórmula | Foco |
|---|---|---|
| **Acurácia** | (VP + VN) / Total | % geral de acertos |
| **Precisão** | VP / (VP + FP) | Minimiza falsos positivos |
| **Recall (Sensibilidade)** | VP / (VP + FN) | Minimiza falsos negativos |
| **F1 Score** | 2 × (Precisão × Recall) / (Precisão + Recall) | Equilíbrio entre Precisão e Recall |

**Quando usar cada uma:**
- **Precisão** → quando errar o positivo é custoso (ex: classificar vídeo infantil)
- **Recall** → quando errar o negativo é custoso (ex: diagnóstico de doenças)
- **F1** → quando as duas importam igualmente (base desbalanceada)

---

### Linguagem Julia
- Criada em 2012 no **MIT** (Bezanson, Karpinski, Shah, Edelman)
- Objetivo: resolver o **"two-language problem"** — ser rápida como C e simples como Python
- Usa compilação **JIT (Just-In-Time)** com backend LLVM

**Características:**
| Característica | Descrição |
|---|---|
| Alto desempenho | Próximo a C/C++ via JIT |
| Sintaxe simples | Parecida com MATLAB e Python |
| Tipagem dinâmica e opcional | Flexível, mas permite tipos explícitos |
| **Multiple Dispatch** | A função chamada depende dos tipos de **todos** os argumentos |
| Multiparadigma | Imperativo, funcional, OO (via dispatch), paralelo |

**Áreas de aplicação:** computação científica, ciência de dados, engenharia, finanças quantitativas.

**Bibliotecas importantes:**
- `Flux.jl` — deep learning
- `JuMP.jl` — otimização matemática
- `DifferentialEquations.jl` — equações diferenciais

---

## Lab 6 — Detecção de Faces com OpenCV {#lab-6}

### Haar Cascade (Viola-Jones, 2001)
- Técnica clássica de detecção de objetos em imagens
- Usa **características Haar-like**: diferença da soma de pixels em regiões retangulares
- Principal vantagem: **baixo custo computacional** → viável em tempo real
- Funciona por cascata de classificadores fracos → classificador forte

### Detecção em Imagens (estático)
```python
import cv2

# Carrega imagem e converte para escala de cinza
img = cv2.imread("pessoa.jpg")
cinza = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

# Carrega classificador
clf = cv2.CascadeClassifier(
    cv2.data.haarcascades + "haarcascade_frontalface_default.xml"
)

# Detecta faces
faces = clf.detectMultiScale(cinza, scaleFactor=1.05, minNeighbors=7, minSize=(30,30))

# Desenha retângulos amarelos
for (x, y, w, h) in faces:
    cv2.rectangle(img, (x, y), (x+w, y+h), (0, 255, 255), 3)

cv2.imshow("Resultado", img)
cv2.imwrite("resultado.jpg", img)
cv2.waitKey(0)
```

### Detecção em Vídeo (tempo real)
```python
import cv2

clf = cv2.CascadeClassifier(cv2.data.haarcascades + "haarcascade_frontalface_default.xml")
camera = cv2.VideoCapture(0)  # 0 = webcam; ou "video.mp4" para arquivo

while True:
    (sucesso, frame) = camera.read()
    if not sucesso: break

    cinza = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY)
    faces = clf.detectMultiScale(cinza, scaleFactor=1.1, minNeighbors=15, minSize=(30,30))

    for (x, y, w, h) in faces:
        cv2.rectangle(frame, (x, y), (x+w, y+h), (0, 255, 255), 3)

    cv2.imshow("Detecção em tempo real", frame)

    if cv2.waitKey(1) & 0xFF == ord("s"):  # pressione S para sair
        break

camera.release()
cv2.destroyAllWindows()
```

### Parâmetros do detectMultiScale
| Parâmetro | Descrição |
|---|---|
| `scaleFactor` | Quanto a imagem é reduzida a cada escala (1.1 = 10%) |
| `minNeighbors` | Quantidade de vizinhos necessários para confirmar uma face |
| `minSize` | Tamanho mínimo da janela de detecção em pixels |

---

## 🔑 Tabela Comparativa — Paradigmas

| Paradigma | Foco | Exemplos | Conceito central |
|---|---|---|---|
| Imperativo Procedural | Como fazer, passo a passo | C, Pascal, COBOL | Sequência de comandos |
| Imperativo OO | Como fazer, com objetos | Java, C++, Python | Objetos + Herança |
| Declarativo Funcional | O que calcular | Haskell, Lisp, F# | Funções matemáticas, recursão |
| Declarativo Lógico | O que é verdadeiro | Prolog | Proposições + Inferência |
| Multiparadigma | Tudo acima | Python, Julia, Scala | Combinação de paradigmas |

---

## ⚡ Resumo Final — Pontos mais cobrados

1. **Paradigmas:** imperativo (procedural + OO) vs declarativo (funcional + lógico)
2. **Vinculação:** estática vs dinâmica — quando cada atributo é associado
3. **Tipagem:** estática vs dinâmica; forte vs fraca; coerção vs cast
4. **Ponteiros em C:** `*` para declarar/desreferenciar, `&` para pegar endereço
5. **Variáveis:** 6 atributos — nome, endereço, valor, tipo, tempo de vida, escopo
6. **Precedência e Associatividade:** definem a ordem de avaliação de expressões
7. **Passagem de parâmetros:** por valor (cópia) vs por referência (endereço)
8. **Haar Cascade:** scaleFactor, minNeighbors, minSize — o que cada um controla
9. **Métricas ML:** Precisão (evita FP), Recall (evita FN), F1 (equilíbrio)
10. **Estruturas de controle:** if-else, switch, for, while, do-while, goto (e por que não usá-lo)
