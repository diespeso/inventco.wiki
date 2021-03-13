# Antes que nada
Antes que nada recomiendo instalar la ultima versión de python (marcar la casilla del instalador para que lo añada a path automáticamente).
Instalar un editor de codigo (IDE), recomiendo visual studio, atom o sublime texts.
Hacerse una cuenta en github
Estudiar como funciona github
Instalar git en la computadora
Configurar git
Estudiar comandos basicos de git (clone, pull, push, commit, add, branch, checkout, etc.)

# Crear el modulo 'motor'
Recomiendo primero programar la funcionalidad y probarla en consola:
```python
#archivo app_registrar.py en la carpeta principal
class Registrar:
    #clase motor de ejemplo
    #una clase motor es la clase que tiene toda la funcionalidad logica
    #tomando en cuenta solo datos y operaciones, nada grafico
    def __init__(self):
        self.mensaje = ""

    def nombre(self, nombre):
        self.mensaje = nombre
    
    def mostrar_nombre(self):
        print("el nombre fue: {}".format(self.nombre))

if __name__ == '__main__': #si se corre directamente en consola
    reg = Registrar()
    reg.nombre("Maradonio")
    reg.mostrar_nombre()

```

![](https://github.com/diespeso/inventco/tree/main/repo_imgs)
