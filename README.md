# Replay360 GOD Forwarder v1.0 (`58545542`)

Contenedor **GOD (Games on Demand)** sellado en SHA-1 para lanzar **Replay360** directamente desde el Dashboard oficial de Xbox 360 (**NXE / Metro**) y **Aurora** en consolas **RGH / JTAG / BadUpdate**, sin necesidad de abrir previamente un gestor de archivos.

---

## Ficha Técnica del Contenedor

| Parámetro | Valor |
| :--- | :--- |
| **Nombre en Dash (NXE / Aurora)** | `Replay360` (`0x0411` / `0x1691`) |
| **Title ID** | `58545542` (`0x0360`) |
| **Media ID** | `00000000` (`0x0354`) |
| **Content Type** | `0x00007000` (Games on Demand / STFS `LIVE`) |
| **Ruta del Ejecutable Destino** | `Hdd1:\Aplicaciones\Replay360\default.xex` (Slot stub `0x046000`) |
| **Ruta del Contenedor GOD** | `Hdd1:\Content\0000000000000000\58545542\00007000\Replay360` |
| **Icono Integrado** | PNG `64x64` (`0x171A` y `0x571A`) |
| **Tamaño Exacto** | `290,816` bytes (`0x47000`) |
| **Integridad STFS** | Bloques de datos, Top Hash (`0x0381`) y Header Hash (`0x032C`) sellados en SHA-1 |
| **SHA-256 (Binario GOD)** | `f9a9286e3ab2c9b4b803d01366a6a81d2f7858f46dab3c73ed4ee12b6b3c44ad` |

---

## Instalación en Xbox 360 (`Hdd1:\`)

El stub interno apunta a `\Device\Harddisk0\Partition1` (`Hdd1:\`), por lo que ambos componentes deben ubicarse en el disco duro interno:

1. **Contenedor GOD:** Copia la carpeta `Content` en la raíz de `Hdd1:\`:
   ```text
   Hdd1:\Content\0000000000000000\58545542\00007000\Replay360
   ```
2. **Aplicación Replay360:** Copia la carpeta completa de la aplicación en:
   ```text
   Hdd1:\Aplicaciones\Replay360\default.xex
   ```
3. **Configuración en Aurora (opcional):**
   * Escanea `Hdd1:\Aplicaciones\` (**profundidad 1**) y `Hdd1:\Content\0000000000000000\` (**profundidad 2**).
   * Si aparecen dos entradas por compartir el Title ID `58545542`, oculta la del ejecutable `.xex` (`Y -> Opciones de juego -> Ocultar`).
4. **Notas de uso y DashLaunch (`Hdd1:\launch.ini`):**
   * Mantén `liveblock = true` y `livestrong = false` en la configuración de red de DashLaunch.
   * Detén la reproducción del video con `B` antes de salir o pulsar el botón Guía.

---

## Verificación de Integridad (Linux)

```bash
sha256sum -c SHA256SUMS
```

---

*Construido y sellado con **XEX2GOD** por **MAGU-Terix**.*
