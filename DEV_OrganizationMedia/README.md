# 📁 Explorador Visual de Imágenes con Organización Automática

Este proyecto es una **aplicación de escritorio** en Python (Tkinter) que funciona como un explorador de archivos especializado en imágenes, con capacidades de **arrastre de miniaturas**, **renombrado masivo**, **comparación por similitud (SSIM)** y **organización automática** en carpetas.

Contiene una versión funcional en la raíz y una refactorización modular sin terminar en `six_commit/`. El objetivo principal es proporcionar una herramienta visual para gestionar colecciones de imágenes, agrupar las visualmente similares y mantener los archivos ordenados.

---

## 🎯 Propósito del Proyecto

- Visualizar miniaturas de imágenes en paneles desplazables.
- Arrastrar y soltar imágenes entre paneles (organización manual).
- Renombrar archivos según el nombre de la carpeta contenedora.
- **Comparar imágenes** mediante el índice de similitud estructural (SSIM) para agrupar automáticamente las que sean muy parecidas.
- Ordenar recursivamente una carpeta: mover imágenes similares a subcarpetas, renombrar y luego extraer todo a la raíz.
- Ofrecer una interfaz modular donde se puedan añadir/eliminar paneles (contenedores) para trabajar con varias carpetas a la vez.

---

## 🧱 Estructura del Repositorio

El proyecto contiene la aplicación y varios scripts en la raíz, y la carpeta `six_commit/`. A continuación se detalla cada parte.

### 📂 Raíz (archivos principales)

| Archivo | Descripción |
|---------|-------------|
| `VisualExplorer.py` | Punto de entrada principal (aplicación con dos paneles izquierdo/derecho). |
| `VisualExplorerPad1.py` | Componente: panel izquierdo (thumbnail canvas vertical, drag & drop básico). |
| `VisualExplorerPad2.py` | Componente: panel derecho (canvas horizontal, observador de cambios, botones avanzados). |
| `myFunctions.py` | Clases con funciones reutilizables: `tkFunctions` (grid, thumbnails) y `sysFunctions` (archivos, observador). |
| `constants.py` | Constantes como `THUMBNAIL_SIZE`, `EXAMPLE_FOLDER_PATH`. |
| `Script1.py` y `Script2.py` | Scripts autónomos de organización (sin GUI) – versiones diferentes del algoritmo de ordenamiento. |
| `ScriptCompareMulti.py` | Versión del algoritmo con paralelización (`multiprocessing`) y uso de GPU via `cupy`. |

### 📂 `six_commit/` (refactorización modular de la GUI, incompleta)

Aquí se encuentra el **último desarrollo** de la interfaz gráfica, separada en módulos:

| Archivo | Rol |
|---------|-----|
| `app.py` | Aplicación principal que usa `FunctionFrameV1`, `ButtonPadToggle` y `ScrollableCanvasVertical`. |
| `buttonpads.py` | Paneles de botones (`ButtonPadV1`, `ButtonPadV2`, `ButtonPadToggle`). |
| `functionalframes.py` | Marcos funcionales que combinan botones y canvas de miniaturas (`FunctionalFrameV1`, `FunctionalFrameV2`, `FunctionalFrameV2Dinamic`). |
| `scrollbars.py` | Implementación de canvas desplazables (vertical, horizontal, ambos) y `ThumbnailScrollableCanvas...`. |
| `myFunctions.py` (copia) | Similar al de la raíz. |
| `constants.py` (copia) | Igual al de la raíz. |

> ⚠️ **Es la versión más modularizada, pero hoy no arranca:** `app.py` y `functionalframes.py` importan desde `VisualExplorerPad1`, que no está en esta carpeta. Las clases que necesitan están en `scrollbars.py`.

## 🔧 Componentes Clave y su Funcionamiento

### 1. Gestión de miniaturas (`myFunctions.py` / `scrollbars.py`)

- `generate_thumbnail_dict`: Redimensiona imágenes usando Pillow.
- `generate_thumbnail_label_dict`: Crea labels de Tkinter con la imagen y el nombre.
- `ScrollableCanvasVertical / Horizontal`: Canvas con scroll que recoloca automáticamente los widgets al cambiar el tamaño de la ventana (diseño fluido).

### 2. Arrastre y proyección (`VisualExplorerPad1`, `VisualExplorerPad2`)

- Al hacer clic en una miniatura se crea un **label duplicado** flotante.
- Se mueve con el ratón (`B1-Motion`).
- Al soltar, se detecta el widget destino y se ejecuta una función callback (`function_on_proyection`).

### 3. Observador de cambios (`watchdog`)

- Las clases `ChangeHandler` (en `VisualExplorerPad2`, `functionalframes.py`) monitorizan la carpeta y refrescan la vista automáticamente al añadir/eliminar/modificar archivos.

### 4. Ordenamiento automático por similitud (`Script1.py`, `Script2.py`, `ScriptCompareMulti.py`)

- Usa **SSIM** (de `skimage.metrics`) para comparar imágenes.
- Reduce resolución a 512px máximo y opcionalmente voltea horizontalmente para detectar imágenes espejo.
- Agrupa imágenes con similitud > 0.85 en una subcarpeta, luego procesa recursivamente las restantes.
- Renombra todos los archivos con el formato `nombre_carpeta_indice.ext`.
- Finalmente mueve todo a la carpeta principal y elimina subcarpetas vacías.
- `ScriptCompareMulti.py` intenta usar `multiprocessing` y `cupy` (GPU) para acelerar, pero está menos depurado.

### 5. Arquitectura de la GUI final (en `six_commit/` y archivos raíz)

- **MainApp** (en `VisualExplorer.py` o `app.py`) divide la ventana en dos columnas:
  - Izquierda: `VisualExplorerV1` – panel para seleccionar carpeta y ver miniaturas verticales.
  - Derecha: `VisualExplorerV3` – contenedor dinámico que puede albergar múltiples `VisualExplorerV2` (paneles independientes).
- Cada panel tiene su propio `ButtonPad` (seleccionar carpeta, renombrar, eliminar contenedor) y su `ScrollableCanvas`.
- Los paneles se pueden añadir/eliminar dinámicamente.

---

## 🚀 Cómo ejecutar la aplicación actual

### Dependencias necesarias

Instalar con pip:

```bash
pip install pillow watchdog scikit-image opencv-python
```

Opcional (aceleración GPU): `cupy` (requiere CUDA).

### Ejecución

Desde esta carpeta:

```bash
python VisualExplorer.py
```

> `six_commit/app.py` todavía no se puede ejecutar: antes hay que corregir sus imports (ver la sección de `six_commit/`).

### Script de ordenamiento automático (sin GUI)

```bash
python Script2.py   # o Script1.py
```

Selecciona una carpeta y automáticamente la organiza en subcarpetas según similitud, renombra y aplana.

---

## 🔮 Posibles mejoras y líneas de desarrollo futuro

- **Unificar las dos bases de código** (raíz vs `six_commit`) – actualmente hay duplicación.
- **Completar el callback de soltar** (`function_on_proyection`) para que realmente mueva los archivos entre carpetas (actualmente solo imprime).
- **Integrar el algoritmo de ordenamiento SSIM** dentro de la interfaz gráfica, para que el usuario pueda lanzarlo con un botón.
- **Añadir progreso visual** durante el análisis de similitud (barras de progreso).
- **Soporte para más formatos** (RAW, HEIC).
- **Mejorar el rendimiento** con caché de miniaturas y comparaciones asíncronas.
- **Añadir etiquetas y búsqueda por metadatos** (fecha, tamaño, etc.).
- **Corregir los imports de `six_commit/`** para que tomen las clases desde `scrollbars.py`.

---

## 📝 Notas adicionales

- El proyecto fue desarrollado originalmente en Windows (rutas con `C:\\Users\\...`). Si se usa en Linux/Mac, ajustar las rutas de ejemplo o usar `os.path.join`.
- El arrastre entre paneles aún **no está completamente implementado** (falta mover el archivo físico). Esa es una de las tareas pendientes principales.
- El algoritmo SSIM puede ser lento con muchas imágenes; la versión `ScriptCompareMulti.py` intenta acelerarlo pero puede tener errores.

---

## 📄 Licencia

Este proyecto es de uso personal y educativo. No se incluye una licencia explícita, por lo que se recomienda contactar al autor original (si lo conoces) para cualquier redistribución.