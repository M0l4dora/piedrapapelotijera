# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
El formato se basa en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el proyecto adhiere a [Versionado Semántico](https://semver.org/lang/es/).

## [1.0.0] - 2026-12-02

### Agregado

- Mini juego Piedra, Papel o Tijera contra la IA de la consola.
- Modelado con `struct Partida` (idPartida, jugador, eleccionJugador,
  eleccionIA, resultado).
- Persistencia en disco con `ofstream` en modo `ios::app`
  (`data/historial_partidas.txt`, formato CSV).
- Lectura del historial completo con `ifstream` (opción 2 del menú).
- Manejo de búfer con `cin.ignore()` antes de `getline`.
- Limpieza de compilación con `g++ -std=c++11`.
- Estructura obligatoria del repositorio (src/, docs/, data/, capturas/).
- Informe APA v7, manuales de programador y usuario, licencia MIT escolar.
