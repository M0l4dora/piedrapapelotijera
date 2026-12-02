# Manual de Usuario — Piedra, Papel o Tijera (v1.0.0)

**Juego:** mini juego contra la IA de la consola con persistencia de datos.
**Alumno:** Julian Fricker · **Profesor:** Yamil Ganduglia · **Año:** 2026

## 1. Requisitos

- Windows 10/11 con el ejecutable `piedrapapelotijera.exe` (ya compilado) en `src/`.
- Ejecutar el programa **desde la raíz del repositorio** `piedrapapelotijera/`.

## 2. Ejecutar

En PowerShell, desde la raíz:

```powershell
.\src\piedrapapelotijera.exe
```

## 3. Menú principal

```
--- MENU PRINCIPAL DE JUEGO Y PERSISTENCIA ---
1. Jugar Partida (Piedra, Papel o Tijera)
2. Ver Historial de Partidas Guardadas en Disco (.txt)
3. Salir del Sistema
Ingrese una opcion (1-3):
```

- Escriba el número y presione **Enter**.

## 4. Jugar una partida (opción 1)

1. Ingrese su **Nombre / Nickname** y presione **Enter**.
2. Elija su jugada:
   - `1` = **Piedra**
   - `2` = **Papel**
   - `3` = **Tijera**
3. La IA elige al azar. Se muestra la jugada de ambos y el **resultado**:
   - **Victoria** (ganaste), **Empate**, o **Derrota**.
4. Se muestra `[DISCO] Partida resguardada con exito` y la partida queda guardada.

Reglas: Piedra vence a Tijera; Tijera vence a Papel; Papel vence a Piedra; igual = Empate.

## 5. Ver historial (opción 2)

Muestra todas las partidas guardadas en `data/historial_partidas.txt`, recuperadas
desde disco, con `Partida #id | Jugador | ... vs ... | Resultado`, y el total de registros.

## 6. Salir (opción 3)

Finaliza el programa. **Los datos permanecen en disco**; al volver a abrir, la
opción 2 muestra el historial completo.

## 7. Persistencia

Cada partida se agrega (append) a `data/historial_partidas.txt` en formato CSV:
`idPartida,jugador,eleccionJugador,eleccionIA,resultado`.
No se sobrescriben partidas anteriores. Borrar ese archivo reinicia el historial.
