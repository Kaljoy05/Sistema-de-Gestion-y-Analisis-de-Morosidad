# Sistema de Gestión y Análisis de Morosidad (SIC 2026)

Herramienta modular en Python diseñada para que microcomercios venezolanos (bodegas, víveres, carnicerías, ferreterías) sustituyan el cuaderno tradicional de cuentas fiadas por un sistema con **control cambiario BCV**, **detección proactiva de morosidad**, **recordatorios de cobro por WhatsApp** y **analítica financiera automatizada**.

> **Samsung Innovation Campus (SIC) 2026 — Aula VE-B** · Proyecto desarrollado en arquitectura por capas de 6 bloques integrados.

---

## Equipo de Desarrollo

| Integrante | Usuario GitHub | Rol / Bloques |
| :--- | :--- | :--- |
| **Gregory Hernández** | `@Kaljoy05` | **Bloques 1 y 2** — Configuración global, modelos de dominio (`Movimiento`, `Cliente`, `Cartera`), validadores y excepciones |
| **Ana Ruiz** | `@Amdvrr07` | **Bloque 3** — Persistencia atómica JSON + respaldo `.bak`, dataset sintético y consulta BCV en cascada |
| **Samuel Romero** | `@Samuel` | **Bloque 4** — `OperacionesNegocio` (altas, edición de datos, cargos, abonos, liquidación y borrado lógico) |
| **Rubi Cauro** | `@rubiecg` | **Bloque 5** — `MotorRiesgo` (semáforo de riesgo, índice compuesto, ranking, búsqueda flexible y recordatorios WhatsApp) |
| **Jesús David Guerrero Rosales** | `@Jesusdgr` | **Bloque 6 e Integración** — Analítica (`Pandas`, `NumPy`, `Matplotlib`, `Seaborn`, `openpyxl`), interfaz CLI y orquestación |

---

## Funcionalidades Principales

- **Saldos anclados en USD con precisión contable (`Decimal`):** cada cargo o abono congela la triada `(monto_bs, tasa_bcv, monto_usd)`, recalculando dinámicamente el saldo pendiente en bolívares a la tasa BCV vigente.
- **Tasa BCV en cascada con respaldo offline (`src/bcv.py`):** consulta `DolarApi` (`timeout=5`, `verify=True`), respalda con `pyBCV` (timeout de 5 s en hilo controlado) y recurre automáticamente al caché local (`data/tasa_bcv.json`) si no hay conexión.
- **Persistencia blindada ante fallos (`src/write_load.py`):** escritura atómica (`.tmp` + `flush` + `os.fsync` + `os.replace`), respaldo `.bak` validado y recuperación automática (`restaurar_desde_bak()`). Ante corrupción irreparable, `main.py` detiene el arranque para evitar sobrescribir datos existentes.
- **Límite de crédito como alarma confirmable (`[s/N]`):** mantiene validación estricta en el dominio (`LimiteCreditoExcedidoError`), pero permite al comerciante autorizar un cargo sobre el límite desde consola mediante confirmación explícita (`permitir_exceder_limite`).
- **Motor de riesgo y cobro por WhatsApp (`src/services/motor_riesgo.py`):** clasifica deudores en semáforo (`Rojo`, `Amarillo`, `Verde`, `Sin Deuda`), calcula un `indice_riesgo` (0–100), ordena por 4 criterios, permite búsqueda parcial (cédula, nombre o teléfono) y genera mensajes + enlaces directos `https://wa.me/58...`.
- **Analítica financiera y exportación (`src/analytics/`):** genera en `reports/` **5 gráficos PNG** (Top deudores, Matriz de riesgo en 4 cuadrantes, Salud de cartera, Evolución temporal y Protección cambiaria BCV), un **CSV analítico** y un **libro Excel multi-hoja (`reporte_morosidad.xlsx`: `Clientes`, `Movimientos`, `KPIs`)**, con apertura automática en Windows (`os.startfile`) y frecuencia mensual (`ME`) o semanal (`W`).
- **Calidad verificada:** **47 pruebas unitarias** automatizadas (`unittest`) cubriendo los 6 bloques.

---

## Inicio Rápido

```bash
# 1. Entrar a la carpeta del proyecto
cd "Sistema de Gestión y Análisis de Morosidad"

# 2. Instalar dependencias
pip install -r requirements.txt

# 3. Ejecutar la consola interactiva (sincroniza tasa BCV al iniciar)
python main.py

# 4. Ejecutar en modo sin conexión (usa configuración y respaldo locales)
python main.py --offline

# 5. Generar automáticamente los 5 gráficos PNG, CSV y Excel en reports/
python main.py --offline --reportes --frecuencia ME

# 6. Ejecutar toda la suite de pruebas unitarias (47 tests)
python -m unittest discover -s tests -v
```

### Dependencias

`pandas`, `numpy`, `matplotlib`, `seaborn`, `openpyxl`, `requests` y `pyBCV` (sin frameworks web ni dependencias sin uso).

---

## Documentación Técnica

- [Documentación técnica completa, estructura de módulos y contratos de integración](Sistema%20de%20Gesti%C3%B3n%20y%20An%C3%A1lisis%20de%20Morosidad/README.md)

> **Nota de privacidad:** Todos los datos de ejemplo y pruebas automatizadas corresponden a registros sintéticos y anonimizados.
