## Creacion del juego

## Desarrollo del código
Para inicial el código del juego piedra, papel o tijera contra la computadora. Se tiene que crear el main donde contendrá todas las funciones del código. <br>

### Importar bibliotecas y crear variables con valores para los colores y resultados
```python
import flet as ft
import random
```
- `import flet as ft` : Es para activar nuestro framework que mostrará nuestro juego a través de flet.
- `import random` : Es necesario para que sea al azar lo que escogerá (piedra, papel o tijera) el programa en respuesta.
``` python
    color_letras_botones = "white"
    color_boton_piedra = "#353528"
    color_boton_papel = "#353528"
    color_boton_tijera = "#353528"
```
En esta parte se configuran los colores de las letras de los botones y del mismo boton.
```python
    mensaje_accion = ft.Text("", size=20, italic=True, color="grey") #Lo que el programa eligio
    mensaje_resultado = ft.Text("", size=25, weight="bold") #Si se gana, pierde o empata
    mostrar_eleccion = ft.Text("", size=25, italic=True, weight="bold") #Lo que selecciono el usuario
```
Son las variables que mostraran el texto del resultado y las elecciones del usuario y el programa

### Crear evento del juego
```python
    def jugar(e):
        # array de opciones
        opciones = ["Piedra", "Papel", "Tijera"]
        computadora = random.choice(opciones)
        usuario = e.control.data
```
Se crea la funcion del click en jugar con el evento. 
- `opciones = ["Piedra", "Papel", "Tijera"]`: Se crea el array con las opciones que contendra para nuestro random en respuesta al iniciar el juego.
- `computadora = random.choice(opciones)` : Es la variable de nuestra computadora que guardara el la opcion que haya escogido nuestra biblioteca (`random`) del array anteriormente creado.
- `usuario = e.control.data` : Atrae el valor del boton que fue presionado por el usuario
 ```python     
        # Mostrar elecciones
        mensaje_resultado.value = "" # Limpiamos resultado anterior
        mensaje_accion.value = f"La computadora eligió: {computadora}"
        mostrar_eleccion.value = f"Tu escogiste: {usuario}"
        page.update()
```
Solo se atraen los valores que mostrara la computadora y lo que haya escogido el usuario y se configura el valor que returnaran. Ademas que se actualiza la pagina cada que se cambie de eleccion por el usuario y del random choice.
```python
        # Lógica de victoria
        if usuario == computadora:
            resultado = f"¡Empate! 😦"
        elif (usuario == "Piedra" and computadora == "Tijera") or \
             (usuario == "Papel" and computadora == "Piedra") or \
             (usuario == "Tijera" and computadora == "Papel"):
            resultado = f"¡Ganaste! 😉 "
        else:
            resultado = f"Perdiste 🥺..."

        # resultado final
        mensaje_resultado.value = resultado
        page.update()
```
Es la parte final de nuestra funcion que hace el juego, pues aca colocan las condicones (`if`) que compara las elecciones (piedra, papel o tijera) del usuario con la computadora (la variable que resguarda el valor que escoge al azar nuestra biblioteca de random), 
tambien se coloca si hay empate en caso de que la eleccion del usuario y la de la computadora sea la misma o en caso de que el usuario pierda se agrega como else. <br>
Finalmente, se agrega el retorno del resultado que se calcular anteriormente en el if, el cual se da en las variables anteriormente creadas, se agrega un `page.update()` para actualizar en cada cambio de opcion.

### Creacion de los botones de elecciones
```python
# Botones
    btn_piedra = ft.ElevatedButton(
        "Piedra", on_click=jugar, data="Piedra",
        style=ft.ButtonStyle(color=color_letras_botones, bgcolor=color_boton_piedra),icon=ft.Icons.LANDSCAPE, icon_color=ft.Colors.GREY_100
    )
    btn_papel = ft.ElevatedButton(
        "Papel", on_click=jugar, data="Papel",
        style=ft.ButtonStyle(color=color_letras_botones, bgcolor=color_boton_papel), icon=ft.Icons.DESCRIPTION,icon_color=ft.Colors.WHITE
    )
    btn_tijera = ft.ElevatedButton(
        "Tijera", on_click=jugar, data="Tijera",
        style=ft.ButtonStyle(color=color_letras_botones, bgcolor=color_boton_tijera),  icon=ft.Icons.CONTENT_CUT, icon_color=ft.Colors.BLUE_GREY
    )
```
