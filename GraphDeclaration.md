Responsável por declarar os gráficos que estarão disponíveis. Siga o exemplo para fazer o seu próprio.

```
const exponencial = new Graph(
    {
        label: 'Função exponencial',
        resolution: 0.5,
        _color: 'red'
    },
    new UserInterface(200),
    new Exponencial(
        {label: 'h', value: 2},
        {label: 'k', value: 3},
        {label: 'a', value: 20},
        {label: 'b', value: 5}  
    )
);
```

O objeto, primeira coisa passada ao objeto Graph, trata-se dos parâmetros: resolução, nome dado ao gráfico e a cor dele.
O `UserInterface(200)` traz a interface de usuário ao gráfico, juntamente com um número par posicionar os inputs.
Por fim, o `Exponencial()` trata-se da equação que será executada, juntamente aos coeficientes da mesma.