# The function abstraction

### The `X_inicial` and `X_final` properties
These properties tell to the `plotar()` method where to start and
where to end the drawing of the function, respectively. If you just don't mind that,
put the `X_INICIAL` and `X_FINAL` constants to draw all across the screen.


> Note: I tried to make it directly on the function, but for some reason (maybe ES6)
it break everything.


### The `resolucao` property
Defines the resolution of the function, putting more or less points in the same path.
For parabollas, something like 0.015 is good to balance visualization and performance,
and for straight lines, 0.05.

### The `cor` property
Defines the color of the function.

### The `calcular(int valor_de_X): int valor_de_Y` abstract method
Each function type must have your own declared calcular() method. It is where
the expression of the function calculates the corresponding value of X.


