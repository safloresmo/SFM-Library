# SFM Library - Librería KiCad

Librería personal de componentes electrónicos para KiCad 10, organizada por categoría.

## Contenido

- **Símbolos esquemáticos** (`.kicad_sym`)
- **Footprints/Huellas PCB** (`.pretty`)
- **Modelos 3D** (`.3dshapes`)
- **Design Blocks** (`.kicad_blocks`) - KiCad 10+

---

## Instalación

### Requisitos
- **KiCad 10.0 o superior**
- **Windows, Linux o macOS**

---

### Paso 1: Descargar la librería

**Con Git (recomendado):**
```bash
cd ~/Documents/KiCad/
git clone https://github.com/safloresmo/SFM-Library.git
```

**Descarga manual:**
1. Descargar ZIP desde [GitHub - SFM-Library](https://github.com/safloresmo/SFM-Library)
2. Extraer en: `C:\Users\[TuUsuario]\Documents\KiCad\SFM-Library`

---

### Paso 2: Configurar variable de entorno en KiCad

1. Abrir **KiCad**
2. Ir a **Preferencias → Configurar rutas...**
3. Agregar:

| Nombre | Ruta |
|--------|------|
| `SFM` | `C:\Users\[TuUsuario]\Documents\KiCad\SFM-Library` |

---

### Paso 3: Agregar librerías de símbolos

1. **Preferencias → Gestionar bibliotecas de símbolos...**
2. Pestaña **"Bibliotecas globales"** → botón **[+]**

| Apodo | Ruta |
|-------|------|
| `SFM` | `${SFM}/SFM.kicad_sym` |
| `SFM_ICs` | `${SFM}/SFM_ICs.kicad_sym` |
| `SFM_Modules` | `${SFM}/SFM_Modules.kicad_sym` |
| `SFM_WiFi_Modules` | `${SFM}/SFM_WiFi_Modules.kicad_sym` |
| `SFM_Microcontrollers` | `${SFM}/SFM_Microcontrollers_(MCU_MPU_SOC).kicad_sym` |
| `SFM_Connectors` | `${SFM}/SFM_Connectors.kicad_sym` |
| `SFM_Diodes` | `${SFM}/SFM_Diodes.kicad_sym` |
| `SFM_Inductors` | `${SFM}/SFM_Inductors.kicad_sym` |

---

### Paso 4: Agregar librería de footprints

1. **Preferencias → Administrar bibliotecas de huellas...**
2. Pestaña **"Bibliotecas globales"** → botón **[+]**

| Apodo | Ruta |
|-------|------|
| `SFM` | `${SFM}/SFM.pretty` |

---

### Paso 5: Agregar Design Blocks (KiCad 10+)

1. **Preferencias → Manage Design Block Libraries...**
2. Pestaña **"Bibliotecas globales"** → botón **[+]**

| Apodo | Ruta |
|-------|------|
| `SFM` | `${SFM}/SFM.kicad_blocks` |

---

### Paso 6: Verificar la instalación

**Símbolos:**
1. Editor de Esquemáticos → Tecla `A`
2. Buscar `SFM` → deberías ver todos los símbolos

**Footprints:**
1. Editor de PCB → Agregar huella
2. Buscar `SFM` → deberías ver todos los footprints

**Design Blocks:**
1. Editor de Esquemáticos → Ver → Paneles → Design Blocks
2. Buscar `SFM`

---

## Estructura

```
SFM-Library/
├── README.md
├── LICENSE
├── SFM.kicad_sym
├── SFM_ICs.kicad_sym
├── SFM_Modules.kicad_sym
├── SFM_WiFi_Modules.kicad_sym
├── SFM_Microcontrollers_(MCU_MPU_SOC).kicad_sym
├── SFM_Connectors.kicad_sym
├── SFM_Diodes.kicad_sym
├── SFM_Inductors.kicad_sym
├── SFM_Graficos.kicad_sym
├── SFM.pretty/        ← Footprints
├── SFM.3dshapes/      ← Modelos 3D
└── SFM.kicad_blocks/  ← Design Blocks
```

---

## Solución de problemas

**Símbolos no encontrados:**
- Verificar que la variable `SFM` esté configurada correctamente en rutas
- Reiniciar KiCad

**Modelos 3D no aparecen:**
- Verificar que `${SFM}` apunte a la carpeta correcta
- Los modelos se cargan desde `${SFM}/SFM.3dshapes/`

**Design Blocks no visibles:**
- Requiere KiCad 10+
- Activar panel: Ver → Paneles → Design Blocks

---

## Actualizar

```bash
cd ~/Documents/KiCad/SFM-Library
git pull
```

---

## Licencia

[MIT License](LICENSE) - Copyright © 2026 safloresmo
