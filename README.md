# Fabian-EEL-Coleccion

Efectos DSP para RootlessJamesDSP ⌇ ꜱᴜʙ-ʙᴀꜱꜱ ☍ ᴇǫ ᴍ/ꜱ ☍ ᴀʀᴍᴏ́ɴɪᴄᴏꜱ ☍ ʙᴀᴊᴏ ᴄᴘᴜ ☍ ᴀɴᴅʀᴏɪᴅ ⏦


> ∿ Colección en crecimiento de efectos DSP en **EEL** para **RootlessJamesDSP** en Android ⏦  
> Diseñados con arquitecturas optimizadas para lograr control de subgraves, apertura paralela, color armónico y estabilidad continua en dispositivos móviles.

---

## ❖ Catálogo de FX

### ▸ 1. FGS SubPulse Balance

#### ◈ Funcionamiento interno
Divide las bajas frecuencias en tres bandas independientes (**Sub**, **Thump** y **Punch**) mediante análisis en cuadratura (**Transformada de Hilbert IIR** + filtros pasabanda I/Q). Un seguidor tonal con decimación 3x rastrea la frecuencia y envolvente de cada banda para reconstruir el pulso grave con precisión y bajo consumo de CPU. Posteriormente, puede enviar la señal a una etapa de saturación armónica asimétrica filtrada y finaliza con un limitador suave (*soft-limiter*) para evitar recortes digitales.

#### ◈ Perillas y controles (`Sliders`)
* **`Sub 10-36Hz (dB)`**: Nivel de la banda subgrave más profunda (sensación física y peso extremo).
* **`Thump 36-72Hz (dB)`**: Nivel del cuerpo principal del grave y la pegada redonda del bombo/bajo.
* **`Punch 72-114Hz (dB)`**: Nivel del golpe medio-bajo y la definición rítmica.
* **`Subs Master (dB)`**: Ganancia general que controla en conjunto las tres bandas reconstruidas.
* **`Attack Punch (%)`**: Realza los transitorios iniciales para que el inicio de cada golpe tenga más impacto y velocidad.
* **`Decay (ms)`**: Controla el tiempo de caída o "cola" del grave (valores cortos = grave seco y rápido; valores largos = grave sostenido y profundo).
* **`Harmonics Drive (%)`**: Cantidad de saturación armónica generada sobre los graves para que se perciban con más cuerpo incluso en audífonos o bocinas pequeñas.
* **`Color Sym Asym (%)`**: Balancea el carácter de la saturación entre simétrica (más limpia y densa) y asimétrica (armónicos pares más cálidos y orgánicos).
* **`Harmonics LPF (Hz)`**: Filtro pasa-bajos que recorta hasta qué frecuencia suben los armónicos generados, evitando que ensucien las voces o medios.
* **`Original Level (dB)`**: Volumen de la señal original sin procesar para mezclarla al gusto con los subgraves y armónicos añadidos.

#### ◈ Experiencia de escucha
* **En audífonos e IEMs:** Recupera la extensión subgrave que suele perderse en pistas comprimidas o audífonos ligeros sin volver el sonido "retumbón" ni opacar las voces. El *Attack Punch* hace que el kick se sienta firme y definido.
* **En bocinas y sistemas con subwoofer:** Permite afinar exactamente dónde falta peso o pegada según la acústica del cuarto, manteniendo los graves amarrados y controlados gracias al *Decay* y al limitador de salida.

---

### ▸ 2. FGS AirSculpt Parallel

#### ◈ Funcionamiento interno
Opera como un **ecualizador aditivo en paralelo** de tres rutas simultáneas (**Full Frequency**, **Focus** y **Clarity**) construidas con filtros de variable de estado con topología preservada (**SVF TPT**). En lugar de aplicar curvas de ecualización tradicionales en serie que pueden sonar agresivas o alterar la fase de forma brusca, suma copias filtradas y musicales sobre la señal directa. Incluye modos de procesamiento **Stereo**, **Dual Mono** y **Mid/Side**, además de un motor opcional de **sobremuestreo polifásico IIR 2x** (9.º orden elíptico) para mantener las frecuencias ultra-altas limpias y libres de *aliasing*.

#### ◈ Perillas y controles (`Sliders`)
* **`Channel Mode`**: Selecciona la topología de canales entre `Stereo` (controles enlazados), `Dual Mono` (L y R independientes) y `Mid/Side` (procesa el centro `Mid` con los controles A y los lados `Side` con los controles B).
* **`Full Frequency (FF)`**: Activa (`Active`) o silencia (`Mute - Wet Only`) la señal directa sin filtrar para escuchar únicamente lo que están aportando las bandas paralelas.
* **`Oversampling (Silk/Shimmer)`**: Activa el sobremuestreo `Auto 2x (Polyphase)` (en frecuencias de muestreo menores a 80 kHz) para suavizar la respuesta en agudos extremos, o `Off (1x)` para mínimo uso de batería/CPU.
* **`Focus Response (L / Mid)` y `(R / Side)`**: Elige el punto de enfoque medio-alto entre `Lift (~800 Hz)` (presencia y cuerpo en voces/instrumentos) y `Open (~3 kHz)` (apertura y proyección frontal).
* **`Focus Shape (L / Mid)` y `(R / Side)`**: Cambia la curva del filtro *Focus* entre `Tight` (acotado por arriba para centrarse en medios sin invadir los agudos) y `Diffuse` (más abierto y envolvente).
* **`Focus Gain (L / Mid)` y `(R / Side)`**: Cantidad de señal paralela *Focus* que se suma a la mezcla (`0` a `10`).
* **`Clarity Curve (L / Mid)` y `(R / Side)`**: Selecciona el carácter del brillo superior entre `Presence (~4.5k)`, `Sheen (~8.5k)`, `Shimmer (~18.5k)` y `Silk (~36k)`.
* **`Clarity Gain (L / Mid)` y `(R / Side)`**: Cantidad de señal paralela *Clarity* sumada (`0` a `10`).
* **`Output Trim (dB)`**: Atenuación o ganancia final de salida para compensar el aumento de volumen al sumar las rutas paralelas y evitar saturación.

#### ◈ Experiencia de escucha
* **En audífonos e IEMs:** Aporta una sensación de "aire", separación y espacio tridimensional sin fatiga auditiva ni sibilancias hirientes. Al usarlo en modo **Mid/Side**, puedes adelantar las voces en el centro (*Mid* con `Lift`/`Presence`) mientras abres el escenario estéreo a los lados (*Side* con `Sheen`/`Silk`).
* **En bocinas:** Quita la sensación de sonido "encajonado" o apagado, dando claridad en los detalles finos de platillos, cuerdas y reverberaciones con un brillo sedoso y natural.

---

> ⸬ *Se irán sumando más efectos EEL a esta colección con el tiempo.*

---

## ❖ Instalación en RootlessJamesDSP
1. Descarga o clona los archivos `.eel` desde este repositorio (`FGS SubPulse Balance.eel` y `FGS AirSculpt Parallel.eel`).
2. Colócalos en la carpeta de scripts EEL de **RootlessJamesDSP** en tu dispositivo.
3. Abre la app, actualiza o selecciona el efecto en la lista y ajusta los controles.

---

## ❖ Notas de uso y rendimiento
* Ambos efectos incluyen protecciones contra valores inválidos (`NaN` / `Inf`) para garantizar estabilidad en reproducción continua.
* Si utilizas `FGS AirSculpt Parallel` con el sobremuestreo 2x activo junto con otros procesos pesados y notas mayor consumo de CPU o batería, cambia `Oversampling` a `Off (1x)`.

---

## ❖ Aportes y sugerencias
Si pruebas los scripts, detectas algún detalle en tu equipo o tienes ideas para nuevos FX, abre un **Issue** o envía un **Pull Request**.
