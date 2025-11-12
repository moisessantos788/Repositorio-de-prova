# Repositorio-de-prova
Perfeito 👍 Vamos abordar **as regras fundamentais da sintaxe do Python** (com exemplos práticos), e depois comparar **cada item** com o **Java**, mostrando as diferenças principais.

---

## 🐍 **Python — Regras Fundamentais de Sintaxe**

### 1️⃣ Sensibilidade a maiúsculas e minúsculas

* Python **diferencia letras maiúsculas e minúsculas**.

  ```python
  nome = "Ana"
  Nome = "Carlos"
  print(nome)  # Ana
  print(Nome)  # Carlos
  ```

  → `nome` e `Nome` são **variáveis diferentes**.

---

### 2️⃣ Instruções e ponto e vírgula

* Cada instrução geralmente ocupa **uma linha**.
* O ponto e vírgula (`;`) **é opcional** — pode separar instruções na mesma linha, mas raramente se usa.

  ```python
  x = 10
  y = 20; print(x + y)  # permitido, mas pouco comum
  ```

---

### 3️⃣ Comentários

* Comentários de **uma linha** começam com `#`.
* Comentários **de múltiplas linhas** geralmente usam **strings de aspas triplas**, embora não sejam tecnicamente comentários oficiais (apenas ignorados se não forem usados).

  ```python
  # Comentário de uma linha

  """
  Este é um comentário
  de múltiplas linhas
  """
  ```

---

### 4️⃣ Blocos de código

* **Indentação define blocos** (não há chaves `{}` como em Java).
* O padrão é **4 espaços** por nível.

  ```python
  if True:
      print("Dentro do bloco")
  print("Fora do bloco")
  ```

---

### 5️⃣ Identificadores (nomes)

* Devem começar com **letra ou sublinhado** (`_`), e podem conter **letras, números e `_`**.
* **Não podem começar com número**.
* **Case-sensitive**.

  ```python
  idade = 25
  _nome = "Maria"
  # 2idade = 25  ❌ inválido
  ```

---

### 6️⃣ Literais

* São **valores fixos** no código, como números, strings, booleanos, listas, etc.

  ```python
  10              # inteiro
  3.14            # float
  "texto"         # string
  True, False     # booleanos
  [1, 2, 3]       # lista
  ```

---

### 7️⃣ Espaços em branco

* **Importantes para identação**, mas ignorados em outras partes (entre operadores, por exemplo).

  ```python
  x = 1 + 2    # correto
  y=3+4        # também correto
  if x > 0:
      print("positivo")  # indentação obrigatória
  ```

---

### 8️⃣ Variáveis e constantes

* **Variáveis** são criadas automaticamente ao receber um valor.
* **Tipo é dinâmico** — muda conforme o valor atribuído.
* **Constantes** não existem formalmente, mas por convenção, usamos **maiúsculas**.

  ```python
  idade = 25
  idade = "vinte e cinco"  # permitido

  PI = 3.1416  # constante por convenção
  ```

---

## ☕ **Comparação com Java**

| Conceito                            | **Python**                                  | **Java**                                                  |
| ----------------------------------- | ------------------------------------------- | --------------------------------------------------------- |
| **1. Case-sensitive**               | Sim (`nome` ≠ `Nome`)                       | Sim (`nome` ≠ `Nome`)                                     |
| **2. Instruções e ponto e vírgula** | `;` opcional                                | `;` **obrigatório** em todas as instruções                |
| **3. Comentários**                  | `#` (uma linha) e `"""` (múltiplas)         | `//` (uma linha), `/* ... */` (múltiplas)                 |
| **4. Blocos de código**             | Definidos por **indentação**                | Definidos por **chaves `{}`**                             |
| **5. Identificadores**              | Começam com letra/_; sensíveis a maiúsculas | Mesmo padrão; sensíveis a maiúsculas                      |
| **6. Literais**                     | Tipagem **dinâmica**                        | Tipagem **estática** (tipo declarado)                     |
| **7. Espaços em branco**            | Importantes na indentação                   | Ignorados, servem só para legibilidade                    |
| **8. Variáveis e constantes**       | Sem declaração prévia, tipo dinâmico        | Devem ser **declaradas com tipo** (`int`, `String`, etc.) |
| **Constantes**                      | Por convenção (`PI = 3.14`)                 | Palavra-chave `final` (`final double PI = 3.14;`)         |

---

### 📘 Exemplo comparativo

#### **Python**

```python
PI = 3.14

def area_circulo(raio):
    return PI * raio ** 2

print(area_circulo(5))
```

#### **Java**

```java
public class Circulo {
    static final double PI = 3.14;

    static double areaCirculo(double raio) {
        return PI * Math.pow(raio, 2);
    }

    public static void main(String[] args) {
        System.out.println(areaCirculo(5));
    }
}
```

---

Quer que eu monte uma **tabela-resumo colorida (formato Markdown)** com os exemplos lado a lado (Python × Java) para estudo rápido?
