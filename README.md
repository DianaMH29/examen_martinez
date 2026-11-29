# Examen final: benchmarking de paralelismo en VASP (Ruta A)

Este repositorio mide **cómo escala VASP** en el clúster **Granado** según cómo se reparte el trabajo entre procesos MPI e hilos OpenMP. Contiene los archivos de entrada, los scripts de Slurm que lanzan las corridas, los scripts de Python que las analizan y las figuras resultantes.

## Sistema

| | |
|---|---|
| Material | Monocapa Janus **Cr₂SeTeO**, 5 átomos (2 Cr, 1 Se, 1 Te, 1 O) |
| Magnetismo | Configuración **AFM** en tablero de ajedrez, espín polarizado (`ISPIN = 2`, `MAGMOM = 3 −3 0 0 0`) |
| Cálculo | *Single point* SCF sobre la geometría ya optimizada (`IBRION = -1`, `NSW = 0`) |
| Celda | a = 4.026 Å, vacío de 20 Å en z |
| Pseudopotenciales | PAW-PBE (Cr, Se, Te, O) |

### Caso base (elegido en la calibración)

| Parámetro | Valor |
|---|---|
| `ENCUT` | 400 eV |
| Malla k | 12 × 12 × 1, centrada en Γ |
| `EDIFF` | 10⁻⁶ eV |
| `NBANDS` | 48 (fijo) |
| Tiempo en 1 CPU (`T1_MIN`) | ~34 min |

`NBANDS` es fijo porque, si no, VASP lo redondea según el número de procesos y el trabajo cambiaría con `p`. Así, todas las corridas resuelven exactamente el mismo problema.

---

## Estructura del repositorio

```
examen_martinez/
├── entradas/
│   ├── base/             INCAR, KPOINTS, POSCAR del caso base
│   └── POTCAR            (no se sube a git)
├── slurm/
│   ├── checks/           verificación de afinidad e hyperthreading en el nodo
│   ├── run_vasp.slurm    job genérico que corre VASP
│   ├── config.sh         parámetros compartidos (T1_MIN, REPS, límites de tiempo)
│   └── submit_*.sh       un script de envío por tarea del examen
├── analisis/
│   ├── extraer.py        runs/ → datos/tiempos.csv
│   ├── fuerte.py         A.3: escalamiento fuerte
│   ├── hibrido_debil.py  B.1 y B.2
│   ├── precision.py      C.1 y C.2
│   └── figuras/          figuras generadas (PDF y PNG)
├── runs/                 (se crea al correr) una carpeta por corrida
├── logs/                 (se crea a mano) salida de Slurm
└── datos/                (se crea al analizar) tablas CSV
```

Cada carpeta tiene su propio README con el detalle:

| Documento | Contenido |
|---|---|
| [slurm/checks/README.md](slurm/checks/README.md) | Cómo se comprobó la topología del nodo, el hyperthreading y la afinidad |
| [slurm/README_run_vasp.md](slurm/README_run_vasp.md) | Qué hace el job genérico de VASP, paso a paso |
| [slurm/README_submits.md](slurm/README_submits.md) | Qué envía cada `submit_*.sh` y con qué parámetros |
| [analisis/README.md](analisis/README.md) | Qué calcula cada script de análisis y qué archivos genera |

---

## Tareas del examen

| Tarea | Qué se mide | Script de envío | Análisis |
|---|---|---|---|
| 0 | Calibración del caso base | `submit_calibracion.sh` | — |
| A.1 | Escalamiento fuerte, solo MPI | `submit_A1_fuerte_mpi.sh` | `fuerte.py` |
| A.1c | Control: 1 proceso MPI por núcleo físico | `submit_A1c_nucleos.sh` | `fuerte.py` |
| A.2 | Escalamiento fuerte, solo OpenMP | `submit_final.sh` | `fuerte.py` |
| A.3 | Aceleración, eficiencia, Amdahl y Karp–Flatt | — | `fuerte.py` |
| B.1 | Escalamiento débil por k-points | `submit_B1_debil.sh` | `hibrido_debil.py` |
| B.2 | Híbrido MPI × OpenMP con 24 CPUs | `submit_final.sh` | `hibrido_debil.py` |
| C.1 | Reproducibilidad de la energía según `p` | (usa A.1 y A.2) | `precision.py` |
| C.2 | Precisión contra costo (ENCUT y malla k) | `submit_final.sh` | `precision.py` |

`submit_A2_fuerte_omp.sh`, `submit_B2_hibrido.sh` y `submit_C2_precision.sh` son **versiones anteriores**. Las versiones válidas de A.2 y B.2 están en `submit_final.sh`, que usa el módulo corregido `vasp/6.3.0-gnu9-openmpV2` y `OPENBLAS_NUM_THREADS=1`.

---

## Cómo reproducirlo

Todo se lanza desde la raíz `examen_martinez/`, en el clúster.

```bash
# 0. Preparar
mkdir -p logs
cp <ruta>/POTCAR entradas/POTCAR

# 1. Verificar el nodo (opcional, ~5 min cada uno)
sbatch slurm/checks/00_verificar_afinidad.slurm
sbatch slurm/checks/01_verificar_ht.slurm

# 2. Calibrar y ajustar T1_MIN en slurm/config.sh
bash slurm/submit_calibracion.sh

# 3. Corridas
bash slurm/submit_A1_fuerte_mpi.sh
bash slurm/submit_A1c_nucleos.sh
bash slurm/submit_B1_debil.sh
bash slurm/submit_final.sh        # A.2, B.2 y C.2 en una sola cadena

# 4. Análisis (en el clúster o copiando runs/ a otra máquina)
python analisis/extraer.py
python analisis/fuerte.py
python analisis/hibrido_debil.py
python analisis/precision.py
```

Para el análisis hace falta Python 3 con `pandas`, `numpy` y `matplotlib`.

### Agregado de último momento

Al final se ampliaron `extraer.py` y `precision.py` para responder una anomalía de C.2: **ENCUT = 300 eV tardó más que 400 eV**, aunque hizo el mismo trabajo y tiene la malla FFT más pequeña.
- `extraer.py` ahora guarda también la iteración SCF más rápida y más lenta, y el tamaño de la malla FFT.
- `precision.py` agrega a la figura de C.2 un panel con el **costo por iteración contra ENCUT**.

La conclusión es que la ralentización (≈ 38 %, homogénea en todas las iteraciones) se debe probablemente a interferencia en el nodo compartido. Sin repeticiones no se puede confirmar. El detalle está en [analisis/README.md](analisis/README.md#agregado-de-último-momento-anomalía-de-encut-300).

---

## Entorno de ejecución

| | |
|---|---|
| Clúster | Granado |
| Nodo | `granado-compute-17` (los checks iniciales se hicieron en el 16) |
| Partición / reserva | `phys_fast` / `halzate_10` |
| VASP | `vasp/6.3.0-gnu9-openmpV2` (MPI + OpenMP). Comparación posible con `vasp/5.4.4-intel` |
| Lanzador | `srun --mpi=pmix --cpu-bind=cores` |
| OpenMP | `OMP_PLACES=cores`, `OMP_PROC_BIND=close`, `OPENBLAS_NUM_THREADS=1` |

**Hyperthreading:** en Granado, 1 CPU de Slurm es **1 hilo de hyperthreading**, no un núcleo físico. Así, 24 CPUs de Slurm son 12 núcleos físicos. Por eso:
- Las figuras de escalamiento fuerte se presentan con dos ejes: CPUs de Slurm y núcleos físicos.
- A.1c, B.1 y C.2 usan `--cpus-per-task=2` con 1 hilo, para que cada proceso tenga un núcleo físico completo.

---

## Figuras

Se generan en [analisis/figuras/](analisis/figuras/):

| Figura | Tarea |
|---|---|
| `fuerte_S_E` | A.3: aceleración y eficiencia con el eje en CPUs de Slurm |
| `fuerte_nucleos` | A.3: lo mismo con el eje en núcleos físicos, comparando con A.1c |
| `debil` | B.1: eficiencia débil |
| `hibrido` | B.2: tiempo de cada configuración MPI × OpenMP |
| `precision_vs_costo` | C.2: (a) error contra tiempo; (b) costo por iteración contra ENCUT, agregado de último momento |
