# Arquitectura

El mod tiene tres piezas:

1. **El mod Fabric** (`fabric/`, Java 25): se engancha al renderizador Vulkan de Minecraft 26.3, gestiona la configuración y las teclas y decide qué hacer en cada fotograma.
2. **La biblioteca nativa** `fsr4linux.dll` (`native/src/`, C++20, MSVC): trabaja dentro del proceso de Minecraft con el mismo `VkDevice`. Prepara las entradas de FSR, comparte texturas con el helper y ejecuta el Frame Generation ×3/×4 propio. Java la llama por **FFM (Panama)**, sin JNI. Conserva el nombre de la versión Linux de la que procede.
3. **El helper** `fsr4_bridge.exe` (`native/backends/fsr4/bridge/`): un proceso D3D12 que carga las DLL **oficiales** de AMD FidelityFX y ejecuta FSR 4.1 y AMD Frame Generation ×2.

Además, el **jar todo en uno** incluye la configuración de rendimiento medida y varios mods de terceros sin modificar (ver `THIRD_PARTY_LICENSES/`).

```
 Minecraft (JVM, Vulkan)                              proceso aparte (D3D12)
┌──────────────────────────────────────────┐        ┌──────────────────────────────────┐
│ SugarSvPreLaunch (instala runtime/ajustes)│       │ fsr4_bridge.exe                  │
│ mixins → FsrRuntime ── UpscaleController │        │  ├─ valida cada petición          │
│              │ FFM (Fsr4Native)          │ memoria│  ├─ D3D12                         │
│              ▼                           │ compar-│  └─ amd_fidelityfx_*_dx12.dll     │
│ fsr4linux.dll                            │ tida   │       FSR 4.1 / FG ×2             │
│  ├─ prep_pass   (profundidad, vectores)  │◄──────►│                                   │
│  ├─ gpu_bridge  (handles D3D12 con nombre│ IPC    └──────────────────────────────────┘
│  │               → importados en Vulkan) │◄═════► recursos de GPU compartidos
│  ├─ bridge_client (protocolo fsr4_ipc.h) │
│  └─ fgx3_pass   (FG ×3/×4 propio)        │
└──────────────────────────────────────────┘
```

## Mod Fabric (`fabric/src/`)

### `main/java/dev/fsr4mc/`
| Clase | Función |
|---|---|
| `SugarSvPreLaunch` | Se ejecuta antes de que Minecraft lea `options.txt`. Instala el runtime nativo incluido en el jar (con manifiesto SHA-256) en `config/fsr4mc-runtime` y, en el primer arranque, aplica la configuración medida (backend Vulkan, VSync, FSR 4.1 Quality + FG ×2, Aetherium…). |
| `core/UpscaleController` | Estado visible para el usuario. Las teclas solo *piden* cambios; se aplican en el límite de fotograma, en el hilo de render y tras `GpuSync.waitForGpuIdle()`. Si algo falla, restaura la configuración anterior (rollback). |
| `core/Fsr4Config`, `QualityMode`, `FgPacingPolicy` | Configuración persistente (`config/fsr4mc.json`), modos de calidad y ritmo del FG. |
| `core/ProviderFallback`, `GpuCompatibility` | Elección de proveedor y detección de arquitectura. |
| `core/LegacyMigration` | Migración desde el id antiguo `fsr4linux` (configuración y teclas). |
| `core/UpscalerBackend`, `Backend*`, `FgStats`, `MetricStats`, `Notification` | Interfaz de backends, estados, métricas y avisos. |

### `client/java/dev/fsr4mc/client/`
| Clase | Función |
|---|---|
| `Fsr4McClient` | Punto de entrada del cliente: teclas (F6–F10), HUD y ciclo de vida. |
| `FsrRuntime` | El núcleo en Java. Arranca el helper de forma asíncrona, crea los recursos, calcula matrices con *jitter*, encadena prep → FSR → presentación y gestiona FG ×2 o ×3/×4. |
| `FsrBootstrap` | Localiza o prepara el runtime (biblioteca, helper y DLL de AMD). |
| `BridgeBackend`, `nativ/Fsr4Native` | Backend que habla con el helper y binding FFM de `native/include/fsr4_capi.h`. |
| `BatchPresent` | Presentación en lote para FG ×3: todo el trabajo de GPU de un fotograma en el único submit de Minecraft y los `vkQueuePresentKHR` en orden. |
| `AetheriumBridge` + `mixin/AetheriumRenderScaleMixin` | Con shaders de Aetherium a escala reducida, cambia su reescalado final (FSR 1) por FSR 4.1. Solo usa reflexión y nunca modifica el jar de Aetherium. |
| `EntityMotion`, `ParticleMotion` | Vectores de movimiento por entidad (traslación + giro) y por partícula. |
| `FsrHud`, `FsrSettingsScreen`, `VulkanCaps`, `PresentProbe`, `TestHarness` | HUD, menú F6, capacidades Vulkan, sondas y pruebas automatizadas en juego. |
| `mixin/` | Enganches en `GameRenderer`, `Minecraft`, el cielo, partículas y el backend Vulkan. |

## Biblioteca nativa (`native/`)

| Archivo | Función |
|---|---|
| `include/fsr4_capi.h` | API C que consume Java. Handles opacos; todo se llama desde el hilo de render excepto `fsr4_bridge_start`. |
| `include/fsr4_ipc.h` | Protocolo versionado de memoria compartida entre la biblioteca y el helper: un productor y un consumidor por sentido, una petición en vuelo, atómicos acquire/release. |
| `src/bridge_client.cpp` | Lanza el helper, envía peticiones y espera respuestas. |
| `src/gpu_bridge.cpp` | Comparte memoria de GPU sin copias. En Windows el helper publica cada recurso D3D12 compartido con un nombre, esta biblioteca lo abre y Vulkan importa el handle. Incluye un autotest por CRC y un fence compartido. También contiene la ruta Linux heredada (dma-buf). |
| `src/prep_pass.cpp` | Compute shader que prepara profundidad y vectores de movimiento para FSR. |
| `src/fgx3_pass.cpp` | Frame Generation ×3/×4 propio, sin código de AMD. |
| `src/fsr4_capi.cpp` | Implementación de la API C. |
| `generated/` | SPIR-V de los shaders embebido como cabeceras. |
| `backends/fsr4/bridge/fsr4_bridge.cpp` | El helper. Valida cada petición, llama al loader y al upscaler oficiales de AMD (proveedor verificado con `ffxQuery`) y nunca cambia de proveedor en silencio. |
| `backends/fsr4/probe/` | Experimentos y sondas (no se usan en el mod). |

## Un fotograma con FSR activo

1. Minecraft dibuja el mundo a resolución reducida con *jitter* en la proyección (`GameRendererMixin` y `FsrRuntime`).
2. `prep_pass` genera profundidad y vectores de movimiento en imágenes compartidas con el helper.
3. `bridge_client` publica la petición en la memoria compartida y señala el fence compartido.
4. `fsr4_bridge.exe` despacha FSR 4.1 en D3D12 sobre esas mismas imágenes y señala el fence.
5. Minecraft espera el fence en la GPU y copia el resultado a la swapchain.
6. Con FG ×2, el helper genera además el cuadro intermedio con AMD Frame Generation. Con FG ×3/×4, lo hace `fgx3_pass` y `BatchPresent` presenta los cuadros en orden.

## Compilación

- `scripts\windows\build.cmd` (MSVC Build Tools 2022, Vulkan-Headers, FidelityFX SDK 2.4.0 y Windows SDK): `fsr4linux.dll`, `fsr4_bridge.exe` y `win_smoke.exe`.
- `fabric\gradlew.bat allInOneJar`: jar todo en uno con el runtime nativo, las DLL de AMD y los mods incluidos.
- No hay CI: la parte nativa necesita MSVC y el SDK de AMD en Windows.

Más detalle de cada subsistema en el resto de `docs/` (por ejemplo `README_TECNICO.md`, `PRESENTATION_ARCHITECTURE.md`, `FRAME_GENERATION.md` y `WINDOWS_PORT.md`).
