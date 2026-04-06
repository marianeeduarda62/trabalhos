# Identificadores,variáveis e constantes 
Identificadores são nomes dados a elementos do programa e devem seguir regras como começar com letra ou “_”, não conter espaços e não usar palavras reservadas.
Variáveis armazenam valores que podem ser alterados durante a execução, sendo declaradas e inicializadas ao receberem um valor.
Constantes representam valores fixos que não devem mudar, geralmente escritas em letras maiúsculas.
As boas práticas de nomenclatura incluem padrões como `snake_case`, `camelCase` e `PascalCase`.
Quanto à mutabilidade, valores mutáveis podem ser alterados diretamente, enquanto valores imutáveis não mudam, e qualquer modificação resulta na criação de um novo valor.
#### Exemplo em pyton:
Identificadores codigo :
public class Teste {
    int idade = 20;

    public static void main(String[] args) {
        Teste t = new Teste();
        System.out.println(t.idade);
    }
}
Variaveis codigo:
public class Variavel {
    public static void main(String[] args) {
        int numero = 10;
        numero = 20; // pode mudar
        System.out.println(numero);
    }
}
Constante codigo:
public class Constante {
    public static void main(String[] args) {
        final int ANO = 2025;
        System.out.println(ANO);
    }
}

