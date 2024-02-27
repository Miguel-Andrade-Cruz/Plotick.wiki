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

### The `calcular()` abstract method
Each function type must have your own declared calcular() method. It is where
the expression of the function calculates the corresponding value of X.
It is a 'private' function, so you don't need to call it.
#### **Syntax:**

`this.calcular(valor_de_X): valor_de_Y;`

### The plotar() method
It is responsible for call the calcular() method, correct the origin point, consider the scale of the grid and draw the points on the same.
You need to call it inside the `draw()` function.
#### **Syntax:**

`someFunction.plotar();`
