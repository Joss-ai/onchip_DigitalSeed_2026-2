# Actividad 2 — Métricas finales, configuraciones de área y diseño de un FIFO

**Grupo:** OnChip Circuit and Systems Research Group — Universidad Industrial de Santander
**Presentación base:** *Digital flow* (Jose Félix Algarín Cotes)
**Herramientas:** IIC-OSIC-TOOLS · Icarus Verilog · GTKWave · LibreLane (Yosys, ABC, OpenROAD, Magic, KLayout, Netgen) · PDK SkyWater **sky130A**

---

## Índice
1. [Lo que teníamos hasta ahora: el flujo digital](#1-lo-que-teníamos-hasta-ahora-el-flujo-digital)
2. [Métricas finales](#2-métricas-finales)
3. [Más configuraciones: densidad de placement y core area](#3-más-configuraciones-densidad-de-placement-y-core-area)
4. [El FIFO](#4-el-fifo)
5. [Descripción en Verilog](#5-descripción-en-verilog)
6. [Testbench y simulación](#6-testbench-y-simulación)
7. [Flujo físico con LibreLane](#7-flujo-físico-con-librelane)
8. [Error de utilización y cómo se corrigió](#8-error-de-utilización-y-cómo-se-corrigió)
9. [OpenROAD y KLayout: para qué sirve cada uno](#9-openroad-y-klayout-para-qué-sirve-cada-uno)
10. [Figura de mérito (FOM)](#10-figura-de-mérito-fom)
11. [Conclusiones](#11-conclusiones)

---

## 1. Lo que teníamos hasta ahora: el flujo digital

El flujo digital va desde la especificación hasta el *sign-off*. Después de describir el hardware se verifica la función; después de la síntesis se verifican la función y el timing, y después del layout se hacen las verificaciones físicas, eléctricas y de timing.

![Flujo digital](figs/01_flujo_digital.png)

*Figura 1. Etapas del flujo digital. Fuente: presentación "Digital flow" (OnChip).*

En la actividad anterior se llevó el `Encoder` por este flujo con un `config.json` sencillo. En la presentación se usó con `CLOCK_PERIOD: 1` (1 ns = 1 GHz):

![config.json del Encoder](figs/02_config_encoder.png)

*Figura 2. Configuración del Encoder con periodo de reloj de 1 ns.*

![Layout del Encoder](figs/03_layout_encoder.png)

*Figura 3. Layout del Encoder en un die de 50 × 50 µm.*

---

## 2. Métricas finales

Al terminar el flujo, LibreLane deja todas las métricas del diseño en:

```
runs/RUN_X/final/metrics.json
runs/RUN_X/final/metrics.csv
```

![metrics.json](figs/04_metrics_json.png)

*Figura 4. Archivo `metrics.json` de una corrida.*

Ahí están, entre otras: errores de lint, número de instancias y su área (`design__instance__count`, `design__instance__area`), potencia (`power__internal__total`, `power__switching__total`, `power__leakage__total`, `power__total`) y timing (`timing__setup__ws`, `timing__hold__ws`, `...__tns`, `...__wns`).

![Potencia y timing](figs/05_metrics_potencia_timing.png)

*Figura 5. Métricas de potencia y timing del Encoder con `CLOCK_PERIOD = 1`.*

Con un reloj de 1 ns el *slack* sale **negativo** (por ejemplo, setup WS ≈ −0.19 ns y hold WS ≈ −0.125 ns): el diseño **no** cumple el timing a 1 GHz. Un slack positivo significa que el diseño cumple y sobra margen; uno negativo, que no alcanza.

---

## 3. Más configuraciones: densidad de placement y core area

### `PL_TARGET_DENSITY_PCT`

Le dice al *placer* qué porcentaje del core puede ocupar con celdas. Con `80` las celdas quedan más juntas y el 20 % restante queda libre para que el router trace los cables sin congestión.

![Placement density](figs/06_placement_density.png)

*Figura 6. Encoder con `PL_TARGET_DENSITY_PCT: 80`.*

### `CORE_AREA`

Además del `DIE_AREA` (todo el chip), se puede definir el `CORE_AREA`: la zona interna donde se colocan las celdas lógicas. Con `"CORE_AREA": "0 0 30 30"` las celdas del Encoder quedan dentro de un core de 30 × 30 µm.

![Core area](figs/07_core_area.png)

*Figura 7. Encoder con `CORE_AREA` de 30 × 30 µm dentro de un die de 50 × 50 µm.*

---

## 4. El FIFO

Un **FIFO** (*First In, First Out*) es una memoria tipo "cola", como una fila de personas: el primero que entra es el primero que sale. Sirve para conectar dos partes de un sistema que trabajan a velocidades distintas (una que escribe rápido y otra que lee más lento), como un "colchón" temporal.

![Interfaz del FIFO](figs/08_fifo_interfaz.png)

*Figura 8. Interfaz del FIFO y figura de mérito a calcular. Width = 8, Depth = 16. Fuente: presentación "Digital flow" (OnChip).*

**Señales**

| Señal | Dirección | Función |
|---|---|---|
| `clk` | entrada | Reloj |
| `rstn` | entrada | Reset activo en bajo |
| `wr_en` | entrada | Pide escribir un dato |
| `din[7:0]` | entrada | Dato a escribir |
| `rd_en` | entrada | Pide leer un dato |
| `dout[7:0]` | salida | Dato leído |
| `full` | salida | El FIFO está lleno |
| `empty` | salida | El FIFO está vacío |

Con **Width = 8** y **Depth = 16**, cada dato mide 8 bits y caben 16 datos.

**Mecanismo interno: buffer circular con dos punteros**

- Memoria `mem[0:15]`: 16 posiciones de 8 bits.
- `wr_ptr`: apunta a la próxima posición libre para escribir.
- `rd_ptr`: apunta a la próxima posición que se va a leer.

1. **Escritura** (`wr_en = 1` y no lleno): `din` se guarda en `mem[wr_ptr]` y `wr_ptr` avanza.
2. **Lectura** (`rd_en = 1` y no vacío): `mem[rd_ptr]` sale por `dout` y `rd_ptr` avanza.
3. Los punteros son **circulares**: al pasar de 15 vuelven a 0.
4. **`empty`**: cuando `rd_ptr == wr_ptr` (no queda nada por leer).
5. **`full`**: si solo se comparara `wr_ptr == rd_ptr` no se podría distinguir lleno de vacío. La solución clásica es usar punteros de **5 bits** (uno más de los 4 necesarios para 16 posiciones). Si los 4 bits bajos coinciden pero el bit extra (MSB) es distinto, el puntero de escritura le dio una vuelta completa al buffer y alcanzó al de lectura por detrás → **lleno**.

---

## 5. Descripción en Verilog

Estructura de carpetas:

```bash
cd /foss/designs
mkdir FIFOv1
cd FIFOv1
mkdir RTL
mkdir GDS
```

`RTL/FIFO.v`:

```verilog
module FIFO(
    inout vdd,
    inout vss,
    input clk,
    input rstn,
    input wr_en,
    input [7:0] din,
    input rd_en,
    output reg [7:0] dout,
    output full,
    output empty
);
    // Memoria interna: 16 posiciones de 8 bits
    reg [7:0] mem [0:15];

    // Punteros de 5 bits (4 para direccionar + 1 extra para detectar full)
    reg [4:0] wr_ptr, rd_ptr;

    // --- Lógica de escritura ---
    always @(posedge clk or negedge rstn) begin
        if (!rstn) begin
            wr_ptr <= 0;
        end else if (wr_en && !full) begin
            mem[wr_ptr[3:0]] <= din;
            wr_ptr <= wr_ptr + 1;
        end
    end

    // --- Lógica de lectura ---
    always @(posedge clk or negedge rstn) begin
        if (!rstn) begin
            rd_ptr <= 0;
        end else if (rd_en && !empty) begin
            dout <= mem[rd_ptr[3:0]];
            rd_ptr <= rd_ptr + 1;
        end
    end

    // --- Banderas full / empty ---
    assign empty = (wr_ptr == rd_ptr);
    assign full  = (wr_ptr[3:0] == rd_ptr[3:0]) && (wr_ptr[4] != rd_ptr[4]);

endmodule
```

- `always @(posedge clk or negedge rstn)`: se ejecuta en el flanco de subida del reloj o cuando `rstn` baja (reset asíncrono).
- `mem[wr_ptr[3:0]]`: solo se usan los 4 bits bajos para direccionar; el bit 4 sirve únicamente para `full`.

---

## 6. Testbench y simulación

`RTL/FIFO_TB.v`:

```verilog
`timescale 1ns/1ps

module FIFO_tb;
    reg clk_tb;
    reg rstn_tb;
    reg wr_en_tb;
    reg [7:0] din_tb;
    reg rd_en_tb;
    wire [7:0] dout_tb;
    wire full_tb;
    wire empty_tb;

    // Instancia del FIFO
    FIFO uut (
        .clk(clk_tb), .rstn(rstn_tb),
        .wr_en(wr_en_tb), .din(din_tb),
        .rd_en(rd_en_tb), .dout(dout_tb),
        .full(full_tb), .empty(empty_tb)
    );

    // Reloj de 10 ns
    initial clk_tb = 0;
    always #5 clk_tb = ~clk_tb;

    integer i;

    initial begin
        $dumpfile("Waveforms.vcd");
        $dumpvars(0, FIFO_tb);

        // Reset inicial
        rstn_tb = 0; wr_en_tb = 0; rd_en_tb = 0; din_tb = 0;
        #12 rstn_tb = 1;

        // Escribir 16 datos (llenar el FIFO)
        for (i = 0; i < 16; i = i + 1) begin
            @(posedge clk_tb);
            wr_en_tb = 1;
            din_tb = i;
        end
        @(posedge clk_tb);
        wr_en_tb = 0;

        // Intento de escritura estando lleno (debe ignorarse)
        @(posedge clk_tb);
        wr_en_tb = 1; din_tb = 8'hFF;
        @(posedge clk_tb);
        wr_en_tb = 0;

        // Leer los 16 datos
        for (i = 0; i < 16; i = i + 1) begin
            @(posedge clk_tb);
            rd_en_tb = 1;
        end
        @(posedge clk_tb);
        rd_en_tb = 0;

        // Escritura y lectura simultánea
        @(posedge clk_tb);
        wr_en_tb = 1; din_tb = 8'hAA;
        @(posedge clk_tb);
        rd_en_tb = 1;

        #20 $finish;
    end

    // Monitor
    initial begin
        $monitor("Time: %0t | wr_en:%b din:%h | rd_en:%b dout:%h | full:%b empty:%b",
                 $time, wr_en_tb, din_tb, rd_en_tb, dout_tb, full_tb, empty_tb);
    end
endmodule
```

```bash
cd /foss/designs/FIFOv1/RTL
iverilog FIFO.v FIFO_TB.v
./a.out
```

> Con `timescale 1ns/1ps`, el `Time` del monitor está en picosegundos: `15000` = 15 ns.

### Resultados

**Reset y estado inicial**
```
Time: 0 | wr_en:0 din:00 | rd_en:0 dout:xx | full:0 empty:1
```
Al inicio el FIFO está vacío (`empty = 1`) y no lleno (`full = 0`).

**Llenado (16 escrituras)**
```
Time: 15000  | wr_en:1 din:00 | rd_en:0 dout:xx | full:0 empty:0
Time: 25000  | wr_en:1 din:01 | rd_en:0 dout:xx | full:0 empty:0
...
Time: 155000 | wr_en:1 din:0e | rd_en:0 dout:xx | full:0 empty:0
Time: 165000 | wr_en:1 din:0f | rd_en:0 dout:xx | full:1 empty:0
Time: 175000 | wr_en:0 din:0f | rd_en:0 dout:xx | full:1 empty:0
```
Se escribieron los 16 valores (`00` a `0f`) en orden y `full` se activa justo con la última escritura. En 175000 se apaga `wr_en`.

**Escritura estando lleno**
```
Time: 185000 | wr_en:1 din:ff | rd_en:0 dout:xx | full:1 empty:0
Time: 195000 | wr_en:0 din:ff | rd_en:0 dout:xx | full:1 empty:0
```
Se intentó escribir `0xFF` con el FIFO lleno. `full` sigue en 1 y la escritura se rechaza (`wr_en && !full`), así que los datos guardados no se sobrescriben.

**Lectura de los 16 datos**
```
Time: 205000 | wr_en:0 din:ff | rd_en:1 dout:00 | full:0 empty:0
Time: 215000 | wr_en:0 din:ff | rd_en:1 dout:01 | full:0 empty:0
...
Time: 355000 | wr_en:0 din:ff | rd_en:1 dout:0f | full:0 empty:1
Time: 365000 | wr_en:0 din:ff | rd_en:0 dout:0f | full:0 empty:1
```
Es la prueba más importante del comportamiento FIFO: los datos salen **en el mismo orden en que entraron** (`00, 01, … 0f`). Al leer el dato 16, `empty` vuelve a 1. En 365000 se apaga `rd_en`.

**Escritura y lectura simultáneas**
```
Time: 375000 | wr_en:1 din:aa | rd_en:0 dout:0f | full:0 empty:0
Time: 385000 | wr_en:1 din:aa | rd_en:1 dout:aa | full:0 empty:0
Time: 395000 | wr_en:1 din:aa | rd_en:1 dout:aa | full:0 empty:0
FIFO_TB.v:71: $finish called at 405000 (1ps)
```
Se escribe `0xAA` y en el ciclo siguiente, con lectura y escritura a la vez, `aa` sale por `dout`. Igual que en el Encoder, la salida registrada aparece un ciclo de reloj después del estímulo.

> Cada línea del monitor corresponde a un cambio real: uno programado en el testbench (como apagar `wr_en`/`rd_en`) o uno interno del circuito (como `dout` actualizándose un ciclo después).

**Buena práctica:** cambiar señales justo en el mismo instante que `@(posedge clk)` puede generar ambigüedad de orden entre el testbench y el diseño (*race condition* de simulación). Aquí dio resultados consistentes, pero es más seguro agregar un pequeño retraso:

```verilog
@(posedge clk_tb);
#1;              // pequeño desfase para evitar ambigüedad
wr_en_tb = 1;
```

### Formas de onda

```bash
iverilog FIFO.v FIFO_TB.v
./a.out
gtkwave Waveforms.vcd &     # el & deja la consola libre
```

---

## 7. Flujo físico con LibreLane

El `config.json` no contiene detalles de fabricación: es la "hoja de configuración" con la que se le indica a LibreLane cómo sintetizar y organizar físicamente el diseño.

`GDS/config.json` (primera versión):

```json
{
    "DESIGN_NAME": "FIFO",
    "VERILOG_FILES": "dir::../RTL/FIFO.v",
    "CLOCK_PORT": "clk",
    "CLOCK_PERIOD": 10,
    "FP_SIZING": "absolute",
    "DIE_AREA": "0 0 50 50",
    "CORE_AREA": "10 10 40 40",
    "PL_TARGET_DENSITY_PCT": 80,
    "VDD_NETS": ["vdd"],
    "GND_NETS": ["vss"]
}
```

| Clave | Significado |
|---|---|
| `DESIGN_NAME` | Nombre exacto del módulo principal (`module FIFO`) |
| `VERILOG_FILES` | Ruta relativa desde `GDS/` hasta `RTL/FIFO.v` |
| `CLOCK_PORT` / `CLOCK_PERIOD` | Puerto de reloj y periodo: 10 ns = 100 MHz |
| `FP_SIZING: absolute` | Las dimensiones del die y del core se dan en µm |
| `DIE_AREA` | Área total del chip: 50 × 50 µm |
| `CORE_AREA` | Zona donde van las celdas, con 10 µm de margen por lado (core de 30 × 30 µm centrado) |
| `PL_TARGET_DENSITY_PCT` | El placer ocupa como máximo el 80 % del core; el 20 % queda para el routing |
| `VDD_NETS` / `GND_NETS` | Nombres de los nodos de alimentación en el Verilog |

Comandos (todos en la carpeta `GDS/`):

| Paso | Comando |
|---|---|
| Activar PDK | `sak-pdk sky130A` |
| Síntesis lógica | `librelane --flow Classic config.json --to Checker.NetlistAssignStatements` |
| Revisar netlist sintetizada | `runs/RUN_.../final/nl/FIFO.nl.v` |
| Floorplan + PDN | `librelane --flow Classic config.json --from Checker.NetlistAssignStatements --to Odb.AddRoutingObstructions --last-run` |
| Ver floorplan | `librelane --last-run --flow OpenInOpenRoad config.json` |
| Placement | `librelane --flow Classic config.json --from Odb.AddRoutingObstructions --to OpenROAD.DetailedPlacement --last-run` |
| Routing | `librelane --flow Classic config.json --from OpenROAD.DetailedPlacement --to OpenROAD.DetailedRouting --last-run` |
| Revisar netlist post-layout | `runs/RUN_.../final/pnl/FIFO.pnl.v` |
| Ver routing | `librelane --last-run --flow OpenInOpenRoad config.json` |
| Verificaciones finales (DRC, LVS, antena) | `librelane --flow Classic config.json --from OpenROAD.DetailedRouting --last-run` |
| Ver GDS final | `librelane --last-run --flow OpenInKLayout config.json` |

---

## 8. Error de utilización y cómo se corrigió

Con el core de 30 × 30 µm el flujo falló en el placement:

```
[INFO GPL-0016] Core area: 800.768 um^2
[INFO GPL-0018] Movable instances area: 5505.764 um^2
[INFO GPL-0019] Utilization: 774.716 %
ERROR [GPL-0301] Utilization 774.716 % exceeds 100%.
```

La **utilización** es la fracción del core que ocupan las celdas:

$$
\text{Utilization} = \frac{\text{Área ocupada por las celdas}}{\text{Área disponible del core}} \times 100
$$

Las **307 compuertas** del FIFO necesitan ≈ 5505.8 µm², pero el core `"10 10 40 40"` solo ofrece ≈ 800.8 µm². Se intentaba meter **varias veces más** contenido del que cabe (OpenROAD reporta 774.7 %; la división directa de esas dos áreas da ≈ 688 %; en ambos casos supera de lejos el 100 %).

Con `PL_TARGET_DENSITY_PCT = 80`, el área mínima de core es:

$$
\text{Core}_{\min} = \frac{5505.764\ \mu m^2}{0.80} \approx 6882\ \mu m^2 \;\Rightarrow\; \sqrt{6882} \approx 83\ \mu m \text{ por lado}
$$

Para tener margen se usó:

```json
"DIE_AREA": "0 0 120 120",
"CORE_AREA": "10 10 110 110",
```

Un core de 100 × 100 µm (10 000 µm²) con 10 µm de margen a cada lado del die. Con esto el flujo terminó.

---

## 9. OpenROAD y KLayout: para qué sirve cada uno

### OpenROAD

Ejecuta las etapas físicas del flujo (floorplanning, placement, routing y extracción de parásitos). Su interfaz gráfica (`OpenInOpenRoad`) deja ver e inspeccionar el diseño **en cualquier punto intermedio**, antes de que esté terminado. Sirve para:

- Ver cómo se distribuyen las celdas en el espacio.
- Inspeccionar la red de alimentación (PDN).
- Hacer clic en cualquier celda o red para ver sus propiedades.
- Detectar visualmente problemas de congestión, densidad o timing antes de completar el flujo.

Es como un "microscopio" del chip en construcción.

![FIFO en OpenROAD](figs/09_fifo_openroad.png)

*Figura 9. FIFO en la GUI de OpenROAD.*

### KLayout

Es un visor/editor de layouts GDSII. A diferencia de OpenROAD, trabaja con las **formas geométricas finales** que van al archivo de fabricación: polígonos de cada capa (metal, difusión, polisilicio, pozos, contactos, vías). Se usa para:

- Ver el resultado final del chip, tal como saldría fabricado.
- Inspeccionar capa por capa la estructura física (transistores, conexiones).
- Medir dimensiones exactas con la regla.
- Revisar layouts sin importar qué herramienta los generó (es un estándar de la industria).

![FIFO en KLayout](figs/10_fifo_klayout.png)

*Figura 10. GDS final del FIFO en KLayout.*

**En resumen:** OpenROAD muestra el diseño *en construcción* con el contexto de cada etapa del flujo; KLayout muestra el resultado geométrico final, capa por capa, como lo vería la fábrica.

---

## 10. Figura de mérito (FOM)

El objetivo principal de la práctica es calcular la FOM del FIFO:

$$
FOM = \frac{f_{MAX}}{P \cdot A}
$$

Valores tomados de `runs/RUN_.../final/metrics.json`:

| Parámetro | Métrica | Valor |
|---|---|---|
| Área (A) | `design__instance__area` | 9774.37 µm² |
| Potencia (P) | `power__total` | 0.003069615 W ≈ 3.07 mW |
| Worst setup slack | `timing__setup__ws` | 1.906 ns (positivo → cumple timing) |
| Periodo de reloj | `CLOCK_PERIOD` | 10 ns |

`timing__setup__ws` es el peor caso considerando todos los *corners*.

**Frecuencia máxima**

$$
f_{MAX} = \frac{1}{T_{clk} - \text{slack}} = \frac{1}{10 - 1.906\ \text{ns}} = \frac{1}{8.094\ \text{ns}} \approx 123.5\ \text{MHz}
$$

Como el slack es positivo, el FIFO podría trabajar más rápido que los 100 MHz pedidos, hasta unos ~123.5 MHz antes de violar el timing.

**FOM**

$$
FOM = \frac{123.5 \times 10^{6}\ \text{Hz}}{(3.07 \times 10^{-3}\ \text{W})(9774.37\ \mu m^2)} \approx 4.12 \times 10^{6}\ \frac{\text{Hz}}{\text{W}\cdot\mu m^2}
$$

Expresada en otras unidades:

$$
FOM \approx \frac{123.5\ \text{MHz}}{(3.07\ \text{mW})(9774.37\ \mu m^2)} \approx 0.00412\ \frac{\text{MHz}}{\text{mW}\cdot\mu m^2}
$$

---

## 11. Conclusiones

- `metrics.json` reúne en un solo archivo el área, la potencia y el timing del diseño. Con esos valores se compara un diseño contra otro y se calcula la FOM.
- El slack indica si el diseño cumple el reloj pedido: con el Encoder a 1 ns fue negativo (no cumple); con el FIFO a 10 ns fue +1.906 ns, que permite estimar una f_MAX ≈ 123.5 MHz.
- `PL_TARGET_DENSITY_PCT` y `CORE_AREA` controlan qué tan compacto queda el diseño. Si el core es más pequeño que el área de celdas dividida por la densidad objetivo, el placement falla por utilización > 100 %.
- El FIFO funcionó correctamente en simulación: se llena y activa `full`, rechaza escrituras estando lleno, entrega los datos en orden FIFO, activa `empty` al vaciarse y soporta lectura y escritura simultáneas.
