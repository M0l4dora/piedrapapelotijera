# Manual de Programador — Piedra, Papel o Tijera (v1.0.0)

**Lenguaje:** C++11 · **Compilador:** g++ (MSYS2/UCRT64) · **Año:** 2026
**Alumno:** Julian Fricker · **Profesor:** Yamil Ganduglia

## 1. Estructura del proyecto

```
piedrapapelotijera/
├── .gitattributes
├── .gitignore
├── LICENSE
├── README.md
├── CHANGELOG.md
├── src/main.cpp                 Programa principal
├── src/piedrapapelotijera.exe   Ejecutable compilado (no se versiona)
├── data/historial_partidas.txt  Persistencia (generado en ejecución)
├── docs/  (informe APA v7 + manuales)
└── capturas/  (evidencias PNG)
```

## 2. Compilar

Desde la raíz del repositorio, en PowerShell:

```powershell
g++ -std=c++11 src/main.cpp -o src/piedrapapelotijera.exe
```

Si la PC no tiene g++, se puede usar OnlineGDB (https://www.onlinegdb.com), pegar
`src/main.cpp`, compilar y ejecutar.

## 3. Ejecutar

```powershell
.\src\piedrapapelotijera.exe
```

Ejecutar desde la raíz del repositorio; también funciona ejecutándolo desde `src/`.
La ruta de persistencia se resuelve automáticamente a `data/historial_partidas.txt`
(creando `data/` si hiciera falta).

## 4. Diseño del código

### struct Partida
```cpp
struct Partida {
    int idPartida;
    string jugador;
    string eleccionJugador;
    string eleccionIA;
    string resultado;
};
```
Agrupa datos heterogéneos en una sola entidad; se pasa por `const Partida&`.

### Funciones
- `int main()`: `srand(time(0))`, menú `do…while`, despacho 1/2/3.
- `void jugarPartida(int& contadorID)`: crea `Partida`, `cin.ignore()` +
  `getline`, lee jugada, `opcIA = (rand() % 3) + 1`, evalúa reglas, llama
  `guardarEnDisco`.
- `void guardarEnDisco(const Partida& p)`: `ofstream archivo(rutaHistorial(), ios::app)`,
  verifica `is_open()`, escribe CSV + `endl`, `close()`.
- `void leerHistorialDisco()`: `ifstream`, lectura secuencial con
  `getline(..., ',')` encadenado + `getline(..., resultado)`, cuenta total.

### Ruta del archivo
```cpp
const string kNombreArchivoHistorial = "historial_partidas.txt";
// rutaHistorial() resuelve data/ relativo al directorio de trabajo,
// o ../data/ si se ejecuta el .exe desde dentro de src/, creando data/ si falta.
```

## 5. Persistencia

- Librería `<fstream>`.
- **Escritura:** `ofstream`, modo `ios::app` (agrega al final, no trunca).
- **Lectura:** `ifstream`.
- **Formato:** CSV `idPartida,jugador,eleccionJugador,eleccionIA,resultado`.
- Sin `ios::app`, `ofstream` trunca el archivo en cada apertura.

## 6. Búfer de entrada

`cin >> opcion` / `cin >> opcJugador` dejan un `\n` pendiente. `cin.ignore()`
(descarta un carácter) se invoca antes de `getline(cin, p.jugador)` para que no
consuma ese salto de línea vacío.

## 7. Concurrencia / notas

- `contadorID` vive en RAM; se reinicia a 1 en cada ejecución (no se relee del
  archivo). Los registros persistidos no se borran.
- `rand()`/`srand(time(0))` para la elección de la IA (no criptográfico).
- La ruta de persistencia se resuelve a `data/` del repositorio (ver `rutaHistorial()`), funciona desde la raíz o desde `src/`.

## 8. Extender (P.I.A.)

Agregar campos a `struct Partida`, mantener el orden CSV consistente en
`guardarEnDisco` y en `leerHistorialDisco`, recompilar con `-std=c++11`.
