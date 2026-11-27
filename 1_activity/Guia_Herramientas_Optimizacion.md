# Guía práctica — De un `mkdir` a un chip optimizado y visto en 3D

Guía personal para arrancar **cualquier diseño digital** en IIC-OSIC-TOOLS: crear la estructura, abrir cada herramienta, explorar el área para encontrar el diseño más compacto que todavía cumple, y publicarlo en GitHub con visor 3D.

> Ejemplo de referencia: el `Encoder` de la [Actividad 1](Actividad1_RTL2GDS_Encoder.md). Cambia `MiDiseno` por el nombre de tu módulo.

---

## Índice
1. [Mapa de herramientas](#1-mapa-de-herramientas)
2. [Crear un diseño nuevo desde cero](#2-crear-un-diseño-nuevo-desde-cero)
3. [Cómo abrir cada herramienta](#3-cómo-abrir-cada-herramienta)
4. [Jugar con el área: encontrar la máxima optimización](#4-jugar-con-el-área-encontrar-la-máxima-optimización)
5. [Subirlo a GitHub y verlo en 3D](#5-subirlo-a-github-y-verlo-en-3d)
6. [Lista de comandos](#6-lista-de-comandos)
7. [Problemas frecuentes](#7-problemas-frecuentes)

---

## 1. Mapa de herramientas

| Etapa | Herramienta | Para qué | Entrada → Salida |
|---|---|---|---|
| Escribir RTL | VS Code (+ extensión Verilog) | Editar `.v` | — → `.v` |
| Lint | Verilator | Detectar errores/advertencias de estilo | `.v` → reporte |
| Simulación | Icarus Verilog (`iverilog`, `vvp`) | Compilar y correr el testbench | `.v` → `a.out`, `.vcd` |
| Ondas | GTKWave | Ver formas de onda | `.vcd` → gráfica |
| Síntesis | Yosys + ABC | RTL → compuertas sky130 | `.v` → `.nl.v` |
| Físico | OpenROAD | Floorplan, PDN, placement, CTS, routing, STA | `.nl.v` → `.def` / `.odb` |
| Verificación | Magic, KLayout, Netgen | DRC, LVS, antena | layout → reportes |
| Orquestador | **LibreLane** | Corre todo lo anterior en orden | `config.json` → `runs/` |
| Ver layout | OpenROAD GUI / KLayout / Magic | Inspeccionar el chip | `.def` / `.gds` / `.mag` |
| 3D | 3DGDS-in-Action (GitHub Actions) | Modelo 3D en la web | `.gds` → página web |

---

## 2. Crear un diseño nuevo desde cero

### 2.1 Entrar al contenedor

```bash
cd ~/IIC-OSIC-TOOLS
./start_x.sh            # o ./start_vnc.sh (luego abrir una terminal a mano)
```

Todo lo que guardes en `/foss/designs` aparece en tu máquina (`~/eda/designs` en Linux), así que ese es el lugar para tus proyectos.

### 2.2 Estructura recomendada (sirve para cualquier diseño)

```bash
cd /foss/designs
mkdir -p MiDiseno/{RTL,TB,GDS,figs}
cd MiDiseno
```

```
MiDiseno/
├── RTL/   → MiDiseno.v           (el hardware)
├── TB/    → MiDiseno_TB.v        (el testbench)
├── GDS/   → config.json, runs/   (flujo físico)
└── figs/  → figuras para el README de GitHub
```

### 2.3 Plantillas mínimas

`RTL/MiDiseno.v`
```verilog
module MiDiseno (
    inout  vdd, inout vss,      // alimentación (opcional, como en el Encoder)
    input  clk, input rst,
    input  [7:0] a,
    output reg [7:0] y
);
    always @(posedge clk) begin
        if (rst) y <= 8'd0;
        else     y <= a;          // ← tu lógica aquí
    end
endmodule
```

`TB/MiDiseno_TB.v`
```verilog
`timescale 1ns/10ps
module MiDiseno_tb;
    reg clk = 0, rst = 1;
    reg  [7:0] a = 0;
    wire [7:0] y;

    MiDiseno uut (.clk(clk), .rst(rst), .a(a), .y(y));

    always #5 clk = ~clk;                 // 100 MHz

    initial begin
        $dumpfile("Waveforms.vcd");
        $dumpvars(0, MiDiseno_tb);
        #12 rst = 0;
        #10 a = 8'd5;
        #10 a = 8'd200;
        #20 $finish;
    end

    initial $monitor("t=%0t rst=%b a=%d y=%d", $time, rst, a, y);
endmodule
```

`GDS/config.json`
```json
{
    "DESIGN_NAME": "MiDiseno",
    "VERILOG_FILES": "dir::../RTL/MiDiseno.v",
    "CLOCK_PORT": "clk",
    "CLOCK_PERIOD": 10,
    "FP_SIZING": "absolute",
    "DIE_AREA": "0 0 100 100",
    "VDD_NETS": ["vdd"],
    "GND_NETS": ["vss"]
}
```

> Si tu módulo **no** tiene puertos `vdd`/`vss`, quita `VDD_NETS` y `GND_NETS`. Si tiene varios archivos: `"VERILOG_FILES": ["dir::../RTL/a.v", "dir::../RTL/b.v"]`. Recuerda: el JSON no admite comentarios.

---

## 3. Cómo abrir cada herramienta

### 3.1 Verilator — lint rápido (antes de simular)
```bash
cd /foss/designs/MiDiseno
verilator --lint-only -Wall RTL/MiDiseno.v
```

### 3.2 Icarus Verilog — simular
```bash
cd /foss/designs/MiDiseno/TB
iverilog -o sim.out ../RTL/MiDiseno.v MiDiseno_TB.v    # -o da nombre al ejecutable (si no: a.out)
vvp sim.out                                            # equivalente a ./sim.out
```

### 3.3 GTKWave — ver ondas
```bash
gtkwave Waveforms.vcd &
```
Tip: después de acomodar las señales, **File → Write Save File** guarda un `.gtkw`; la próxima vez abre directo con `gtkwave Waveforms.vcd vista.gtkw &`.

### 3.4 Activar el PDK (siempre antes de Yosys/LibreLane)
```bash
sak-pdk sky130A
echo $PDK_ROOT $PDK      # comprobar que quedó activo
```

### 3.5 Yosys — síntesis rápida para **estimar el área** sin correr todo el flujo
```bash
cd /foss/designs/MiDiseno/RTL
LIB=$PDK_ROOT/$PDK/libs.ref/sky130_fd_sc_hd/lib/sky130_fd_sc_hd__tt_025C_1v80.lib
yosys -p "read_verilog MiDiseno.v; synth -top MiDiseno; dfflibmap -liberty $LIB; abc -liberty $LIB; stat -liberty $LIB"
```
Al final imprime el número de celdas por tipo y el **Chip area** en µm². Es la forma más rápida de comparar dos versiones de tu RTL.

### 3.6 LibreLane — el flujo completo o por partes
```bash
cd /foss/designs/MiDiseno/GDS
librelane --flow Classic config.json                                  # todo
librelane --flow Classic config.json --to Checker.NetlistAssignStatements                      # solo síntesis
librelane --flow Classic config.json --from <PasoA> --to <PasoB> --last-run                     # un tramo
librelane --run-tag prueba1 --flow Classic config.json                 # nombrar la corrida
```
Los pasos usados en la actividad, en orden:
`Checker.NetlistAssignStatements` → `Odb.AddRoutingObstructions` → `OpenROAD.DetailedPlacement` → `OpenROAD.DetailedRouting` → fin.

### 3.7 Visores de layout
```bash
librelane --last-run --flow OpenInOpenRoad config.json   # GUI de OpenROAD (.odb/.def): PDN, celdas, heat maps
librelane --last-run --flow OpenInKLayout  config.json   # KLayout (GDS): capas, regla, transistores
klayout runs/<RUN>/final/gds/MiDiseno.gds &               # KLayout abriendo el GDS directamente
```
En OpenROAD: el **Inspector** (derecha) muestra nombre, tipo y pines de lo que selecciones; **Heat Maps** (izquierda) muestra densidad de placement, congestión de routing, potencia, etc.

### 3.8 ¿Dónde está cada resultado?
```
GDS/runs/RUN_<fecha>/
├── 01-..., 02-..., ...      → una carpeta por paso (con sus reports/ y logs)
├── final/
│   ├── nl/      → netlist de síntesis
│   ├── pnl/     → netlist post-layout (con buffers, decaps, taps)
│   ├── def/ odb/→ layout para OpenROAD
│   ├── gds/     → GDS final
│   ├── mag/     → para Magic
│   ├── spice/   → para simular el circuito extraído
│   └── metrics.json / metrics.csv → TODAS las métricas
└── flow.log
```
Ver las métricas más importantes de la última corrida:
```bash
cd /foss/designs/MiDiseno/GDS
RUN=$(ls -td runs/*/ | head -1)
grep -E '"design__(instance__count|instance__area|core__area|die__area|instance__utilization)"|"timing__(setup|hold)__ws"|"route__drc_errors"|"power__total"' $RUN/final/metrics.json
```

---

## 4. Jugar con el área: encontrar la máxima optimización

### 4.1 Los tres números que importan

| Métrica | Qué es | En el Encoder |
|---|---|---|
| **Área de celdas** (`design__instance__area`) | Suma del área de las compuertas lógicas | ≈ 158.9 µm² |
| **Área del die** (`design__die__area`) | El rectángulo que tú defines | 50 × 50 = 2500 µm² |
| **Utilización** (`design__instance__utilization`) | Celdas / área del core | ≈ 6 % → **mucho espacio desperdiciado** |

Regla práctica: los diseños suelen cerrar bien con **40–70 % de utilización**. Por debajo se desperdicia silicio; muy por encima el router no encuentra espacio para los cables (errores de DRC/congestión) o el placer falla.

Estimación inicial del lado del die:

```
lado ≈ sqrt( área_de_celdas / utilización_objetivo ) + 2·margen
Encoder: sqrt(158.9 / 0.5) ≈ 18 µm  (+ margen para PDN y pines → empezar a probar ~25–35 µm)
```

### 4.2 Las perillas (variables del `config.json`)

| Variable | Efecto |
|---|---|
| `FP_SIZING` = `"absolute"` + `DIE_AREA` | Tú fijas el tamaño exacto en µm (lo de la guía). |
| `FP_SIZING` = `"relative"` + `FP_CORE_UTIL` | LibreLane calcula el tamaño a partir de la utilización deseada (%). Ideal para explorar. |
| `FP_ASPECT_RATIO` | Alto/ancho del core (1 = cuadrado). |
| `PL_TARGET_DENSITY_PCT` | Qué tan apretadas coloca el placer las celdas (%). |
| `CLOCK_PERIOD` | Periodo de reloj (ns). Más rápido → más buffers/celdas grandes → más área. |
| `SYNTH_STRATEGY` | `"AREA 0"`…`"AREA 3"` priorizan área; `"DELAY 0"`…`"DELAY 4"` priorizan velocidad. |

Ejemplo en modo relativo:
```json
{
    "DESIGN_NAME": "Encoder",
    "VERILOG_FILES": "dir::../RTL/Encoder.v",
    "CLOCK_PORT": "clk",
    "CLOCK_PERIOD": 10,
    "FP_SIZING": "relative",
    "FP_CORE_UTIL": 50,
    "PL_TARGET_DENSITY_PCT": 60,
    "SYNTH_STRATEGY": "AREA 0",
    "VDD_NETS": ["vdd"],
    "GND_NETS": ["vss"]
}
```

### 4.3 Método: barrido automático del tamaño del die

Idea: correr el flujo con dies cada vez más pequeños y anotar cuáles **pasan** (sin errores DRC/LVS y con slack ≥ 0) y cuáles **fallan**. El más pequeño que pasa es tu óptimo.

Guarda esto como `GDS/barrido_area.sh`:

```bash
#!/bin/bash
# Uso: cd GDS && bash barrido_area.sh
# Requiere: sak-pdk sky130A ya activado
BASE=config.json
TAMANOS="50 40 35 30 25 20"          # lados del die en µm a probar
echo "lado,estado,util,area_celdas,setup_ws,drc" > resultados_area.csv

for L in $TAMANOS; do
  CFG=config_${L}.json
  python3 - "$BASE" "$CFG" "$L" <<'EOF'
import json, sys
base, out, L = sys.argv[1], sys.argv[2], sys.argv[3]
c = json.load(open(base))
c["FP_SIZING"] = "absolute"
c["DIE_AREA"]  = f"0 0 {L} {L}"
json.dump(c, open(out, "w"), indent=4)
EOF
  echo ">>> Probando die de ${L} x ${L} um"
  if librelane --run-tag die_${L} --overwrite --flow Classic $CFG > log_die_${L}.txt 2>&1; then
    ESTADO=OK
  else
    ESTADO=FALLO
  fi
  M=runs/die_${L}/final/metrics.json
  if [ -f "$M" ]; then
    python3 - "$M" "$L" "$ESTADO" >> resultados_area.csv <<'EOF'
import json, sys
m, L, st = json.load(open(sys.argv[1])), sys.argv[2], sys.argv[3]
g = lambda k: m.get(k, "NA")
print(f'{L},{st},{g("design__instance__utilization")},{g("design__instance__area")},{g("timing__setup__ws")},{g("route__drc_errors")}')
EOF
  else
    echo "${L},${ESTADO},NA,NA,NA,NA" >> resultados_area.csv
  fi
done
column -s, -t resultados_area.csv
```

Al terminar tendrás una tabla como esta (valores ilustrativos — llena la tuya):

| Lado (µm) | Estado | Utilización | Setup WS (ns) | DRC |
|---|---|---|---|---|
| 50 | OK | ~0.06 | … | 0 |
| 35 | OK | … | … | 0 |
| 25 | OK | … | … | 0 |
| 20 | FALLO | — | — | — |

Cuando una corrida falle, revisa `log_die_<L>.txt` para saber **dónde** falló (floorplan/PDN, placement o routing): eso te dice qué está limitando.

> Si el modo relativo te resulta más cómodo, el mismo script sirve cambiando `DIE_AREA` por `c["FP_SIZING"]="relative"; c["FP_CORE_UTIL"]=int(L)` y barriendo utilizaciones `30 40 50 60 70 80`.

### 4.4 Qué limita el área en diseños muy pequeños

- **PDN:** la red de alimentación de sky130 tiene un paso (pitch) mínimo; en dies diminutos puede no caber y el flujo falla en el floorplan. Se pueden ajustar las variables `FP_PDN_*` (p. ej. `FP_PDN_VPITCH`, `FP_PDN_HPITCH`), pero hazlo con cuidado y revisando la documentación.
- **Pines de E/S:** todos los puertos deben caber en el perímetro.
- **Routing:** con utilización muy alta aparecen errores de congestión / DRC.
- **Timing:** con menos espacio los cables y buffers cambian; revisa siempre que `timing__setup__ws` y `timing__hold__ws` sigan ≥ 0.

### 4.5 Optimizar también el RTL (no solo el die)

El área de celdas depende del código. Compara versiones con la síntesis rápida de Yosys (sección 3.5):
- Prueba `SYNTH_STRATEGY` `"AREA 0"` vs `"DELAY 0"` y compara `design__instance__area`.
- Barre `CLOCK_PERIOD` (20, 10, 5, 3 ns…): verás el compromiso **velocidad ↔ área**; el periodo mínimo con slack ≥ 0 te da la frecuencia máxima.
- Ejemplo con el Encoder: en lugar del `case` de 8 entradas se puede contar los unos del termómetro o usar un codificador basado en detección de la transición `01`, y comparar celdas en Yosys.

### 4.6 Cómo verificar visualmente que quedó bien
```bash
librelane --run-tag die_25 --flow OpenInOpenRoad config_25.json   # o --last-run
```
En **Heat Maps → Placement Density / Routing Congestion**: zonas rojas = demasiado apretado. Compara cómo cambia la densidad entre tamaños.

---

## 5. Subirlo a GitHub y verlo en 3D

### 5.1 Repositorio de documentación (este)

```bash
# en tu máquina (fuera del contenedor), dentro de ~/eda/designs/MiDiseno o una copia
git init
git add RTL TB GDS/config.json figs *.md
git commit -m "Encoder RTL2GDS: RTL, testbench, config y documentación"
git branch -M main
git remote add origin https://github.com/<tu-usuario>/<tu-repo>.git
git push -u origin main
```

`.gitignore` recomendado (las carpetas `runs/` pesan cientos de MB):
```
GDS/runs/
*.vcd
a.out
*.out
GDS/log_*.txt
```
Si quieres conservar el GDS final, cópialo aparte: `cp GDS/runs/<RUN>/final/gds/MiDiseno.gds GDS/`.

**Figuras en el `.md`:** guárdalas en `figs/` y enlázalas con ruta relativa:
```markdown
![Diagrama del ADC Flash de 3 bits](figs/01_adc_flash.png)
```

### 5.2 Visor 3D con 3DGDS-in-Action

1. Fork de [`Gior-gio/3DGDS-in-Action`](https://github.com/Gior-gio/3DGDS-in-Action).
2. **Add file → Upload files** → sube tu `MiDiseno.gds` (de `runs/<RUN>/final/gds/`).
3. Borra el `Project.gds` de ejemplo y haz *commit*.
4. **Settings → Pages → Source: GitHub Actions**.
5. **Actions → GDS 2D and 3D → Run workflow** y espera a que todo quede en verde.
6. En el resumen del workflow: **Open 3D Viewer** (visor GDS de Tiny Tapeout), vista previa 2D y *artifacts* descargables.

Controles útiles del visor 3D: **1** oculta decaps/taps/fill, **2** quita conexiones extra; clic en el número junto a una celda para ver solo esa celda en 3D.

### 5.3 Enlazar el 3D desde tu README

Copia el enlace que te da el workflow y ponlo en tu documentación:
```markdown
## Vista 3D
🔗 [Abrir el Encoder en 3D](https://<tu-usuario>.github.io/3DGDS-in-Action/)
```
Para varios diseños puedes repetir el fork con otro nombre (p. ej. `3DGDS-Encoder`, `3DGDS-MiDiseno`) o reemplazar el `.gds` y volver a correr el workflow.

---

## 6. Lista de comandos

```bash
# --- Arranque ---
cd ~/IIC-OSIC-TOOLS && ./start_x.sh
cd /foss/designs && mkdir -p MiDiseno/{RTL,TB,GDS,figs} && cd MiDiseno

# --- RTL ---
verilator --lint-only -Wall RTL/MiDiseno.v
cd TB && iverilog -o sim.out ../RTL/MiDiseno.v MiDiseno_TB.v && vvp sim.out
gtkwave Waveforms.vcd &

# --- Físico ---
sak-pdk sky130A
cd ../GDS
librelane --flow Classic config.json
librelane --last-run --flow OpenInOpenRoad config.json
librelane --last-run --flow OpenInKLayout  config.json

# --- Métricas ---
RUN=$(ls -td runs/*/ | head -1); grep -E 'instance__area|utilization|setup__ws|drc_errors' $RUN/final/metrics.json

# --- Exploración de área ---
bash barrido_area.sh
```

---

## 7. Problemas frecuentes

| Síntoma | Causa probable | Solución |
|---|---|---|
| `librelane: unrecognized arguments` con `-–flow` | Guion largo copiado del PDF | Escribir `--flow` con dos guiones normales |
| Al pegar un comando aparece una ventana de advertencia | El comando se partió en dos líneas | Borrar el salto de línea o usar `\` al final de la línea |
| `PDK not found` | No se activó el PDK | `sak-pdk sky130A` en esa terminal |
| La consola queda bloqueada al abrir GTKWave | Faltó el `&` | `gtkwave Waveforms.vcd &` |
| JSON inválido | Comentarios `//` o coma sobrante al final | Quitar comentarios y la última coma |
| Falla en floorplan con die pequeño | La PDN o los pines no caben | Aumentar el die o ajustar `FP_PDN_*` |
| DRC/congestión en routing | Utilización demasiado alta | Bajar `FP_CORE_UTIL` / `PL_TARGET_DENSITY_PCT` o agrandar el die |
| `timing__setup__ws` negativo | Reloj demasiado rápido para el diseño | Subir `CLOCK_PERIOD` o usar `SYNTH_STRATEGY` de tipo `DELAY` |
| `--run-tag` repetido da error | La corrida ya existe | Añadir `--overwrite` |

---

**Referencias:** Tutorial 03 RTL2GDS (OnChip, Dic. 2025) · [Documentación de LibreLane](https://librelane.readthedocs.io) · [IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS) · [3DGDS-in-Action](https://github.com/Gior-gio/3DGDS-in-Action)
