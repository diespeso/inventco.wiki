Se presenta un tutorial de ejemplo para:
* crear un modulo de funcionalidad
* crear una pestaña gráfica
* añadir la pestaña a la ventana principal

# Antes que nada
Antes que nada recomiendo instalar la ultima versión de python (marcar la casilla del instalador para que lo añada a path automáticamente).
Instalar un editor de codigo (IDE), recomiendo visual studio, atom o sublime texts.
Hacerse una cuenta en github
Estudiar como funciona github
Instalar git en la computadora
Configurar git
Estudiar comandos basicos de git (clone, pull, push, commit, add, branch, checkout, etc.)

# Para ejecutar el programa y colaborar
**Para ejecutarlo, primero instalar [PYTHON](https://www.python.org/)(marcar la casilla del instalador para que lo añada a path automáticamente)**

**Luego iniciar sesión en su cuenta de github, e ir a [este mismo repositorio](https://github.com/diespeso/inventco)**

**Clona ese repo, ya sea descargandolo o copiando tu link y haciendo git clone (tu link) en tu pc con git bash**

**Abre el directorio que se descargo en tu editor favorito**

**haz una branch, osea una rama, esto es hacer una copia del repo dentro del mismo repo donde puedes experimentar sin afectar a main, osea sin poder dañar o afectar a los demas, se hace asi:**

**git checkout -b implementar_simulacion**

**revisa que ahora este en esa rama corriendo: git branch**

**si quieres cambiar de rama corre: git branch (rama)**

**una vez que estes en tu rama personal**

**Haz los cambios que gustes**

**Haz pruebas y guarda tus cambios**

**Abre git bash en la carpeta o cmd y corre git add * para registrar lo que quieres aportar**

**Ahora corre git commit -m "aqui pon entre comillas un mensaje que diga que cambios hiciste, que implementaste, etc., trata de ser breve."**

**Tus cambios estan guardados en tu pc, pero no en tu repo, entonces debes correr git push origin (nombre de la branch) NOTA: TIENES QUE REGISTRAR TU BRANCH EN CASO DE QUE SEA NUEVA, CORRE git push --set-upstream origin (nombre de la rama), ESTO SOLO SE HACE UNA VEZ**

**Si no es la primera vez que haces push con una branch nueva, entonces solo corre git push origin (nombre de la branch)**

**Ahora tus cambios estan en github seguros en tu rama personal**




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
        print("el nombre fue: {}".format(self.mensaje))

if __name__ == '__main__': #si se corre directamente en consola
    reg = Registrar()
    reg.nombre("Maradonio")
    reg.mostrar_nombre()

```

Recomiendo revisar la funcionalidad de tu codigo ejecutandolo desde cmd o desde visual studio code:

![](https://github.com/diespeso/inventco/blob/main/repo_imgs/consola_registrar.PNG)

# Haciendo una pestaña

Las pestañas van en la carpeta interfaz
![](https://github.com/diespeso/inventco/blob/main/repo_imgs/directorios.PNG)

```python
#archivo interfaz\interfaz_app_registrar.py

from tkinter import *
from tkinter import ttk #importar cosas que vaya a utilizar de tkinter, a veces
                        #necesitarán importar aparte otras cosas como messageboxes

from interfaz.ventana import * #importar modulo de la ventana

#este es un ejemplo, deben separar la funcionalidad del apartado grafico
#yo generalmente primero programo "un motor" que hace todo lo que necesito sin gui
#y luego lo importo para usarlo conectando entrys de la interfaz a atributos
# del objeto. haganlo asi, muy recomendado.
from app_registrar import Registrar

#valores de espacio entre entradas y labels 
#estos son valores de estilo que elegi cuando hice la app, pueden solo copiarlos y pegarlos
p_x = 3
p_y = 3
p_x_l = 10 #p_x largos
p_y_l = 10
w = 10

class InterfazAppRegistrar(Frame):
    #hacer que tu pestaña herede de Frame
    def __init__(self, master):
        #el constructor debe llamar al constructor de su padre.
        Frame.__init__(self, master)
        self.master = master
        #aqui termina la parte obligatoria del constructor

        #definir todas las variables que queramos obtener de esta pestaña
        #recomiendo inicializar sus tipos de forma explicita
        self.nombre_producto = ""
        self.costo_pedido = 0.0
        self.costo_faltante = 0.0
        self.costo_inventario = 0.0 #costo por tenerlo en el inventario
        self.punto_reorden = 0
        self.cantidad_ordenar = 0

        #definir todos los elementos graficos estaticos que usaremos,
        #inicializarlos a None
        #si son entradas prefijo entry, botones btn, si son labels lbl o txt
        self.entry_nombre_producto = None
        self.entry_costo_pedido = None
        self.entry_costo_faltante = None
        self.entry_costo_inventario = None
        self.entry_punto_reorden = None
        self.entry_cantidad_ordenar = None 

        self.btn_registrar = None

        #definir los componentes que harán el trabajo de procesamiento de los
        #datos, osea el motor que se haya programado,
        #si el constructor no necesita datos, entonces hacer el objeto de una
        #vez
        #self.registrar = None #el constructor necesita datos
        self.app_registrar = Registrar() # el constructor no necesita datos

        #OBLIGATORIO DEFINIR ESTA FUNCION DONDE SE CREARAN TODOS LOS COMPONENTES GRAFICOS
        self.init_interfaz()

    def init_interfaz(self):
        #aqui se crean todos los componentes graficos estaticos
        #osea componentes que se veran en cuanto se abra esta pestaña

        #a mi me gusta separar la creacion de entradas y labels y ponerla
        #en dos funciones porque suelen ser muchas, pero ustedes decidan
        self.add_labels()
        self.add_entradas()

        #al final establecer los botones
        #asi se crea un button, command es una funcion que se llamara cada vez
        #que se de click en el boton, esta funcion debe aceptar solo self como argumento
        self.btn_registrar = ttk.Button(self, text="Registrar", command=self.registrar)
        #luego de crearlo debemos ponerlo en la pestaña
        self.btn_registrar.grid(column=1, row=3)

    def add_labels(self):
        #recomiendo poner en orden las labels y recordar
        #que primero es label y a su derecha una entrada
        #esta label esta en (1,2), su entry debe estar en (2,2)
        ttk.Label(self, text="Nombre:").grid(
            column = 1, row = 2, padx = p_x_l, pady = p_y)
    
    def add_entradas(self):
        #hacer la entrada, w esta declarada hasta arriba en este archivo
        self.entry_nombre_producto = ttk.Entry(self, width=w) 
        self.entry_nombre_producto.grid(column = 2, row = 2, padx = p_x_l, pady = p_y)
    
    def registrar(self):
        #ejemplo: tomamos el valor que se haya introducido en la entrada de nombre
        #de producto
        self.nombre_producto = self.entry_nombre_producto.get()
        #usamos el dato obtenido para alimentar el motor registrar
        self.app_registrar.nombre(self.nombre_producto)
        self.app_registrar.mostrar_nombre()
```

# Añadir pestaña a la ventana

Para poder ver la pestaña se debe de agregar a la clase Ventana en ventana.py

```python
#archivo interfaz\ventana.py
#importamos la clase pestaña que construimos
from interfaz.interfaz_app_registrar import InterfazAppRegistrar

#se omite codigo no relevante

class Ventana(Frame):
	# solo hay una ventana en el programa, aqui se añaden las pestañas que se vayan a usar.
	def __init__(self, master=None): #constructor de la ventana
		Frame.__init__(self, master)
		self.master = master
		#declarar todas las pestañas (tabs) que contendrá esta ventana
		self.tab_control = None #controlador que tiene las pestañas
		self.tab_regitrar = None #declaramos pestaña de app registrar ESTO ES LO UNICO QUE TIENEN QUE HACER AQUI, DECLARAR LA NUEVA PESTAñA

#se omite codigo no relevante
#dentro de la clase Ventana:
	def crear_tabs(self):
		#crea el control de tabs y todas las tabs de la app
		self.tab_control = ttk.Notebook(self) # tab de control, no es visible pero es el padre de las demas
		#se crean los objetos de las pestañas y se añaden a esta ventana
	#esta es la parte que tienen que hacer
		self.tab_registrar = InterfazAppRegistrar(self.tab_control)
		self.tab_control.add(self.tab_registrar, text="Registrar")

```

# Resultados
Corremos el programa y nos vamos a la pestaña registrar, antes de dar click al botón registrar, se ve esto:
![](https://github.com/diespeso/inventco/blob/main/repo_imgs/result1.PNG)

Luego de darle click al botón registrar:
![](https://github.com/diespeso/inventco/blob/main/repo_imgs/result2.PNG)
