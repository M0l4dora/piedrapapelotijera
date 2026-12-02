# Piedra, Papel o Tijera — con persistencia de datos (struct + fstream)

Mini juego de **Piedra, Papel o Tijera** contra la Inteligencia Artificial de la
consola, desarrollado en C++ (C++11). Cada partida jugada se registra
automáticamente en una estructura `struct Partida` y se guarda físicamente en
un archivo de texto (`data/historial_partidas.txt`) en disco, en modo
**append** (`ios::app`), de modo que los datos persisten entre ejecuciones.

**Actividad 7 — Laboratorio de Programación (LPR) 2026**
E.E.S.T. N° 1 "Eduardo Ader" — Vicente López — 5° año 3° Grupos A-B.

## Integrantes

- **Alumno:** Julian Fricker
- **Profesor:** Yamil Ganduglia

## Estructura del repositorio

```
piedrapapelotijera/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── docs/
│   ├── InformeEEST1_LPR2026_ACT07_G03_FrickerJulian_Informe_v1.0.0.pdf   (Informe APA v7)
│   └── manuales/
│       ├── manual_programador_v1.0.0.md
│       ├── manual_programador_v1.0.0.pdf
│       ├── manual_usuario_v1.0.0.md
│       └── manual_usuario_v1.0.0.pdf
├── CHANGELOG.md
├── src/
│   ├── main.cpp                    (Programa principal del juego en C++)
│   └── piedrapapelotijera.exe      (Ejecutable compilado — no se versiona en git)
├── data/
│   └── historial_partidas.txt      (Archivo de persistencia generado)
└── capturas/
    ├── jugada_consola.png          (Captura del menú y partida jugada)
    └── archivo_disco.png           (Captura del archivo .txt abierto)
```

## Compilar (PowerShell desde la raíz del repositorio)

```powershell
g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe
```

## Ejecutar

```powershell
.\src\piedrapapelotijera.exe
```

Ejecutar desde la raíz del repositorio; también funciona ejecutándolo desde `src/`.
La ruta de persistencia se resuelve automáticamente a `data/historial_partidas.txt`.

## Cómo jugar

1. Opción **1**: jugar una partida. Ingresar nickname y elegir 1 = Piedra,
   2 = Papel, 3 = Tijera. La IA elige al azar. El resultado
   (Victoria / Empate / Derrota) se guarda en `data/historial_partidas.txt`.
2. Opción **2**: ver el historial completo recuperado desde disco.
3. Opción **3**: salir. Los datos permanecen en disco y se recuperan al
   volver a abrir el programa.

Formato de registro (CSV):

```
idPartida,jugador,eleccionJugador,eleccionIA,resultado
```
