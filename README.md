# Forza Dyno — Telemetría de potencia y torque en vivo
# Forza Dyno — Power and Torque Telemetry

Una herramienta casera para capturar la curva de potencia y torque de tu auto en **Forza Motorsport (2023)** en tiempo real, mientras juegas, y verla desde cualquier navegador en tu red local (PC o celular).

Nació de una necesidad puntual: Forza Motorsport removió la gráfica de dyno que sí existía en juegos anteriores de la serie (Forza Motorsport 7, Forza Horizon). Esta herramienta reconstruye esa información a partir de la telemetría UDP que el juego sigue transmitiendo, aunque ya no la muestre en pantalla.

## Qué hace

- Escucha el flujo de telemetría UDP que Forza Motorsport transmite mientras juegas.
- Detecta automáticamente el auto que estás usando (nombre, cilindros, tracción, si tiene turbo/compresor o es atmosférico) usando una base de datos de la comunidad.
- Construye la curva de potencia (HP/kW) y torque (lb-ft/Nm) contra RPM, tomando siempre el valor más alto observado en cada rango de RPM — no un promedio, sino la envolvente real del motor.
- Filtra automáticamente datos poco confiables: solo cuenta muestras con el acelerador a fondo, potencia positiva, y el embrague completamente suelto o completamente pisado (para evitar contaminar la curva con transiciones de cambio de marcha).
- Limpia valores atípicos (caídas bruscas puntuales) antes de guardar, sin promediar de más los puntos vecinos que sí eran correctos.
- Se ve como un dashboard web: columna de detalles del auto a la izquierda, gráfica interactiva a la derecha, controles de guardar/reiniciar/detener.
- Funciona desde el navegador de tu PC o de tu celular (misma red WiFi), incluyendo un código QR para conectarte rápido desde el teléfono.
- Guarda los resultados (CSV + imagen) organizados automáticamente por auto y por configuración de motor (cilindros + aspiración + PI), para no perder corridas anteriores de builds distintos del mismo auto.

## Qué NO hace (todavía)

- No optimiza relaciones de transmisión por ti — genera la curva, pero el análisis de qué relación de marcha te conviene según esa curva es manual (ver sección de visión original, abajo).
- No corrige el motivo original por el que Forza quitó la gráfica del juego: esto es una reconstrucción externa, no una integración oficial.
- No tiene autenticación ni protección — cualquiera en tu misma red WiFi puede acceder al dashboard mientras el servidor está corriendo. Pensado para uso personal en una red doméstica, no para exponerse a internet.
- No soporta Forza Horizon (versiones anteriores de la serie) sin ajustes al formato del paquete UDP, que es ligeramente distinto entre juegos.

## Cómo funciona (arquitectura)

```
Forza Motorsport (PC/Xbox)
        │  UDP, puerto 8000
        ▼
main.py (FastAPI + Python)
        │  procesa: bins de RPM, filtro de embrague,
        │  detección de auto, limpieza de outliers
        │
        │  WebSocket
        ▼
Navegador (PC o celular)
        │  Plotly.js dibuja la curva en vivo
        ▼
   Tú, viendo la gráfica
```

El servidor corre en tu propia PC — no depende de ningún servicio externo ni de internet. "Cada quien su propio servidor": cuando tú corres `python main.py`, tu PC se convierte temporalmente en el servidor de tu propia sesión, accesible solo dentro de tu red local mientras el programa esté corriendo.

## Requisitos

- Python 3.10+
- Forza Motorsport (2023), con **Data Out** activado en Configuración → Jugabilidad y HUD → Telemetría de carreras UDP, formato **"Car Dash"**, apuntando a la IP de la PC donde corres este proyecto, puerto **8000**.
- Dependencias: `pip install fastapi uvicorn pandas`

## Cómo correrlo

```bash
python main.py
```

Se abre automáticamente tu navegador en `http://127.0.0.1:8000`. Desde tu celular, conectado a la misma red WiFi, escanea el QR que aparece ahí o entra directo a `http://<IP-de-tu-PC>:8000/dashboard`.

## Estructura del proyecto

```
main.py              # servidor FastAPI: captura UDP + WebSocket + rutas HTTP
car_lookup.py         # busca nombre/aspiración del auto por CarOrdinal
DB/
  Forza_Motorsport_cars.csv   # base de datos de la comunidad (auto ↔ CarOrdinal)
static/
  index.html          # estructura del dashboard
  style.css           # paleta de colores y layout de dos columnas
  app.js              # lógica del frontend: WebSocket, gráfica, botones
resultados/           # se crea automáticamente al guardar (no viene en el repo)
  <Nombre del auto>/
    <Ncil>_<Aspiración>_<Boosted o N/A>_PI<valor>/
      dyno_result.csv
      dyno_result.png
```

## Sugerencias de desarrollo, si a alguien le interesa continuarlo

Este proyecto se construyó como ejercicio de aprendizaje (Python, arquitecturas cliente-servidor, WebSockets, concurrencia) más que como producto pulido. Si alguien quiere retomarlo, estas son las líneas de trabajo más obvias:

- **Persistencia real de captura**: ahora mismo el estado vive en memoria del servidor y se pierde si lo reinicias. Una base de datos ligera (SQLite) permitiría comparar corridas históricas del mismo auto sin depender solo de los CSV sueltos.
- **Multi-sesión**: el estado actual es global (un solo auto a la vez, compartido entre todos los clientes conectados). Si quieres que dos personas capturen autos distintos simultáneamente desde el mismo servidor, hay que aislar el estado por sesión/cliente.
- **Manejo de errores de red más robusto**: la reconexión de WebSocket que se implementó es básica (reintento fijo cada 1.5s). Un backoff exponencial y un indicador visual de "desconectado" en la UI mejorarían la experiencia en redes inestables.
- **Exportar a formatos de otras herramientas**: si existe un formato estándar de la comunidad para curvas de dyno de Forza, exportar directamente a ese formato facilitaría comparar con otras herramientas ya existentes.
- **Autenticación básica**: aunque sea solo una contraseña simple, para poder exponer el servidor más allá de una red doméstica sin preocupaciones.
- **Empacar como ejecutable** (PyInstaller): el código ya tiene la función `get_resource_path()` preparada para esto, pero no se llegó a completar el empaquetado final ni las pruebas en una máquina sin Python instalado.
- **Detección de sector/vuelta**: el paquete UDP de Forza ya incluye datos de posición (`PositionX/Y/Z`), tiempo de vuelta actual y mejor tiempo — suficiente para construir mapas de trazado y comparación de sectores, no solo la curva de potencia.

## Lo que originalmente quería construir (y por qué no se concretó)

La visión inicial no era solo una curva de dyno — era un **dashboard con cuatro secciones**, pensado como una suite de análisis de setup más completa:

1. **Curva de potencia (dyno)** — lo único que se llegó a construir y pulir, documentado en este repositorio.
2. **Marcado de sectores** — usando los datos de posición y tiempo que el juego ya transmite, dividir una pista en sectores y comparar tiempos entre vueltas o entre sesiones, similar a lo que hacen las apps de telemetría de sim racing más establecidas.
3. **Ajuste de geometría y balance de transferencia de masa** — usar los datos de slip ratio, ángulo de deslizamiento, y suspensión (todos disponibles en el paquete UDP) para sugerir ajustes de cámber, toe, y reparto de frenado/aceleración según cómo se comporta cada llanta bajo carga.
4. **Optimización de cambios de marcha** — cerrar el círculo: usar la curva de potencia de la sección 1 junto con las relaciones de marcha configurables en el juego, para sugerir qué tan largas o cortas conviene dejar las marchas según el uso (circuito con curvas vs. velocidad máxima en recta).

La razón principal por la que no se llegó más lejos no fue técnica — el formato de telemetría de Forza ya expone prácticamente todos los datos necesarios para las cuatro secciones. Fue de **interés y comunidad**: Forza Motorsport (2023) tiene una base de jugadores activos considerablemente más pequeña que en sus mejores momentos, y construir las secciones 2-4 hubiera requerido muchas más horas de prueba en pista de las que tenía sentido invertir para un proyecto sin más gente interesada en usarlo o darle mantenimiento.

Si alguien retoma este repositorio con más tiempo o más interés de comunidad detrás, la sección 1 (esta, ya construida) sirve como plantilla directa de arquitectura para las otras tres — el patrón de "escuchar UDP → procesar en Python → transmitir por WebSocket → dibujar en el navegador" se repite igual, solo cambian qué campos del paquete se usan y qué se calcula con ellos.

## Créditos

- Formato de telemetría UDP de Forza Motorsport documentado por la [comunidad (varios proyectos de ingeniería inversa en GitHub y foros)](https://support.forza.net/hc/en-us/articles/21742934024211-Forza-Motorsport-Data-Out-Documentation).
- Base de datos de autos (`CarOrdinal` → nombre/specs) recopilada por [ManteoMax](https://www.manteomax.com/)
