# How to create a new function?

In case you don't understand the code, This page will show you how to create a new function:

* Go to the last function class added and underneath it, create a new class that extends the mother class `Funcao`, like this:

![image](https://github.com/Angelium-Eddra/Plotick/assets/109885682/a4057b0e-4edf-4cf8-b36f-ca4144bd3223)




* Add the constructor method with all the properties of any function to the parent's constructor method. If your new function uses
coefficients, add them as properties "locally":

![image](https://github.com/Angelium-Eddra/Plotick/assets/109885682/d5b70574-1cc0-4676-bcbb-149d92b81424)


 

* Declare the `calcular()` method writing the correspondent formula you want to value of Y:

![image](https://github.com/Angelium-Eddra/Plotick/assets/109885682/48bcb12f-8423-4a8d-853c-c65b21deae7f)




* Instantiate a new object of the class you have coded and finally, call the `plotar()` method inside `function draw()`:

![image](https://github.com/Angelium-Eddra/Plotick/assets/109885682/23240767-bde2-49a6-b527-47f8bc495caf)

![image](https://github.com/Angelium-Eddra/Plotick/assets/109885682/b5b3af9b-a1fb-41ed-84c2-667a0b83df30)

## And all done! 

![image](https://github.com/Angelium-Eddra/Plotick/assets/109885682/1003049b-a902-4f13-995e-6c80873deaa8)
