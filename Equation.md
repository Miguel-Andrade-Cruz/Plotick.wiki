## Descrição
Responsável por guardar lógica da equação que gera o valor de y.

## Como criar
Para criar uma nova equação basta extendê-la da classe `Equation` e seguir os passos:

- colocar no método `constructor()` os coeficientes utilizados pela função
- chamar o método `super()`, colocando todos os coeficientes dentro de uma lista, dentro do método
- caso for uma função paramétrica, escrever dois métodos, `calcualateX(coefs, T)` e `calculateY(coefs, T)`, chamando seus coeficientes por ordem alfabética, através do método `get()` em coefs.


## Exemplo

```


// Uma função normal
class Exponencial extends Equation
{
    constructor(a)
    {
        super([a]);
    }


    calculateY(coefs, x)
    {
        return coefs.get('A') * x **2;
    }
}


// Uma função paramétrica
class Elipse extends Equation
{
    constructor(h, k, a, b)
    {
        super([a, b, h, k]);
    }


    calculateX(coefs, T)
    {
        return coefs.get('A') + coefs.get('C') * cos(T);
    }


    calculateY(coefs, T)
    {
        return coefs.get('B') + coefs.get('D') * cos(T);
    }
}
```