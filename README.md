# PPCYI_T1_VJ_1492_24_368
Proyectos 1 Vuelos 

                                                  Diagrama de clases
![DIAGRAMA DE CLASE JPEG](https://github.com/user-attachments/assets/3791ae3a-6969-4b45-af82-34c763e4e400)

Link video de youtube: https://youtu.be/5W8jQolzwCE

# PROYECTO 1 - SISTEMA DE REGISTRO DE VUELOS
# Programación para la Ciencia y la Ingeniería II

# Importamos la librería que permite leer archivos XML
import xml.etree.ElementTree as ET

# CLASE VUELO
# Esta clase funciona como el "molde" para guardar cada vuelo

class Vuelo:
    def __init__(self, codigo, origen, destino, duracion, aerolinea):
        # Atributos del vuelo
        self.codigo = codigo
        self.origen = origen
        self.destino = destino
        self.duracion = duracion
        self.aerolinea = aerolinea

    # Método para mostrar la información del vuelo
    def mostrar_info(self):
        print("\n--- INFORMACIÓN DEL VUELO ---")
        print("Código:", self.codigo)
        print("Origen:", self.origen)
        print("Destino:", self.destino)
        print("Duración:", self.duracion, "horas")
        print("Aerolínea:", self.aerolinea)

# LISTA GLOBAL
# Aquí se almacenarán todos los objetos tipo Vuelo

lista_vuelos = []

# FUNCIÓN PARA CARGAR ARCHIVO XML
# Lee el archivo y guarda los vuelos en la lista

def cargar_archivo():
    ruta = input("Ingrese la ruta del archivo XML: ")

    try:
        # Abrimos y leemos el archivo XML
        tree = ET.parse(ruta)
        root = tree.getroot()

        # Recorremos cada etiqueta <vuelo> dentro del XML
        for vuelo_xml in root.findall("vuelo"):

            # Extraemos los datos del XML
            codigo = vuelo_xml.find("codigo").text
            origen = vuelo_xml.find("origen").text
            destino = vuelo_xml.find("destino").text

            # Convertimos duración a entero porque es número
            duracion = int(vuelo_xml.find("duracion").text)

            aerolinea = vuelo_xml.find("aerolinea").text

            # VALIDACIÓN: verificar que no exista el código

            existe = False

            for vuelo in lista_vuelos:
                if vuelo.codigo == codigo:
                    existe = True
                    break

            # Si el código no existe, lo agregamos
            if not existe:
                nuevo_vuelo = Vuelo(codigo, origen, destino, duracion, aerolinea)
                lista_vuelos.append(nuevo_vuelo)
            else:
                print("El vuelo con código", codigo, "ya existe y no se agregó.")

        print("Archivo cargado correctamente.")

    except:
        print("Error al leer el archivo. Verifique la ruta.")

# FUNCIÓN PARA MOSTRAR DETALLE DE UN VUELO ESPECÍFICO

def detalle_vuelo():
    codigo_buscar = input("Ingrese el código del vuelo: ")

    for vuelo in lista_vuelos:
        if vuelo.codigo == codigo_buscar:
            vuelo.mostrar_info()
            return  # Termina la función si lo encuentra

    print("Vuelo no encontrado.")

# FUNCIÓN PARA AGRUPAR VUELOS POR AEROLÍNEA

def agrupar_por_aerolinea():

    # Diccionario para agrupar
    # Clave: nombre aerolínea
    # Valor: lista de códigos
    aerolineas = {}

    for vuelo in lista_vuelos:

        # Si la aerolínea no existe en el diccionario, la creamos
        if vuelo.aerolinea not in aerolineas:
            aerolineas[vuelo.aerolinea] = []

        # Agregamos el código del vuelo a esa aerolínea
        aerolineas[vuelo.aerolinea].append(vuelo.codigo)

    # Mostramos los resultados agrupados
    for aerolinea, codigos in aerolineas.items():
        print("\nAerolínea:", aerolinea)
        for codigo in codigos:
            print("   -", codigo)

# FUNCIÓN PARA ORDENAR POR DURACIÓN (DE MAYOR A MENOR)

def ordenar_por_duracion():

    # sorted: ordena la lista
    # key: indica que ordene por el atributo duracion
    # reverse=True: indica de mayor a menor
    vuelos_ordenados = sorted(lista_vuelos, key=lambda v: v.duracion, reverse=True)

    print("\n--- VUELOS ORDENADOS POR DURACIÓN ---")
    for vuelo in vuelos_ordenados:
        print(vuelo.codigo, "-", vuelo.duracion, "horas")

# MENÚ PRINCIPAL
# Se ejecuta en ciclo while hasta que el usuario decida salir

def menu():
    while True:

        print("\n==============================")
        print("        MENÚ PRINCIPAL")
        print("==============================")
        print("1. Cargar archivo ")
        print("2. Detalle de vuelo específico")
        print("3. Agrupar vuelos por aerolínea")
        print("4. Ordenar más duración a menor duración")
        print("5. Salir")

        opcion = input("Seleccione una opción: ")

        if opcion == "1":
            cargar_archivo()

        elif opcion == "2":
            detalle_vuelo()

        elif opcion == "3":
            agrupar_por_aerolinea()

        elif opcion == "4":
            ordenar_por_duracion()

        elif opcion == "5":
            print("Saliendo del programa...")
            break  # Rompe el ciclo while

        else:
            print("Opción inválida. Intente nuevamente.")

# INICIO DEL PROGRAMA

menu()
