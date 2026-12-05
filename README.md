# Informe de Cálculo de la Complejidad Computacional

**Integrantes:**
* Benjamín Lopera Ochoa (`2515144-2724`)
* Sebastián Martínez Cabrera (`2519817`)

---

# Binary Search Tree : Insertion (HackerRank)

Solución en Java 8 para el problema **Binary Search Tree : Insertion** de HackerRank.

## Complejidad Computacional
* **Peor caso (inserción):** $O(n)$ (cuando los elementos ingresan ordenados y el árbol degenera en una lista enlazada).

1. Abrir una terminal en la carpeta donde se encuentra `Solution_2.java`.
2. Compilar el código fuente:
   ```bash
   javac Solution.java
   ```
3. Ejecutar la clase compilada (`Solution`):
   ```bash
   java Solution
   ```
4. Ingresar por consola la cantidad de nodos $t$ seguida de los $t$ valores enteros separados por espacio o salto de línea:
   ```text
   6
   4 2 3 1 7 6
   ```
5. **Salida esperada (recorrido en preorden):**
   ```text
   4 2 1 3 7 6
   ```


### 1.1 Modelado de la recurrencia $T(n)$
* **Caso base ($n = 0$, referencia `null`):** Se evalúa `root == null` (verdadero) y se instancia el nuevo nodo $\rightarrow T(0) = 1$.
* **Caso recursivo ($n \ge 1$):** Se evalúa `root == null` (falso), `data < root.data` (falso) y `data > root.data` (verdadero) —3 comparaciones constantes— más el llamado recursivo sobre un subárbol de tamaño $n - 1$:

$$T(n) = \begin{cases} 1, & n = 0 \\ T(n - 1) + 3, & n \ge 1 \end{cases}$$

### 1.2 Demostración por Sustitución ($O$-Grande — Peor Caso)

* **Primer Paso — Meta:**
  $$T(n) \le c \cdot n \quad \forall n \ge n_0$$

* **Segundo Paso — Hipótesis Inductiva:**
  $$T(n - 1) \le c \cdot (n - 1)$$

* **Tercer Paso — Sustitución en la recurrencia y resolución:**
  $$T(n) \le c(n - 1) + 3$$
  $$T(n) \le c \cdot n - c + 3$$
  Para garantizar que $c \cdot n - c + 3 \le c \cdot n$, se exige:
  $$-c + 3 \le 0 \implies c \ge 3$$

* **Cuarto Paso — Verificación de casos base para determinar $c$ y $n_0$:**
  Tomamos $n_0 = 1$:
  $$T(1) = T(0) + 3 = 1 + 3 = 4$$
  Evaluando en la meta con $n = 1$:
  $$4 \le c(1) \implies c \ge 4$$
  Escogemos $c = 4$ y $n_0 = 1$ (cumple $c \ge 3$):
  * Para $n = 1$: $T(1) = 4 \le 4(1) = 4$ (Cumple).
  * Para $n = 2$: $T(2) = T(1) + 3 = 7 \le 4(2) = 8$ (Cumple).

* **Conclusión:**
  Con $c = 4$ y $n_0 = 1$, queda demostrado formalmente que $\forall n \ge 1 \implies T(n) \le 4n$, por lo tanto:
  $$T(n) \in O(n)$$

### 1.3 Verificación por Método Maestro (Caso Balanceado)
Cuando el árbol está balanceado, cada llamada descarta la mitad de los nodos restantes ($T(n) = 1 \cdot T(n/2) + 3$):
* Parámetros: $a = 1$, $b = 2$, $f(n) = 3$.
* Cota crítica: $n^{\log_b a} = n^{\log_2 1} = n^0 = 1$.
* Dado que $f(n) = \Theta(1) = \Theta(n^{\log_2 1})$, aplica el **Caso 2 del Teorema Maestro**:
  $$T(n) = \Theta(n^{\log_2 1} \cdot \log_2 n) = \Theta(\log_2 n)$$

---

## 2. Tree: Height of a Binary Tree (`solution_2.py`)

Sea $n$ el número total de nodos del árbol y $T(n)$ el número de operaciones elementales ejecutadas por la función `height(root)`.

1. Abrir una terminal en la carpeta donde se encuentra `solution_2.py`.
2. Ejecutar el script con Python 3:
   ```bash
   python solution.py
   ```
   *(En sistemas Linux/macOS puede requerirse `python3 solution_2.py`).*
3. Ingresar por consola el número de nodos $t$ y la secuencia de valores separados por espacio:
   ```text
   7
   3 5 2 1 4 6 7
   ```
4. **Salida esperada (altura del árbol):**
   ```text
   3
   ```

### 2.1 Modelado de la recurrencia $T(n)$
* **Caso base ($n = 0$, `root is None`):** Se evalúa `if root is None:` (verdadero) y se retorna `-1` $\rightarrow T(0) = 1$.
* **Caso recursivo ($n \ge 1$):** Se evalúa `root is None` (falso, 1 comparación), se realizan dos llamadas recursivas sobre los subárboles izquierdo ($n_L$) y derecho ($n_R$) con $n_L + n_R = n - 1$, y se ejecuta `1 + max(...)` (2 operaciones constantes):

$$T(n) = \begin{cases} 1, & n = 0 \\ T(n_L) + T(n_R) + 3, & n \ge 1 \end{cases}$$

En el **peor caso** (árbol completamente sesgado, donde $n_L = n - 1$ y $n_R = 0$):
$$T(n) = T(n - 1) + T(0) + 3 = T(n - 1) + 1 + 3 = T(n - 1) + 4 \quad \forall n \ge 1$$

### 2.2 Demostración por Sustitución ($O$-Grande — Peor Caso)

* **Primer Paso — Meta:**
  $$T(n) \le c \cdot n \quad \forall n \ge n_0$$

* **Segundo Paso — Hipótesis Inductiva:**
  $$T(n - 1) \le c \cdot (n - 1)$$

* **Tercer Paso — Sustitución en la recurrencia y resolución:**
  $$T(n) \le c(n - 1) + 4$$
  $$T(n) \le c \cdot n - c + 4$$
  Para que $c \cdot n - c + 4 \le c \cdot n$, se requiere:
  $$-c + 4 \le 0 \implies c \ge 4$$

* **Cuarto Paso — Verificación de casos base para determinar $c$ y $n_0$:**
  Tomamos $n_0 = 1$:
  $$T(1) = T(0) + 4 = 1 + 4 = 5$$
  Evaluando en la meta con $n = 1$:
  $$5 \le c(1) \implies c \ge 5$$
  Escogemos $c = 5$ y $n_0 = 1$ (cumple $c \ge 4$):
  * Para $n = 1$: $T(1) = 5 \le 5(1) = 5$ (Cumple).
  * Para $n = 2$: $T(2) = T(1) + 4 = 9 \le 5(2) = 10$ (Cumple).

* **Conclusión:**
  Con $c = 5$ y $n_0 = 1$, queda demostrado formalmente que $\forall n \ge 1 \implies T(n) \le 5n$, por lo tanto:
  $$T(n) \in O(n)$$

### 2.3 Verificación por Método Maestro (Árbol Balanceado)
Si el árbol es perfectamente balanceado ($n_L = n_R = n/2$), la ecuación de recurrencia es $T(n) = 2T(n/2) + 3$:
* Parámetros: $a = 2$, $b = 2$, $f(n) = 3$.
* Cota crítica: $n^{\log_b a} = n^{\log_2 2} = n^1 = n$.
* Como $f(n) = 3 = O(n^{1 - \epsilon})$ con $\epsilon = 1$ ($f(n)$ crece polinómicamente más lento que $n$), aplica el **Caso 1 del Teorema Maestro**:
  $$T(n) = \Theta(n^{\log_2 2}) = \Theta(n)$$

**Síntesis final:** Tanto en un árbol balanceado como en un árbol degenerado, la función `height` tiene una cota exacta de $\Theta(n)$ en tiempo, y una complejidad espacial de $O(h)$ por la pila de llamadas recursivas.


