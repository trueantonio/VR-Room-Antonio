# VR Room Antonio

Proyecto de realidad virtual desarrollado en **Unity 6** con **XR Interaction Toolkit**. Incluye una escena principal de sala/entorno VR y tres prototipos de retos (arquitectura, pintura 3D y entrenamiento), cada uno en versión *Broken* (ejercicio) y *Fixed* (solución).

![Unity](https://img.shields.io/badge/Unity-6000.3.23f1-000000?logo=unity&logoColor=white)
![URP](https://img.shields.io/badge/Render-URP%2017.3-4B8BBE)
![XR](https://img.shields.io/badge/XR%20Interaction%20Toolkit-3.3.2-1a73e8)
![Platform](https://img.shields.io/badge/VR-OpenXR%20%7C%20Oculus%20%7C%20OpenVR-9146FF)

---

## Contenido

### Escena principal

| Escena | Descripción |
| --- | --- |
| `Assets/Scenes/Antonio Room.unity` | Entorno principal en VR con `XR Origin (VR)`, mandos con *ray interactors* y interacción por manos. |

### Retos

Cada reto tiene una escena de ejercicio y su solución de referencia:

| Reto | Ejercicio | Solución |
| --- | --- | --- |
| **01 · Arquitectura** | `Challenges/01_Architecture/Scenes/Architecture_Prototype_Broken.unity` | `..._Fixed.unity` |
| **02 · Pintura 3D** | `Challenges/02_3DPainting/Scenes/3DPainting_Prototype_Broken.unity` | `..._Fixed.unity` |
| **03 · Entrenamiento** | `Challenges/03_Training/Scenes/Training_Prototype_Broken.unity` | `..._Fixed.unity` |

Recursos incluidos: prefabs de la casa y el terreno (Arquitectura), formas y *trail* de pintura (Pintura 3D) y almacén con cajas, botones, palancas y joysticks (Entrenamiento).

### Librería del curso

`Assets/_Course Library/` contiene los recursos base del curso *Create with VR* de Unity: materiales, fuentes, audio, prefabs, scripts y escenas de ejemplo (`ModernRoom_Sample.unity`).

---

## Requisitos

- **Unity 6** — versión `6000.3.23f1` (o una compatible de la misma rama)
- Módulos de Unity Hub:
  - *Android Build Support* (si compilas para Meta Quest)
  - *Windows Build Support (IL2CPP)* (si compilas para PC VR)
- Casco VR o el **XR Device Simulator** incluido para probar sin casco

### Paquetes principales

| Paquete | Versión |
| --- | --- |
| Universal Render Pipeline (URP) | 17.3.0 |
| XR Interaction Toolkit | 3.3.2 |
| XR Plug-in Management | 4.6.1 |
| OpenXR Plugin | 1.16.1 |
| Oculus XR Plugin | 4.5.4 |
| Input System | Nuevo Input System |
| ProBuilder | 6.1.2 |

Todos se resuelven automáticamente desde `Packages/manifest.json` al abrir el proyecto.

---

## Cómo abrirlo

1. Clona el repositorio:
   ```bash
   git clone https://github.com/trueantonio/VR-Room-Antonio.git
   ```
2. En **Unity Hub** → *Add* → selecciona la carpeta del proyecto.
3. Ábrelo con Unity `6000.3.23f1`. La primera importación puede tardar varios minutos.
4. Abre `Assets/Scenes/Antonio Room.unity` desde la ventana *Project*.

> Las carpetas `Library/`, `Logs/`, `Temp/` y `UserSettings/` están excluidas del repositorio: Unity las regenera al abrir el proyecto.

---

## Cómo ejecutarlo

### En PC con casco (OpenXR / Oculus / OpenVR)

1. Conecta el casco (Quest Link, SteamVR, etc.).
2. Ve a **Edit → Project Settings → XR Plug-in Management** y activa el proveedor correspondiente en la pestaña *Standalone*.
3. Pulsa **Play** en el editor o compila con **File → Build Profiles**.

### Sin casco (XR Device Simulator)

1. En la jerarquía de la escena, localiza el `XR Origin (VR)`.
2. Activa el objeto **XR Device Simulator** (o añade el prefab desde `Assets/Samples/XR Interaction Toolkit/3.1.3/XR Device Simulator/`).
3. Pulsa **Play** y usa el teclado/ratón para mover la cámara y simular los mandos.

### Compilar para Meta Quest (Android)

1. **File → Build Profiles** → selecciona *Android* y pulsa *Switch Platform*.
2. En **Project Settings → XR Plug-in Management → Android**, activa el proveedor **Oculus** u **OpenXR**.
3. Configura el *package name* en **Player Settings** y compila el `.apk` para instalarlo con `adb install`.

---

## Controles

- **Ray interactor**: apunta y pulsa *Select* (gatillo) para interactuar a distancia.
- **Interacción directa**: acerca la mano al objeto para agarrarlo o pulsarlo.
- **Teletransporte**: apunta al suelo con el rayo y pulsa *Select* en un ancla de teletransporte.
- **UI**: usa el rayo sobre los paneles y pulsa *UI Press*.

---

## Estructura del proyecto

```
VR Room Antonio/
├── Assets/
│   ├── Scenes/                 # Escena principal (Antonio Room)
│   ├── Challenges/             # Retos 01, 02 y 03 (Broken / Fixed)
│   ├── XR/                     # Loaders y ajustes de XR Plug-in Management
│   ├── Settings/               # URP y ajustes de render
│   ├── _Course Library/        # Recursos del curso Create with VR
│   └── Samples/                # Samples del XR Interaction Toolkit
├── Packages/                   # manifest.json y lock de paquetes
├── ProjectSettings/            # Configuración del proyecto
└── .gitignore                  # Ignora carpetas generadas por Unity
```

---

## Créditos

- Recursos y scripts base: curso **Create with VR** de Unity.
- Interacciones y muestras: **XR Interaction Toolkit** de Unity.

---

## Licencia

Proyecto personal con fines educativos. Los recursos de terceros (Unity *Create with VR*, XR Interaction Toolkit Samples) mantienen sus licencias originales.
