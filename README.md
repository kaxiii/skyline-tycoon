# ✈️ Skyline Tycoon

**Construye tu aerolínea. Conecta el mundo.**

![Versión](https://img.shields.io/badge/versión-V29-168b91) ![Plataforma](https://img.shields.io/badge/plataforma-Web-2563eb) ![Estado](https://img.shields.io/badge/estado-en_desarrollo-orange)

Skyline Tycoon es un juego de estrategia y gestión de aerolíneas en tiempo real. Construye una red de conexiones sobre un planeta interactivo, administra tu flota, transporta pasajeros y equilibra los ingresos con los costes de explotación.

El juego funciona en un único archivo HTML, sin servidor ni instalación de dependencias. La versión actual es **V29**.

## Índice

- [Cómo jugar](#cómo-jugar)
- [Modos de juego](#modos-de-juego)
- [Guía de inicio](#guía-de-inicio)
- [Controles](#controles)
- [Aeropuertos](#aeropuertos)
- [Flota](#flota)
- [Pasajeros y economía](#pasajeros-y-economía)
- [Informes y partidas](#informes-y-partidas)
- [Tecnología](#tecnología)
- [Hoja de ruta](#hoja-de-ruta)

## Cómo jugar

1. Descarga [`skyline_tycoon_v29.html`](./skyline_tycoon_v29.html) desde el repositorio.
2. Abre el archivo en un navegador moderno, preferiblemente con WebGL y Web Workers habilitados.
3. Selecciona un modo de juego y comienza a construir tu red.

No se necesita conexión a Internet para jugar. Para publicar el juego en GitHub Pages, coloca una copia del HTML con el nombre `index.html` en la raíz de la rama que quieras publicar y configura **Settings → Pages → Deploy from a branch**. No se presupone que exista ya una página pública.

## Modos de juego

| Característica | Clásico | Sandbox | Tierra |
|---|---|---|---|
| Mapa | Procedural | Procedural | Geografía real |
| Ciudades | Ficticias | Ficticias | Aeropuertos reales |
| Capital inicial | $100.000 | Sin restricción de gasto | $100.000 |
| Economía y demanda | Activas | Activas | Activas |
| Guardado JSON | Sí | Sí | Sí |

**Clásico:** desarrolla una aerolínea rentable desde tres ciudades iniciales.

**Sandbox:** experimenta sin restricciones de capital. Los gastos e ingresos siguen contabilizándose, lo que permite evaluar redes y probar el rendimiento.

**Tierra:** juega sobre la geografía real del planeta. La V29 incorpora 170 ubicaciones aeroportuarias con nombre, código IATA y coordenadas aproximadas. Las nuevas ciudades se eligen entre ubicaciones disponibles respetando la separación mínima de 120 unidades. No todas las ubicaciones pueden coexistir debido a esa restricción.

## Guía de inicio

1. Conecta dos ciudades arrastrando desde una hasta la otra. La ruta incluye automáticamente un avión de nivel 1.
2. Conecta la tercera ciudad para ampliar los destinos accesibles y generar pasajeros en tránsito.
3. Consulta los paneles de ciudad y ruta para identificar saturación, ocupación y rentabilidad.
4. Añade aviones o mejora los existentes cuando la demanda lo justifique.
5. Amplía la capacidad de los aeropuertos antes de que las penalizaciones reduzcan los ingresos.
6. Compra nuevas ciudades por $5.000 y conecta la red progresivamente.
7. Revisa el balance financiero cada mes y guarda la partida antes de salir.

> Consejo: una red grande no garantiza beneficios. Las rutas con aviones vacíos siguen consumiendo combustible y pagando mantenimiento. Reserva capital para los gastos recurrentes.

## Controles

| Acción | Control |
|---|---|
| Girar el planeta | Arrastrar el fondo con el ratón o WASD |
| Acercar o alejar | Rueda del ratón |
| Crear ruta | Arrastrar entre dos ciudades |
| Consultar ciudad, ruta o avión | Clic sobre el elemento |
| Seguir avión | Seleccionar el avión |
| Pausar o continuar | Espacio |
| Velocidad | Teclas 1, 2 y 4 o barra superior |
| Cerrar panel | Clic fuera, X o Escape |
| Menú de pausa | Escape sin panel abierto |

A velocidad ×1, un día de juego equivale aproximadamente a un segundo real si el rendimiento lo permite. Los meses duran 30 días de simulación.

## Aeropuertos

Las ciudades empiezan en nivel 1 con 64 plazas de espera. Cada mejora duplica la capacidad; no existe un límite fijo de conexiones por ciudad.

| Nivel | Capacidad | Coste de alcanzar el nivel desde el anterior |
|---:|---:|---:|
| 1 | 64 | — |
| 2 | 128 | $100 |
| 3 | 256 | $200 |
| 4 | 512 | $400 |
| 5 | 1.024 | $800 |
| 6 | 2.048 | $1.600 |
| 7 | 4.096 | $3.200 |
| 8 | 8.192 | $6.400 |
| 9 | 16.384 | $12.800 |
| 10 | 32.768 | $25.600 |

Coste acumulado de las mejoras: **$51.100**. La capacidad limita la admisión de nuevos pasajeros locales, pero los pasajeros en tránsito pueden provocar una ocupación superior al 100 %.

## Flota

| Nivel | Plazas | Motores | Velocidad (unidades/día) | Precio | Mantenimiento/mes | Combustible/unidad |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 50 | 1 | 30 | $8.000 | $300 | $0,20 |
| 2 | 100 | 2 | 45 | $20.000 | $700 | $0,35 |
| 3 | 200 | 2 | 60 | $45.000 | $1.500 | $0,60 |
| 4 | 400 | 4 | 70 | $100.000 | $3.200 | $1,10 |
| 5 | 800 | 4 | 80 | $220.000 | $6.800 | $2,00 |

Los aviones se mejoran pagando la diferencia de precio entre niveles. La venta recupera el 70 % del valor del modelo y se completa al aterrizar si está en vuelo. Al vender el último avión de una ruta, se elimina la conexión.

El catálogo de aeronaves permite consultar las unidades de cada modelo y sus características. El coste de combustible por pasajero a plena ocupación, por cada 1.000 unidades de distancia, es respectivamente $4, $3,50, $3, $2,75 y $2,50. La eficiencia real depende de la ocupación.

## Pasajeros y economía

La demanda depende de los destinos accesibles mediante la red activa. Se consideran itinerarios de hasta cuatro trayectos, con prioridad de embarque para pasajeros en tránsito. La generación reparte proporcionalmente las plazas disponibles entre las solicitudes simultáneas.

| Trayectos hasta el destino | Demanda base por día y destino |
|---:|---:|
| 1 | 1,20 |
| 2 | 0,72 |
| 3 | 0,36 |
| 4 | 0,12 |

### Fórmulas económicas

- Construcción de ruta: `floor(distancia × 3)` más $8.000 del avión inicial.
- Tarifa por pasajero y trayecto: `5 + 0,025 × distancia`.
- Combustible por vuelo: `distancia × consumo del modelo`.
- Beneficio operativo: ingresos netos menos combustible y mantenimiento.
- El tiempo de escala base es de 0,5 días.

Las distancias son unidades internas del juego, no kilómetros reales.

### Penalizaciones por saturación

Se aplica una reducción sobre los ingresos del vuelo según la ocupación del aeropuerto de llegada antes del desembarque:

| Ocupación | Penalización |
|---|---:|
| Hasta 100 % | 0 % |
| Más de 100 % hasta 150 % | 10 % |
| Más de 150 % hasta 200 % | 25 % |
| Más de 200 % | 50 % |

El combustible y el mantenimiento no se reducen. En Clásico y Tierra se permiten saldos negativos por gastos operativos, pero las compras requieren capital suficiente.

## Informes y partidas

- **Balance financiero:** comparativa del mes actual y anterior, gráfico de los últimos 12 meses y rentabilidad por ruta.
- **Capital:** pulsa sobre el saldo para consultar su evolución histórica.
- **Registro de eventos:** exportación TXT con vuelos, ingresos, gastos, saturación, pasajeros rechazados y cierres mensuales.
- **Paneles:** estadísticas de aeropuertos, ocupación por dirección, flota, tiempos de espera y avisos de saturación o déficit.

### Guardar y cargar

Pulsa Escape sin panel abierto para acceder al menú de pausa. Selecciona guardar partida y autoriza el acceso a la carpeta si el navegador lo permite. El juego crea o utiliza `saves/` y guarda un archivo JSON con fecha y hora. Si no puede acceder a la carpeta, descarga el JSON para que puedas moverlo manualmente.

Puedes cargar una partida desde el menú principal o el menú de pausa. Conserva copias de seguridad antes de cambiar de versión; la compatibilidad futura no está garantizada.

## Tecnología

- HTML, CSS y JavaScript en un único archivo.
- Globo interactivo con trayectorias de círculo máximo.
- WebGL para terreno y aviones, con alternativas de renderizado cuando no está disponible.
- Web Workers para generar el atlas procedural y calcular la demanda de pasajeros; el movimiento, embarque y economía siguen en el hilo principal.
- Atlas de terreno de 4096 × 2048 y caché de trayectorias.
- Actualización periódica de paneles cada 250 ms.
- Logotipo y miniaturas vectoriales SVG.
- Cartografía de Tierra basada en [Natural Earth](https://www.naturalearthdata.com/), escala 1:110 millones, de dominio público.

Las coordenadas aeroportuarias de la V29 son aproximadas y proceden de un catálogo inicial integrado, no de una base aeronáutica certificada. La cartografía simplificada puede omitir pequeñas islas.

## Hoja de ruta

Propuestas pendientes de implementación o validación:

- [ ] Pruebas de rendimiento con redes grandes y medición de FPS.
- [ ] Pruebas de guardado y carga entre modos y versiones.
- [ ] Itinerarios optimizados por tiempo, frecuencia y saturación.
- [ ] Prioridad progresiva a pasajeros con mayor espera.
- [ ] Recomendaciones de nuevas rutas según demanda acumulada.
- [ ] Conciliación mensual de pasajeros y capital.
- [ ] Ampliación y verificación del catálogo aeroportuario real.
- [ ] Población y demanda diferenciadas por ciudad.
- [ ] Evaluación de distribución en Android y Steam.

## Estado del proyecto

Prototipo web en desarrollo activo. Los parámetros económicos pueden cambiar en futuras versiones. No se han publicado aquí resultados de pruebas de rendimiento ni garantías de compatibilidad con todos los navegadores.

Para informar de errores, utiliza Issues del repositorio si están habilitadas e incluye la versión, navegador, pasos para reproducir el problema y, cuando sea útil, el registro TXT o una partida JSON sin información que prefieras mantener privada.

## Licencia

La licencia del código del juego está pendiente de definición por el titular del proyecto. La cartografía Natural Earth es de dominio público; esto no implica que el código del juego tenga la misma licencia.
