#Lista de bloques importados para funciones como: Temporizador, Imagen, Sonido, etc...
!pip install pillow
import os
import urllib.request
import time
from IPython.display import Audio, display
from tqdm import tqdm
import sqlite3
from PIL import Image

#Bienvenida: Menú de Sonidos....................................................
url_imagen = "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/MenuSound.JPG" #URL tomada de github
nombre_imagen = "MenuSound.JPG" #Nombre del archivo en github
urllib.request.urlretrieve(url_imagen, nombre_imagen) #descarga del archivo desde github
img = Image.open(nombre_imagen) #Definimos una variable para la imagen
display(img) #Mostramos la imagen en la consola
print("")
print(" Sea bienvenido al configurador de alarmas en tiempo real y personalización de sonidos.🎺🎺")

#Diccionario de alarmas.........................................................
#Creamos 2 diccionarios con los links de github de los audios para su posterior descarga y utilización en el programa.
urls_audios = {
    "Wisin.mp3": "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/Wisin.mp3",
    "Bizcochito.mp3": "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/Bizcochito.mp3",
    "Chinese.m4a": "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/Chinese.m4a",
    "iPhone.m4a": "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/iPhone.m4a",
    "EAS.m4a": "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/EAS.m4a",
    "Pluh.mp3": "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/Pluh.mp3",
    "Timbre.m4a": "https://raw.githubusercontent.com/brauliopajarito-debug/Sonidillos/main/Timbre.m4a"
}
for nombre_archivo, url in urls_audios.items():
    if not os.path.exists(nombre_archivo):
        urllib.request.urlretrieve(url, nombre_archivo)

sonidos = {
    "1": "Wisin.mp3",
    "2": "Bizcochito.mp3",
    "3": "Chinese.m4a",
    "4": "iPhone.m4a",
    "5": "EAS.m4a",
    "6": "Pluh.mp3",
    "7": "Timbre.m4a"
}

#Funciones temporizador.........................................................
def temporizador_minutos(minutos, archivo_sonido): #Creación de la función para el temporizador
    total_segundos = int(abs(minutos * 60)) #Transformación de los minutos a segundos

    print(f"\n ⏲ Temporizador iniciado por {minutos} minutos... \n")
    for _ in tqdm(range(total_segundos), desc="Progreso", unit="s", ncols=90): #Se imprime la barra temporizadora en tiempo real
        time.sleep(1) #Delay de 1 segundo entre cada ciclo for

    display(Audio(archivo_sonido, autoplay=True)) #Se muestra el audio y se reproduce automáticamente
    print("\n ¡Tiempo completado!\n 🛸🛸🛸🛸")
    time.sleep(1)

#Funciones Base de datos........................................................
def inicializar_bd():
    #Crea la base de datos y la tabla si no existen.
    conexion = sqlite3.connect("timer_config.db")
    cursor = conexion.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS configuracion (
            clave TEXT PRIMARY KEY,
            valor TEXT
        )
    ''')
    conexion.commit()
    conexion.close()
    print("✅ Base de datos inicializada correctamente.")

def guardar_preferencia(clave, valor):
    #Inserta o actualiza un dato en la tabla.
    conexion = sqlite3.connect("timer_config.db")
    cursor = conexion.cursor()
    cursor.execute('''
        INSERT OR REPLACE INTO configuracion (clave, valor)
        VALUES (?, ?)
    ''', (clave, str(valor)))
    conexion.commit()
    conexion.close()
    print(f"💾 Guardado con éxito: [{clave} = {valor}]")

def leer_preferencia(clave):
    #Devuelve el valor guardado con esa clave, o None si no existe.
    conexion = sqlite3.connect("timer_config.db")
    cursor = conexion.cursor()
    cursor.execute("SELECT valor FROM configuracion WHERE clave = ?", (clave,))
    resultado = cursor.fetchone()
    conexion.close()
    if resultado:
        return resultado[0]
    return None

# Inicializamos la base de datos...............................................
if __name__ == "__main__":
    inicializar_bd()

# Menú principal...............................................................
while True: #Se ejecuta constantemente la lista de opciones hasta salir del programa
    print("""
    ---   ¿Qué acción desea hacer? 😎   ---

    a) SELECCIONAR ALARMA. ✅
    b) CONFIGURAR TEMPORIZADOR. ⌛⏲⏲
    c) CONSULTAR CONFIGURACIÓN. 🤔🤔
    d) EJECUTAR ALARMA. 🤖👾
    e) Salir. 👋👋

    """)
    opc = input("Ingrese una opción: ")

    if opc in ("a", "A"):
        # A. Seleccionamos el sonido de la alarma
        print("\nSonidos disponibles:")
        for numero, archivo in sonidos.items(): #El ciclo busca la opción seleccionada en la lista de sonidos
            print(f"  {numero}. {archivo}")
        Alrm = input("🎶 Elija el número del sonido: ")
        if Alrm in sonidos:
            guardar_preferencia("Sonido_alarma", sonidos[Alrm]) #Se guarda en la lista de la base de datos la opción seleccionada
        else:
            print("❌ Opción de sonido no válida.") #En caso de no elegir un número válido, se repite el ciclo

    elif opc in ("b", "B"):
        # B. Guardamos el tiempo del temporizador
        tiempo_txt = input("Ingrese el tiempo del temporizador (minutos): ") #Se toma el tiempo por el usuario y se múltiplica por los segundos equivalentes
        try:
            float(tiempo_txt)
            guardar_preferencia("Tiempo", tiempo_txt)
        except ValueError:
            print("❌ Ingrese un número válido.")

    elif opc in ("c", "C"):
        # C. Mostramos la alarma guardada
        sonido_recuperado = leer_preferencia("Sonido_alarma") #Se recupera de la base de datos los valores seleccionados mediante la clave
        tiempo_recuperado = leer_preferencia("Tiempo")
        print(f"""🔍 Valor recuperado de la base de datos:
            🔊 Sonido: {sonido_recuperado}
            ⌛  Tiempo: {tiempo_recuperado}  """) #Se le notifica al usuario imprimiendo los valores

    elif opc in ("d", "D"):
        # D. Ejecutar temporizador
        tiempo_guardado = leer_preferencia("Tiempo")
        sonido_guardado = leer_preferencia("Sonido_alarma") #Al ejecutar, se toman los valores guardados directamente de la base de datos

        if tiempo_guardado is None:
            print("⚠️ Primero configure el tiempo con la opción c.") #De no tener datos guardados, no deja ejecutar
        elif sonido_guardado is None:
            print("⚠️ Primero seleccione un sonido con la opción a.") #De no tener datos guardados, no deja ejecutar
        else:
            minutos = float(tiempo_guardado)
            if minutos > 0:
                temporizador_minutos(minutos, sonido_guardado)

    elif opc in ("e", "E"):
        # E. Salir del programa
        print("Saliendo del configurador...")
        time.sleep(3)
        print("Gracias por usar 😋😋")
        break

    #EN CASO DE PRESIONAR ENTER, SE REPITE LA EJECUCIÓN DE LA ALARMA CON LA CONFIGURACIÓN ANTERIOR
    elif opc in (""): #Es una opción espejo del inciso "d)" (ejecutar)
        tiempo_guardado = leer_preferencia("Tiempo")
        sonido_guardado = leer_preferencia("Sonido_alarma")

        if tiempo_guardado is None:
            print("⚠️ Primero configure el tiempo con la opción c.")
        elif sonido_guardado is None:
            print("⚠️ Primero seleccione un sonido con la opción a.")
        else:
            minutos = float(tiempo_guardado)
            if minutos > 0:
                temporizador_minutos(minutos, sonido_guardado)
    else:
        print("❌ Opción no válida.")
        print("")
