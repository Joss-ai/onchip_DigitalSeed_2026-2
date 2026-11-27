# Guía paso a paso — Flujo RTL2GDS con IIC-OSIC-TOOLS

Resumen de los pasos que se siguieron en la actividad y para qué sirve cada herramienta. Ejemplo: el `Encoder` de la [Actividad 1](Actividad1_RTL2GDS_Encoder.md).

---

## Herramientas usadas y para qué sirven

| Herramienta | Para qué sirve |
|---|---|
| **IIC-OSIC-TOOLS** | Contenedor Docker que trae todas las herramientas instaladas |
| **VS Code** | Escribir los archivos Verilog (`.v`) y el `config.json` |
| **Icarus Verilog** (`iverilog`) | Compilar el Verilog y generar el ejecutable de simulación (`a.out`) |
| **GTKWave** | Ver las formas de onda de la simulación (`.vcd`) |
| **LibreLane** | Ejecutar el flujo completo de RTL a GDS, paso a paso o todo de una vez |
| **Yosys + ABC** | Síntesis lógica: convierte el Verilog en compuertas estándar del PDK |
| **OpenROAD** | Floorplan, red de alimentación (PDN), placement, routing y análisis de timing (STA); su GUI permite ver el layout |
| **Magic, KLayout, Netgen** | Verificación física: DRC, LVS y antena |
| **KLayout** | Ver el GDS final, sus capas y medir dimensiones |
| **sky130A** | PDK de SkyWater 130 nm: las celdas y reglas con las que se fabrica |
| **3DGDS-in-Action** | Repositorio de GitHub que genera un visor 3D del GDS con GitHub Actions |

---

## 1. Entrar al entorno

```bash
cd ~/IIC-OSIC-TOOLS
./start_x.sh        # local;  ./start_vnc.sh → por VNC (abrir la terminal a mano)
```

`/foss/designs` es la carpeta compartida entre el contenedor y tu máquina (`eda/designs` en Linux).

## 2. Crear la carpeta del diseño

```bash
cd /foss/designs
mkdir Work_Area
cd Work_Area/
mkdir RTL
mkdir GDS
```

- `RTL/` → código Verilog y testbench
- `GDS/` → configuración y resultados del flujo físico

## 3. Escribir el diseño (RTL)

Crear `RTL/Encoder.v` en VS Code y compilarlo:

```bash
cd /foss/designs/Work_Area/RTL/
iverilog Encoder.v          # si no hay errores aparece a.out
```

## 4. Simular en consola

Crear `RTL/Encoder_TB.v` (testbench con `$monitor`) y correr:

```bash
iverilog Encoder.v Encoder_TB.v
./a.out
```

La consola imprime el valor de las señales cada vez que cambian.

## 5. Ver las ondas en GTKWave

Agregar al testbench `$dumpfile("Waveforms.vcd");` y `$dumpvars(0, Encoder_tb);`, luego:

```bash
iverilog Encoder.v Encoder_TB.v
./a.out
gtkwave Waveforms.vcd &     # el & deja libre la consola
```

Doble clic en las señales para agregarlas y ajustar la vista con zoom.

## 6. Configurar el flujo físico

Crear `GDS/config.json`:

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

- `CLOCK_PERIOD`: periodo del reloj en ns.
- `FP_SIZING` + `DIE_AREA`: tamaño del chip, rectángulo `x0 y0 x1 y1` en µm (aquí 50 × 50 µm). **Este es el parámetro que se cambia para probar con otras áreas.**

Activar el PDK:

```bash
cd /foss/designs/Work_Area/GDS/
sak-pdk sky130A
```

## 7. Correr LibreLane por etapas

| Etapa | Comando | Qué hace |
|---|---|---|
| Síntesis | `librelane --flow Classic config.json --to Checker.NetlistAssignStatements` | Convierte el Verilog en compuertas sky130 (Yosys + ABC). Netlist en `final/nl/` |
| Floorplan + PDN | `librelane --flow Classic config.json --from Checker.NetlistAssignStatements --to Odb.AddRoutingObstructions --last-run` | Define el área y la red de alimentación |
| Placement | `librelane --flow Classic config.json --from Odb.AddRoutingObstructions --to OpenROAD.DetailedPlacement --last-run` | Coloca las compuertas y los pines de E/S |
| Routing | `librelane --flow Classic config.json --from OpenROAD.DetailedPlacement --to OpenROAD.DetailedRouting --last-run` | Conecta todo con metal. Netlist post-layout en `final/pnl/` |
| Final | `librelane --flow Classic config.json --from OpenROAD.DetailedRouting --last-run` | Verificaciones de antena, DRC y LVS y genera el GDS |

Todo de una vez: `librelane --flow Classic config.json` (con dos guiones normales `--`).

Los resultados quedan en `GDS/runs/RUN_<fecha>/`; las salidas actuales, en `final/` (`gds/`, `mag/`, `spice/`, `nl/`, `pnl/`…). En la carpeta de reportes de la síntesis está el número de instancias y el área de celdas.

## 8. Ver el layout

**OpenROAD** (después de cualquier etapa):
```bash
librelane --last-run --flow OpenInOpenRoad config.json
```
- Inspector: muestra el nombre, el tipo y los pines de lo que se selecciona.
- Heat Maps → *Placement Density*: muestra qué tan ocupada está el área. Sirve para comparar al cambiar el `DIE_AREA`.

**KLayout** (al final):
```bash
librelane --last-run --flow OpenInKLayout config.json
```
- Responder *No* en la ventana de Tip, poner la jerarquía en 2, *Hide Empty Layers* y ocultar las capas de labels.
- Usar la regla (con Shift) para medir las dimensiones finales en µm.

## 9. Ver el diseño en 3D en GitHub

1. Hacer **Fork** de [`Gior-gio/3DGDS-in-Action`](https://github.com/Gior-gio/3DGDS-in-Action).
2. **Add file → Upload files** → subir `Encoder.gds` (de `GDS/runs/RUN_X/final/gds/`).
3. Borrar `Project.gds` y hacer *commit*.
4. **Settings → Pages → Source: GitHub Actions**.
5. **Actions → GDS 2D and 3D → Run workflow**.
6. Cuando todo quede en verde: **Open 3D Viewer** (visor de Tiny Tapeout), vista 2D y *artifacts*.

En el visor: la tecla **1** oculta decaps, tap cells y fills; la tecla **2** quita conexiones extra. Al hacer clic en el número junto a una celda se ve esa celda sola en 3D.

---

**Referencia:** Tutorial 03 — RTL2GDS using Open Source EDA Tools (OnChip, Dic. 2025).
