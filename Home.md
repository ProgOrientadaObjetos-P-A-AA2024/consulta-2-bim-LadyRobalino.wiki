#  Herencia en Python
### La herencia es un proceso mediante el cual se puede crear una clase hija que hereda de una clase padre, compartiendo sus métodos y atributos. Además de ello, una clase hija puede sobreescribir los métodos o atributos, o incluso definir unos nuevos.

### Se puede crear una clase hija con tan solo pasar como parámetro la clase de la que queremos heredar. En el siguiente ejemplo podemos ver como se puede usar la herencia en Python, con la clase Perro que hereda de Animal. Así de fácil.

### Definimos una clase padre
class Animal:
    pass

### Creamos una clase hija que hereda de la padre
class Perro(Animal):
    pass
### De hecho podemos ver como efectivamente la clase Perro es la hija de Animal usando __bases__

print(Perro.__bases__)
###  (<class '__main__.Animal'>,)
### De manera similar podemos ver que clases descienden de una en concreto con __subclasses__.

print(Animal.__subclasses__())
### [<class '__main__.Perro'>]

Ejemplo de Herencia:

![herencia](https://github.com/user-attachments/assets/90b9e0c2-28a5-41fe-afde-c691fbf926c8)


***

# Polimorfismo en Python
### El polimorfismo es un concepto fundamental en la programación orientada a objetos que permite a objetos de diferentes clases ser tratados a través de la misma interfaz. En Python, esto significa que diferentes tipos de objetos pueden ser utilizados de manera intercambiable si implementan los mismos métodos.

## Polimorfismo a través de la herencia:
### Subclases que heredan de una clase base pueden redefinir métodos, permitiendo que los objetos de estas subclases sean tratados de la misma manera que los objetos de la clase base.

## Polimorfismo a través de interfaces comunes: 
### Diferentes clases pueden implementar los mismos métodos, permitiendo que los objetos de estas clases sean utilizados de manera intercambiable.
## Python permite que diferentes clases tengan métodos con el mismo nombre, pero con implementaciones específicas para cada clase. Esto significa que un método puede comportarse de manera diferente dependiendo del objeto que lo invoque.

def imprimir_informacion_vehiculo(vehiculo):
    vehiculo.mostrar_informacion()

mi_coche = Coche('Toyota', 'Corolla', 'Sedán')
mi_vehiculo = Vehiculo('Honda', 'Civic')

imprimir_informacion_vehiculo(mi_coche)
imprimir_informacion_vehiculo(mi_vehiculo)
## En el ejemplo anterior, la función imprimir_informacion_vehiculo puede aceptar cualquier objeto que tenga un método mostrar_informacion, demostrando cómo el polimorfismo permite tratar objetos de diferentes clases de manera uniforme.
## La combinación de herencia y polimorfismo en Python facilita la creación de estructuras de código flexibles y extensibles, donde las nuevas funcionalidades pueden ser añadidas o modificadas con facilidad, manteniendo al mismo tiempo la claridad y la cohesión del código.

Ejemplo de Polimorfismo:

![polimorfismo](https://github.com/user-attachments/assets/a2805fb5-4dcc-475a-b16a-f2cb7f0efaa0)

***


# Bibliografías:

Aguinaga, S. (2018). Introducción a la Programación en Python: Algoritmos y lógica de programación para principiantes. Alfaomega.
Rubio, J. (2016). Python: Curso práctico de formación. Aprende a programar con Python desde cero. Anaya Multimedia.

Python Software Foundation. (s.f.). Documentación oficial de Python. Recuperado de https://docs.python.org/es/3/tutorial/classes.html

Manzano, J. (2019). Introducción a la programación con Python 3: Algoritmos, estructuras de datos y programación orientada a objetos. Ediciones Paraninfo.


