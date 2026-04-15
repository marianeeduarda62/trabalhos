# 1. Fundamentos e Lógica de Programação

## Identificadores, Variáveis e Constantes

### 🔹 Identificadores

São os nomes dados a variáveis, métodos, classes, etc.

✅ **Regras de nomenclatura em Java:**

* Devem começar com letra, `$` ou `_`
* Não podem começar com número
* Não podem conter espaços
* Não podem ser palavras reservadas (`int`, `class`, `if`, etc.)
* Java diferencia maiúsculas de minúsculas (case-sensitive)

✔️ **Exemplos válidos:**

```java
int idade;
double salarioTotal;
String nomeCompleto;
```

❌ **Exemplos inválidos:**

```java
int 2idade;        // começa com número
int nome completo; // tem espaço
int class;         // palavra reservada
```

---

### 🔹 Variáveis

São usadas para armazenar valores que podem mudar.

📌 **Declaração:**

```java
int idade;
```

📌 **Inicialização:**

```java
idade = 16;
```

📌 **Declaração + inicialização:**

```java
int idade = 16;
```

---

### 🔹 Constantes

Em Java, usamos a palavra-chave `final`.

👉 Uma constante não pode ter seu valor alterado depois de definida.

📌 **Exemplo:**

```java
final double PI = 3.14;
```

⚠️ **Convenção:**

* Nome em MAIÚSCULAS

```java
final int MAX_ALUNOS = 30;
```

---

### 🔹 Valores Mutáveis vs Imutáveis

#### 🔄 Mutáveis

Podem ser alterados após a criação.

📌 Exemplo:

```java
int x = 10;
x = 20;
```

📌 Exemplo com objeto mutável:

```java
StringBuilder texto = new StringBuilder("Olá");
texto.append(" mundo");
```

---

#### 🔒 Imutáveis

Não podem ser alterados depois de criados.
Qualquer “mudança” cria um novo objeto.

📌 Exemplo:

```java
String nome = "Ana";
nome = nome + " Silva";
```

---

# Tipos de Dados

### 🔹 Tipos nativos (primitivos)

São os tipos básicos da linguagem.

📌 Exemplos:

```java
int idade = 16;
float altura = 1.75f;
char letra = 'A';
boolean ativo = true;
```

✅ **Características:**

* Já existem na linguagem
* Armazenam valores simples
* Mais rápidos e usam menos memória

---

### 🔹 Tipos definidos pelo usuário

Criados pelo programador para representar dados mais complexos.

📌 Exemplo:

```java
class Pessoa {
    String nome;
    int idade;
}
```

📌 Uso:

```java
Pessoa p = new Pessoa();
p.nome = "Ana";
p.idade = 16;
```

---

### 🆚 Diferença principal

| Tipo                  | Quem define | Exemplo          |
| --------------------- | ----------- | ---------------- |
| Primitivo             | Java        | int, float, char |
| Definido pelo usuário | Programador | class Pessoa     |

---

# Operadores e Expressões

### 🔹 Operadores Aritméticos

| Operador | Significado   | Exemplo |
| -------- | ------------- | ------- |
| +        | soma          | a + b   |
| -        | subtração     | a - b   |
| *        | multiplicação | a * b   |
| /        | divisão       | a / b   |
| %        | resto         | a % b   |

📌 Exemplo:

```java
int a = 10;
int b = 3;

int soma = a + b;
int divisao = a / b;
int resto = a % b;
```

---

### 🔹 Expressões Matemáticas

```java
int resultado = (10 + 5) * 2;
```

**Ordem de precedência:**

1. ()
2. * / %
3. * -

---

### 🔹 Operadores Relacionais

| Operador | Significado    |
| -------- | -------------- |
| ==       | igual          |
| !=       | diferente      |
| >        | maior          |
| <        | menor          |
| >=       | maior ou igual |
| <=       | menor ou igual |

📌 Exemplo:

```java
int idade = 18;
boolean maiorDeIdade = idade >= 18;
```

---

### 🔹 Operadores Lógicos

| Operador | Significado |   |         |
| -------- | ----------- | - | ------- |
| &&       | E (AND)     |   |         |
|          |             |   | OU (OR) |
| !        | NÃO (NOT)   |   |         |

📌 Exemplo:

```java
int idade = 20;
boolean temCarteira = true;

boolean podeDirigir = idade >= 18 && temCarteira;
```

---

### 🔹 Expressões Lógicas

```java
int nota = 7;
int frequencia = 80;

boolean aprovado = (nota >= 6) && (frequencia >= 75);
```

---

### ⚡ Exemplo Completo

```java
int a = 5;
int b = 2;

int resultado = (a + b) * 3;
boolean teste = resultado > 10 && a < b;

System.out.println(resultado);
System.out.println(teste);
```

---

### ✅ Resumo

* Operadores aritméticos → contas
* Operadores relacionais → comparações
* Operadores lógicos → condições
* Expressões → combinação de tudo

---

# Conversão de Tipos (Casting)

### 🔹 Conversão Implícita

Feita automaticamente pelo Java.

📌 Exemplo:

```java
int numero = 10;
double resultado = numero;
```

---

### 🔼 Hierarquia:

```
byte → short → int → long → float → double
```

---

### 🔹 Conversão Explícita

Feita manualmente pelo programador.

📌 Exemplo:

```java
double valor = 9.7;
int inteiro = (int) valor;
```

---

### 🧠 Diferença

| Tipo      | Quem faz    | Risco | Exemplo      |
| --------- | ----------- | ----- | ------------ |
| Implícita | Java        | Não   | int → double |
| Explícita | Programador | Sim   | double → int |

---

### ⚡ Exemplos

✔ Implícito:

```java
int a = 5;
double b = a;
```

✔ Explícito:

```java
double a = 5.8;
int b = (int) a;
```

---

### 🚨 Erro comum

```java
int a = 10;
int b = 3;

double resultado = a / b; // 3.0
```

✔ Correto:

```java
double resultado = (double) a / b; // 3.33
```

---

### ✅ Resumo Final

* Implícita → automática
* Explícita → manual
* Casting explícito:

```java
(tipo) valor
```

# 2. Controle de Fluxo e Decisão

Aqui, o foco é demonstrar como o código toma decisões e repete tarefas.

---

## 🔹 Dados e Operadores Lógicos

Os operadores lógicos são usados para combinar ou inverter condições.

### 📌 Principais operadores:

| Operador | Nome      | Função                                                 |         |                                                 |
| -------- | --------- | ------------------------------------------------------ | ------- | ----------------------------------------------- |
| `&&`     | AND (E)   | Verdadeiro se **todas** as condições forem verdadeiras |         |                                                 |
| `        |           | `                                                      | OR (OU) | Verdadeiro se **pelo menos uma** for verdadeira |
| `!`      | NOT (NÃO) | Inverte o valor lógico                                 |         |                                                 |

---

### 📌 Exemplos:

```java
int idade = 18;
boolean temCarteira = true;

boolean podeDirigir = idade >= 18 && temCarteira; // true
```

```java
boolean resultado = (idade < 18) || temCarteira; // true
```

```java
boolean negacao = !temCarteira; // false
```

---

## 🔹 Estruturas de Seleção

Permitem que o programa tome decisões com base em condições.

---

### 📌 if / else

```java
int idade = 16;

if (idade >= 18) {
    System.out.println("Maior de idade");
} else {
    System.out.println("Menor de idade");
}
```

---

### 📌 if / else if / else

```java
int nota = 7;

if (nota >= 9) {
    System.out.println("Excelente");
} else if (nota >= 6) {
    System.out.println("Aprovado");
} else {
    System.out.println("Reprovado");
}
```

---

### 📌 switch

Usado quando há várias opções fixas.

```java
int dia = 3;

switch (dia) {
    case 1:
        System.out.println("Domingo");
        break;
    case 2:
        System.out.println("Segunda");
        break;
    case 3:
        System.out.println("Terça");
        break;
    default:
        System.out.println("Outro dia");
}
```

---

## 🔹 Estruturas de Repetição (Laços)

São usadas para repetir um bloco de código várias vezes.

---

### 🔁 for

Usado quando sabemos quantas vezes repetir.

```java
for (int i = 0; i < 5; i++) {
    System.out.println(i);
}
```

✔ Executa 5 vezes (0 até 4)

---

### 🔁 while

Executa enquanto a condição for verdadeira.

```java
int i = 0;

while (i < 5) {
    System.out.println(i);
    i++;
}
```

✔ Pode executar 0 ou mais vezes

---

### 🔁 do-while

Executa **pelo menos uma vez**, mesmo se a condição for falsa.

```java
int i = 0;

do {
    System.out.println(i);
    i++;
} while (i < 5);
```

✔ Executa primeiro, depois verifica a condição

---

## 🧠 Comparação dos Laços

| Estrutura | Quando usar                              | Execução mínima |
| --------- | ---------------------------------------- | --------------- |
| for       | Quando sabe o número de repetições       | 0 vezes         |
| while     | Quando depende de condição               | 0 vezes         |
| do-while  | Quando precisa executar ao menos uma vez | 1 vez           |

---

## ✅ Resumo

* Operadores lógicos ajudam na tomada de decisão
* `if` e `switch` controlam o fluxo do programa
* `for`, `while` e `do-while` permitem repetição de tarefas
* Controle de fluxo define **como e quando o código executa**

---
# 3. Programação Orientada a Objetos (POO)

Esta é a parte central do trabalho. A POO organiza o código de forma que ele represente objetos do mundo real.

---

## 🔹 Elementos Básicos

### 🧱 Classe

É um **molde** para criar objetos.

```java
class Pessoa {
    String nome;
    int idade;
}
```

---

### 🧍 Objeto

É uma **instância da classe**.

```java
Pessoa p1 = new Pessoa();
p1.nome = "Ana";
p1.idade = 16;
```

---

### 📌 Atributos

São as **características** do objeto.

```java
String nome;
int idade;
```

---

### ⚙️ Métodos

São as **ações** que o objeto pode realizar.

```java
void falar() {
    System.out.println("Olá!");
}
```

---

## 🔹 Propriedades e Modificadores de Acesso

Controlam **quem pode acessar** os dados.

| Modificador | Acesso                                       |
| ----------- | -------------------------------------------- |
| public      | Acesso de qualquer lugar                     |
| private     | Acesso apenas dentro da classe               |
| protected   | Acesso na mesma classe, pacote ou subclasses |

---

### 📌 Exemplo:

```java
class Pessoa {
    private String nome;

    public void setNome(String nome) {
        this.nome = nome;
    }

    public String getNome() {
        return nome;
    }
}
```

👉 Aqui o atributo está protegido (`private`) e acessado por métodos.

---

## 🔹 Os 4 Pilares da POO

---

### 🔒 Encapsulamento

Protege os dados e esconde detalhes internos.

```java
private int idade;

public int getIdade() {
    return idade;
}
```

✔ Evita acesso direto indevido

---

### 🧬 Herança

Permite que uma classe herde características de outra.

```java
class Animal {
    void fazerSom() {
        System.out.println("Som");
    }
}

class Cachorro extends Animal {
}
```

✔ Reutilização de código

---

### 🎭 Polimorfismo

Uma ação pode ter **várias formas**.

```java
class Animal {
    void fazerSom() {
        System.out.println("Som genérico");
    }
}

class Gato extends Animal {
    void fazerSom() {
        System.out.println("Miau");
    }
}
```

✔ Mesmo método, comportamentos diferentes

---

### 🧠 Abstração e Interfaces

Define **o que deve ser feito**, não como.

```java
interface Animal {
    void fazerSom();
}

class Cachorro implements Animal {
    public void fazerSom() {
        System.out.println("Latido");
    }
}
```

✔ Funciona como um “contrato”

---

## 🔹 Acoplamento

### 🔗 O que é?

É o nível de **dependência entre classes**.

---

### ❌ Alto acoplamento (ruim)

```java
class Pedido {
    Pagamento pagamento = new Pagamento();
}
```

👉 Uma classe depende diretamente da outra

---

### ✅ Baixo acoplamento (bom)

```java
class Pedido {
    Pagamento pagamento;

    Pedido(Pagamento pagamento) {
        this.pagamento = pagamento;
    }
}
```

👉 Mais flexível e fácil de modificar

---

## ✅ Resumo

* Classes e objetos representam o mundo real
* Atributos = dados | Métodos = ações
* Modificadores controlam acesso
* Pilares da POO:

  * Encapsulamento → proteção
  * Herança → reutilização
  * Polimorfismo → múltiplas formas
  * Abstração → simplificação
* Baixo acoplamento = código mais organizado e flexível

---
CONCLUSÃO

A Programação Orientada a Objetos é fundamental para a construção de sistemas modernos, pois permite organizar melhor o código, facilitar a manutenção e promover reutilização. Com seus pilares, torna possível desenvolver aplicações mais escaláveis, flexíveis e fáceis de evoluir ao longo do tempo.














