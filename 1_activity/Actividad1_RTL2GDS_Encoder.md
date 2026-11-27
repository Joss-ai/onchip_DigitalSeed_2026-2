# Actividad 1 — Flujo RTL2GDS de un Encoder para ADC Flash de 3 bits

**Grupo:** OnChip Circuit and Systems Research Group
**Guía base:** *Tutorial 03 – RTL2GDS using Open Source EDA Tools* (J. Angarita Pérez; rev. J. Romero, J. Algarín — Dic. 2025)
**Herramientas:** IIC-OSIC-TOOLS (Docker) · Icarus Verilog · GTKWave · LibreLane (Yosys, ABC, OpenROAD, Magic, KLayout, Netgen) · PDK SkyWater **sky130A** · 3DGDS-in-Action (GitHub Actions)

---

## Índice
1. [Objetivo de la actividad](#1-objetivo-de-la-actividad)
2. [Contexto: el ADC Flash de 3 bits](#2-contexto-el-adc-flash-de-3-bits)
3. [Preparación del entorno](#3-preparación-del-entorno)
4. [RTL 1/3 — Descripción del Encoder en Verilog](#4-rtl-13--descripción-del-encoder-en-verilog)
5. [RTL 2/3 — Testbench y simulación en consola](#5-rtl-23--testbench-y-simulación-en-consola)
6. [RTL 3/3 — Formas de onda con GTKWave](#6-rtl-33--formas-de-onda-con-gtkwave)
7. [Flujo RTL2GDS con LibreLane](#7-flujo-rtl2gds-con-librelane)
8. [Visor 3D del GDS](#8-visor-3d-del-gds)
9. [Resumen de los retos (Small Challenges)](#9-resumen-de-los-retos-small-challenges)
10. [Conclusiones y observaciones](#10-conclusiones-y-observaciones)

---

## 1. Objetivo de la actividad

Recorrer el flujo digital completo **RTL → GDSII** con herramientas de código abierto:

```
Verilog (RTL) ─► Simulación (iverilog / GTKWave) ─► Síntesis (Yosys + ABC)
   ─► Floorplan + PDN ─► Placement ─► CTS / Routing (OpenROAD)
   ─► DRC / LVS / Antena (Magic, KLayout, Netgen) ─► GDSII ─► Visor 3D
```

El circuito de ejemplo es el **codificador (encoder) termómetro → binario** de un ADC Flash de 3 bits.

---

## 2. Contexto: el ADC Flash de 3 bits

Un **ADC Flash** (conversión directa o paralela) es el tipo de convertidor analógico-digital más rápido: convierte en un solo paso comparando la entrada simultáneamente contra todas las referencias. El precio es el hardware: necesita **2ⁿ − 1 comparadores** para *n* bits (para 3 bits → **7 comparadores**, 8 niveles de salida).

![Diagrama del ADC Flash de 3 bits](figs/01_adc_flash.png)

*Figura 1. ADC Flash de 3 bits: divisor resistivo, 7 comparadores y encoder de prioridad 8→3. Fuente: Tutorial 03 RTL2GDS (OnChip).*

| Bloque | Función |
|---|---|
| **Divisor resistivo** | Escalera de resistencias iguales entre VDD y GND. Cada nodo entrega un voltaje de referencia; con resistencias iguales las referencias quedan equiespaciadas entre 0 V y VDD. |
| **7 comparadores** | Todos reciben la misma `Vin` y una referencia distinta. Sacan `1` si `Vin` > referencia y `0` si no. |
| **Encoder (8 → 3)** | Recibe los 7 bits y los convierte a un número binario de 3 bits (`Dout`), sincronizado con `clk`, y genera la señal de fin de conversión `eoc`. **Este es el bloque que se diseña en la actividad.** |

**Codificación termómetro:** como las referencias están ordenadas de menor a mayor, todos los comparadores por debajo de `Vin` dan `1` y todos los de arriba dan `0` — los unos "suben desde abajo" sin huecos, como el mercurio de un termómetro. De las 2⁷ = 128 combinaciones posibles de 7 bits, **solo 8 son termómetro válidas**.

---

## 3. Preparación del entorno

```bash
cd ~/IIC-OSIC-TOOLS
./start_x.sh          # modo local (X11).  ./start_vnc.sh → modo VNC (abrir terminal a mano)
```

> `/foss/designs` dentro del contenedor es una carpeta compartida con la máquina local (`~/eda/designs` en Linux).

```bash
cd /foss/designs
mkdir Work_Area && cd Work_Area
mkdir RTL GDS
```

Estructura final:

```
Work_Area/
├── RTL/   → Encoder.v, Encoder_TB.v, a.out, Waveforms.vcd
└── GDS/   → config.json, runs/RUN_<fecha>/...
```

---

## 4. RTL 1/3 — Descripción del Encoder en Verilog

Archivo `RTL/Encoder.v` (escrito en VS Code con la extensión de Verilog):

```verilog
module Encoder(
    // Nodos de alimentación
    inout vdd,                 // Supply
    inout vss,                 // GND

    // Entradas
    input  [6:0] Comp,         // 7 salidas de los comparadores (termómetro)
    input        Samp,         // Señal de muestreo
    input        clk,          // Reloj

    // Salidas
    output reg [2:0] Dout,     // Salida digital del ADC (3 bits)
    output reg       eoc       // Fin de conversión
);

    // ── Lógica combinacional: termómetro → binario ──
    // Tabla de verdad: cada patrón válido de 7 bits se mapea a su valor de 3 bits
    reg [2:0] Bx;
    always @* begin
        case (Comp)
            7'b0000000: Bx = 3'b000; // 0
            7'b0000001: Bx = 3'b001; // 1
            7'b0000011: Bx = 3'b010; // 2
            7'b0000111: Bx = 3'b011; // 3
            7'b0001111: Bx = 3'b100; // 4
            7'b0011111: Bx = 3'b101; // 5
            7'b0111111: Bx = 3'b110; // 6
            7'b1111111: Bx = 3'b111; // 7
            default:    Bx = 3'b000; // Patrón inválido (no termómetro)
        endcase
    end

    // ── Lógica secuencial: muestreo y conversión ──
    // Solo se actualiza en el flanco de subida del reloj → se comporta como registro
    always @(posedge clk) begin
        if (Samp == 1'b1) begin          // Fase de muestreo: no se confía en Comp
            Dout <= 3'd0;
            eoc  <= 1'd0;
        end else if (Samp == 1'b0) begin // Fase de conversión: se entrega el dato
            Dout <= Bx;
            eoc  <= 1'd1;
        end
    end

endmodule
```

**Ideas clave**
- `always @*` → bloque **combinacional** (se reevalúa cada vez que cambia una entrada).
- `always @(posedge clk)` → bloque **secuencial** (flip-flops); por eso `Dout` necesita un flanco de reloj para actualizarse.
- **Por qué existe `Samp`:**
  - `Samp = 1` (muestreo): el interruptor está cerrado y `Vin` puede estar cambiando o asentándose, así que los comparadores pueden dar valores "en tránsito". El encoder no da resultado (`Dout = 0`) y avisa que no ha terminado (`eoc = 0`).
  - `Samp = 0` (conversión): el valor de `Vin` queda retenido (*hold*), los comparadores ven un voltaje estable y el resultado es confiable → `Dout = Bx`, `eoc = 1`.

Compilación con **Icarus Verilog** (traduce el Verilog a un ejecutable de simulación, `a.out`):

```bash
cd /foss/designs/Work_Area/RTL/
iverilog Encoder.v
```

---

## 5. RTL 2/3 — Testbench y simulación en consola

Archivo `RTL/Encoder_TB.v`:

```verilog
`timescale 1ns/10ps            // unidad = 1 ns, resolución = 10 ps

module Encoder_tb;
    // reg  → señales que controlamos nosotros (entradas del encoder)
    reg  [6:0] Comp_tb;
    reg        Samp_tb;
    reg        clk_tb;
    // wire → señales que genera el encoder (salidas)
    wire [2:0] Dout_tb;
    wire       eoc_tb;

    // Unidad bajo prueba (UUT)
    Encoder uut (
        .Comp(Comp_tb), .Samp(Samp_tb), .clk(clk_tb),
        .Dout(Dout_tb), .eoc(eoc_tb)
    );

    // Reloj de 10 ns de periodo
    initial clk_tb = 0;
    always #5 clk_tb = ~clk_tb;

    // Estímulos
    initial begin
        #10 Samp_tb = 0; Comp_tb = 7'b0000000; // Dout => 000
        #10 Samp_tb = 0; Comp_tb = 7'b0000001; // Dout => 001
        #10 Samp_tb = 0; Comp_tb = 7'b0000011; // Dout => 010
        #10 $finish;
    end

    // Monitor: imprime una línea cada vez que cambia alguna señal
    initial begin
        $monitor("Time: %0t | Samp: %b | Comp: %b | Dout: %b | eoc: %b",
                 $time, Samp_tb, Comp_tb, Dout_tb, eoc_tb);
    end
endmodule
```

> **Nota:** en la guía los comentarios de las dos primeras líneas de estímulo aparecen intercambiados (`0000000 → 001` y `0000001 → 000`). Lo correcto es `0000000 → 000` y `0000001 → 001`, que es justo lo que muestra la simulación.

```bash
iverilog Encoder.v Encoder_TB.v
./a.out
```

**Resultado obtenido:**

```
Time: 0    | Samp: x | Comp: xxxxxxx | Dout: xxx | eoc: x
Time: 1000 | Samp: 0 | Comp: 0000000 | Dout: xxx | eoc: x
Time: 1500 | Samp: 0 | Comp: 0000000 | Dout: 000 | eoc: 1
Time: 2000 | Samp: 0 | Comp: 0000001 | Dout: 000 | eoc: 1
Time: 2500 | Samp: 0 | Comp: 0000001 | Dout: 001 | eoc: 1
Time: 3000 | Samp: 0 | Comp: 0000011 | Dout: 001 | eoc: 1
Time: 3500 | Samp: 0 | Comp: 0000011 | Dout: 010 | eoc: 1
```

**Interpretación**
- `Time` está en unidades de la resolución (10 ps): `1000` = 10 ns, `1500` = 15 ns.
- Hay dos "ritmos" mezclados: los **estímulos** cambian cada 10 ns (10, 20, 30 ns) y los **flancos de subida** del reloj ocurren en 5, 15, 25, 35 ns. Por eso `Dout` se actualiza 5 ns *después* de cada estímulo y las filas no van de 10 en 10.
- Línea 1: arranque, nada definido (`x`).
- Línea 2: ya se aplicó `Comp = 0000000`, pero `Dout` sigue en `x` porque es un registro y aún no hay flanco.
- Línea 3: primer flanco tras el estímulo → `Bx = 000`, `Samp = 0` ⇒ `Dout = 000`, `eoc = 1`.
- Líneas 4–7: el patrón se repite correctamente (estímulo → flanco → salida).


### Reto 1 — Probar `Samp = 1` (fase de muestreo)

Hasta aquí `Samp_tb` siempre estaba en 0, así que la rama `if (Samp == 1'b1)` nunca se verificó. Se agregó un estímulo con un `Comp` **válido** para comprobar que, aun así, el encoder lo ignora:

```verilog
#10 Samp_tb = 1; Comp_tb = 7'b0000001; // Debería dar Dout = 000, eoc = 0
```

```
Time: 4000 | Samp: 1 | Comp: 0000001 | Dout: 010 | eoc: 1   ← estímulo aplicado, aún sin flanco
Time: 4500 | Samp: 1 | Comp: 0000001 | Dout: 000 | eoc: 0   ← flanco: se ejecuta la rama de muestreo
Encoder_TB.v:36: $finish called at 5000 (10ps)
```

✅ En el flanco siguiente el encoder evalúa `Samp = 1`, resetea `Dout = 000` y baja `eoc = 0`, como se esperaba.

---

## 6. RTL 3/3 — Formas de onda con GTKWave

La consola sirve para circuitos pequeños; para seguir la dinámica de diseños más grandes se usan formas de onda. Se agregan `$dumpfile`/`$dumpvars` al inicio del bloque de estímulos y se prueban los 8 códigos válidos:

```verilog
initial begin
    $dumpfile("Waveforms.vcd");   // Archivo VCD para GTKWave
    $dumpvars(0, Encoder_tb);     // Graba todas las variables del testbench

    #10 Samp_tb = 0; Comp_tb = 7'b0000000; // 000
    #10 Samp_tb = 0; Comp_tb = 7'b0000001; // 001
    #10 Samp_tb = 0; Comp_tb = 7'b0000011; // 010
    #10 Samp_tb = 0; Comp_tb = 7'b0000111; // 011
    #10 Samp_tb = 0; Comp_tb = 7'b0001111; // 100
    #10 Samp_tb = 0; Comp_tb = 7'b0011111; // 101
    #10 Samp_tb = 0; Comp_tb = 7'b0111111; // 110
    #10 Samp_tb = 0; Comp_tb = 7'b1111111; // 111
    #10 $finish;
end
```

```bash
iverilog Encoder.v Encoder_TB.v
./a.out
gtkwave Waveforms.vcd &     # el & evita que la consola quede bloqueada
```

En GTKWave: a la izquierda el árbol de instancias (`Encoder_tb` → `uut` para ver señales internas como `Bx`); doble clic para añadir señales; *Zoom Fit* para ajustar. Se graficaron `clk`, `Samp`, `Comp` (formato binario) y `Dout` (formato decimal).


### Reto 2 — Entradas que NO cumplen la codificación termómetro

El `case` solo define 8 de las 128 combinaciones; el resto cae en `default`. En un chip real los comparadores pueden generar patrones inválidos por **ruido, metaestabilidad o fallas** (las llamadas *bubbles*), así que hay que verificar ese caso:

```verilog
#10 Samp_tb = 0; Comp_tb = 7'b1101101; // Dout => 000
#10 Samp_tb = 0; Comp_tb = 7'b0101010; // Dout => 000
#10 Samp_tb = 0; Comp_tb = 7'b1111110; // Dout => 000
```

✅ Para los tres patrones inválidos la salida es `000`: el `default` funciona como se diseñó.


---

## 7. Flujo RTL2GDS con LibreLane

### 7.1 Configuración — `GDS/config.json`

```json
{
    "DESIGN_NAME": "Encoder",
    "VERILOG_FILES": "dir::../RTL/Encoder.v",
    "CLOCK_PORT": "clk",
    "CLOCK_PERIOD": 10,
    "FP_SIZING": "absolute",
    "DIE_AREA": "0 0 50 50",
    "VDD_NETS": ["vdd"],
    "GND_NETS": ["vss"]
}
```

| Clave | Significado |
|---|---|
| `DESIGN_NAME` | Nombre del módulo top |
| `VERILOG_FILES` | Ruta al RTL (`dir::` = relativa a la carpeta del config) |
| `CLOCK_PORT` / `CLOCK_PERIOD` | Puerto de reloj y periodo en ns (10 ns → 100 MHz) |
| `FP_SIZING` + `DIE_AREA` | Tamaño absoluto del die: rectángulo `x0 y0 x1 y1` en µm → **50 × 50 µm** |
| `VDD_NETS` / `GND_NETS` | Redes de alimentación |

> En el JSON real **no se pueden poner comentarios `//`**; en mis notas los usé solo para explicar cada línea.

Activar el PDK antes de correr el flujo:

```bash
cd /foss/designs/Work_Area/GDS/
sak-pdk sky130A        # gf180mcuD también existe, pero sin DRC dentro del flujo
```

El flujo se corrió **por etapas** para ver qué pasa en cada una:

### 7.2 Síntesis lógica (Yosys + ABC)

```bash
librelane --flow Classic config.json --to Checker.NetlistAssignStatements
```

- Hace *lint* del Verilog (Verilator) y convierte `Encoder.v` en una red de **celdas estándar sky130** (síntesis lógica = transformar la descripción de alto nivel en una red optimizada de compuertas).
- Se crea `runs/RUN_<fecha>/` con una carpeta por paso y `final/` con las salidas actuales. La netlist queda en `final/nl/Encoder.nl.v`.

**Reto 3 — ¿Cuántas compuertas se necesitan?** En el reporte de métricas de la síntesis:

```json
{
  "design__lint_error__count": 0,
  "design__lint_warning__count": 0,
  "design__inferred_latch__count": 0,
  "design__instance__count": 18,
  "design__instance__area": 158.9024,
  "design__instance_unmapped__count": 0,
  "synthesis__check_error__count": 0
}
```

✅ **18 instancias** (compuertas + flip-flops) con un área de celdas de **≈158.9 µm²**, sin errores de lint, sin latches inferidos y sin celdas sin mapear.

### 7.3 Floorplan + PDN

```bash
librelane --flow Classic config.json --from Checker.NetlistAssignStatements \
          --to Odb.AddRoutingObstructions --last-run
librelane --last-run --flow OpenInOpenRoad config.json
```

En la GUI de OpenROAD (*Display options → visualización .def → Inspector*):
- **Rectángulo gris:** PR boundary (Place & Route), el área de 50 × 50 µm del `DIE_AREA`.
- **Líneas horizontales y franjas verticales:** la **Power Delivery Network (PDN)** que reparte VDD y VSS.
- Al hacer clic en una franja, el Inspector mostró: `Name: vss`, `Signal type: GROUND`, `Special: True` (red de alimentación, no de datos), `Wire type: ROUTED`.
- Los rectángulos azules son celdas sky130: **decaps** (estabilizan la alimentación) y **tap cells** (evitan *latch-up*).


> Pueden salir dos *warnings* por no usar un archivo de restricciones (SDC); para este tutorial no son necesarios.

### 7.4 Placement

```bash
librelane --flow Classic config.json --from Odb.AddRoutingObstructions \
          --to OpenROAD.DetailedPlacement --last-run
librelane --last-run --flow OpenInOpenRoad config.json
```

Cambios visibles: aparecen los **pines de E/S** en los bordes y las **18 celdas** sintetizadas ya colocadas. Al hacer clic en el pin `clk` se resaltan sus conexiones.

**Reto 4 — Encontrar un flip-flop tipo D.** Se encontró una celda con exactamente 7 pines:

| Pin | Red | Función |
|---|---|---|
| `CLK` | `clk` | Reloj |
| `D` | `_01_` | Entrada de datos |
| `Q` | `net9` | Salida |
| `VPWR` | `vdd` | Alimentación positiva |
| `VGND` | `vss` | Tierra |
| `VPB` | `vdd` | Bulk de los PMOS |
| `VNB` | `vss` | Bulk de los NMOS |


### 7.5 Routing

```bash
librelane --flow Classic config.json --from OpenROAD.DetailedPlacement \
          --to OpenROAD.DetailedRouting --last-run
```

La netlist post-layout `final/pnl/Encoder.pnl.v` es mucho más grande que la de síntesis porque incluye celdas que no cambian la lógica pero son necesarias físicamente: **buffers** (temporización), **clock buffers** (árbol de reloj), **decaps** y **tap cells**.

```bash
librelane --last-run --flow OpenInOpenRoad config.json
```

Ya se ven todas las conexiones de metal entre compuertas y pines. En el panel izquierdo, ocultando capas y abriendo **Heat Maps → Placement Density** se ve qué tan cargada está cada zona del área.


### 7.6 Signoff y GDS final

```bash
librelane --flow Classic config.json --from OpenROAD.DetailedRouting --last-run
```

El flujo termina bien si pasan las verificaciones de **antena, DRC y LVS**. En `runs/RUN_<fecha>/final/` quedan, entre otros:

| Carpeta | Uso |
|---|---|
| `gds/` | **Encoder.gds** — el archivo que se envía a la foundry |
| `mag/` | Vista para Magic (donde suele correrse LVS con Netgen) |
| `spice/` | Netlist SPICE para simular el circuito final |
| `def/`, `odb/` | Layout para OpenROAD |
| `metrics.json` | Métricas de área, timing, potencia, DRC… |

Visualización en KLayout:

```bash
librelane --last-run --flow OpenInKLayout config.json
```

Ajustes recomendados: responder *No* en la ventana de Tip, poner el nivel de jerarquía en **2**, *Hide Empty Layers* y ocultar las capas de *labels*. Con zoom se ven las estructuras de los transistores y con la **regla** (manteniendo Shift) se miden las dimensiones en µm. Ocultando los decaps quedan visibles las compuertas del encoder.


> **Flujo completo en un solo comando** (cuando ya no se necesita ir por partes):
> ```bash
> librelane --flow Classic config.json
> ```
> ⚠️ En el PDF este comando aparece con un guion largo (`-–flow`); hay que escribir dos guiones normales `--`.

---

## 8. Visor 3D del GDS

1. Hacer **Fork** de [`Gior-gio/3DGDS-in-Action`](https://github.com/Gior-gio/3DGDS-in-Action).
2. **Add file → Upload files** y subir `Work_Area/GDS/runs/RUN_X/final/gds/Encoder.gds`.
3. Borrar el `Project.gds` de ejemplo (⋯ → *Delete file*) y hacer *commit*.
4. **Settings → Pages → Source: GitHub Actions**.
5. **Actions → GDS 2D and 3D → Run workflow**. Tras unos minutos todos los pasos quedan en verde y aparecen: el enlace al **visor 3D** (visor GDS de Tiny Tapeout), una **vista previa 2D** y los *artifacts*.

En el visor 3D: tecla **1** oculta decaps, tap cells y fills; tecla **2** quita conexiones extra.

**Reto 5:** buscar una celda `sky130_fd_sc_hd__inv_2` (inversor) y hacer clic en el número a la izquierda de su nombre para ver el modelo 3D de esa sola celda; ocultar capas para ver cómo está construido el inversor en sky130.


🔗 **Mi visor 3D:** `https://<mi-usuario>.github.io/3DGDS-in-Action/` *(reemplazar con el enlace real que da el workflow)*

---

## 9. Resumen de los retos (Small Challenges)

| # | Reto | Resultado |
|---|---|---|
| 1 | Probar el encoder con `Samp = 1` | ✅ En el flanco siguiente `Dout = 000`, `eoc = 0` aunque `Comp` sea válido |
| 2 | Probar entradas que no son termómetro | ✅ `1101101`, `0101010`, `1111110` → `Dout = 000` (rama `default`) |
| 3 | ¿Cuántas compuertas se necesitan? | ✅ **18 instancias**, área de celdas ≈ **158.9 µm²** |
| 4 | Encontrar un flip-flop D en OpenROAD | ✅ 7 pines: CLK, D, Q, VPWR, VGND, VPB, VNB |
| 5 | Encontrar un inversor en el visor 3D | `sky130_fd_sc_hd__inv_2` |

---

## 10. Conclusiones y observaciones

- El flujo abierto IIC-OSIC-TOOLS + LibreLane permite llevar un diseño desde Verilog hasta un GDSII verificado (DRC/LVS) sin herramientas comerciales.
- Un registro (`always @(posedge clk)`) solo cambia en el flanco: entender esto es clave para leer la simulación (las salidas van "un flanco detrás" del estímulo).
- Verificar solo el caso normal no basta: los retos 1 y 2 muestran la importancia de probar los modos de operación y las entradas inválidas.
- El área lógica del encoder (≈159 µm²) es muy pequeña frente al die de 50 × 50 µm = 2500 µm² (≈6 %). La mayor parte del área queda ocupada por decaps y fill, lo que deja margen para **optimizar el área** del diseño (ver [`Guia_Herramientas_y_Optimizacion.md`](Guia_Herramientas_y_Optimizacion.md)).
