from enum import Enum

class EstadoVuelo(Enum):
    PROGRAMADO = "programado"
    EN_VUELO = "en vuelo"
    FINALIZADO = "finalizado"


class Pasajero:
    def __init__(self, nombre, asiento=None):
        self.nombre = nombre
        self.asiento = asiento
        self.avion = None


class Avion:
    def __init__(self, matricula, capacidad, piloto):
        self.matricula = matricula
        self.capacidad = capacidad
        self.piloto = piloto
        self.asientos = [None] * capacidad
        self.ubicacion = None
        self.vuelo = None
        self.en_vuelo = False

    def asignar_asiento(self, pasajero):
        for i in range(len(self.asientos)):
            if self.asientos[i] is None:
                self.asientos[i] = pasajero
                pasajero.asiento = i + 1
                pasajero.avion = self
                return
        raise ValueError("No hay asientos disponibles")

    def despegar(self):
        if not self.vuelo:
            raise ValueError("Sin vuelo asignado")
        if self.ubicacion != self.vuelo.origen:
            raise ValueError("No está en origen")
        if all(a is None for a in self.asientos):
            raise ValueError("Sin pasajeros")

        self.en_vuelo = True
        self.ubicacion = None
        self.vuelo.estado = EstadoVuelo.EN_VUELO

    def aterrizar(self):
        if not self.en_vuelo:
            raise ValueError("No está volando")

        self.en_vuelo = False
        self.ubicacion = self.vuelo.destino
        self.vuelo.estado = EstadoVuelo.FINALIZADO


class Vuelo:
    def __init__(self, vid, origen, destino, avion, hora):
        self.id = vid
        self.origen = origen
        self.destino = destino
        self.avion = avion
        self.hora = hora
        self.estado = EstadoVuelo.PROGRAMADO
import json

class Storage:
    def __init__(self, filename="data.json"):
        self.filename = filename

    def guardar(self, sistema):
        data = {
            "aviones": {},
            "vuelos": {},
            "pasajeros": {}
        }

        for m, av in sistema.aviones.items():
            data["aviones"][m] = {
                "capacidad": av.capacidad,
                "piloto": av.piloto,
                "ubicacion": av.ubicacion,
                "en_vuelo": av.en_vuelo,
                "asientos": [p.nombre if p else None for p in av.asientos]
            }

        for vid, v in sistema.vuelos.items():
            data["vuelos"][vid] = {
                "origen": v.origen,
                "destino": v.destino,
                "hora": v.hora,
                "estado": v.estado.value,
                "avion": v.avion.matricula
            }

        for nombre, p in sistema.pasajeros.items():
            data["pasajeros"][nombre] = {
                "asiento": p.asiento,
                "avion": p.avion.matricula if p.avion else None
            }

        with open(self.filename, "w") as f:
            json.dump(data, f, indent=4)

    def cargar(self, sistema):
        try:
            with open(self.filename) as f:
                data = json.load(f)
        except:
            return

        from models import Avion, Vuelo, Pasajero, EstadoVuelo

        # Aviones
        for m, av in data["aviones"].items():
            sistema.aviones[m] = Avion(m, av["capacidad"], av["piloto"])
            sistema.aviones[m].ubicacion = av["ubicacion"]
            sistema.aviones[m].en_vuelo = av["en_vuelo"]

        # Pasajeros
        for nombre, p in data["pasajeros"].items():
            sistema.pasajeros[nombre] = Pasajero(nombre)

        # Vuelos
        for vid, v in data["vuelos"].items():
            avion = sistema.aviones[v["avion"]]
            vuelo = Vuelo(vid, v["origen"], v["destino"], avion, v["hora"])
            vuelo.estado = EstadoVuelo(v["estado"])
            sistema.vuelos[vid] = vuelo
            avion.vuelo = vuelo
from models import *

class SistemaAerolinea:
    def __init__(self):
        self.aviones = {}
        self.vuelos = {}
        self.pasajeros = {}

        self.aeropuertos = {
            "mazatlan", "culiacan", "obregon",
            "hermosillo", "tijuana"
        }

    def registrar_pasajero(self, nombre, matricula):
        if nombre in self.pasajeros:
            raise ValueError("Pasajero ya existe")

        avion = self.aviones[matricula]
        p = Pasajero(nombre)
        avion.asignar_asiento(p)

        self.pasajeros[nombre] = p
from sistema import SistemaAerolinea
from storage import Storage

def main():
    sistema = SistemaAerolinea()
    storage = Storage()

    storage.cargar(sistema)

    while True:
        print("\n1. Alta avión\n2. Alta pasajero\n0. Salir")
        op = input("Opción: ")

        try:
            if op == "1":
                sistema.aviones[input("Matricula: ")] = \
                    __import__("models").Avion(
                        input("Matricula: "),
                        int(input("Capacidad: ")),
                        input("Piloto: ")
                    )

            elif op == "2":
                sistema.registrar_pasajero(
                    input("Nombre: "),
                    input("Avión: ")
                )

            elif op == "0":
                storage.guardar(sistema)
                break

        except Exception as e:
            print("Error:", e)

main()
