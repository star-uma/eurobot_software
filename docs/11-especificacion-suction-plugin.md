# 11 - Plugin de succión para Gazebo Ignition (attach/detach de la ventosa)

## 1. Contexto y objetivo
- **Problema que resuelve:** Permitir que la ventosa (`suction_cup_link`) agarre y suelte físicamente una caja en Gazebo Ignition, mediante la creación y eliminación de un joint fijo entre `suction_cup_link` y el link de la caja más cercana.
- **Entorno de ejecución:** ☐ Simulación ☐ Robot real ☒ Solo simulación (Gazebo Ignition)
- **Nodos existentes afectados:** `suction_controller` (paquete `eurobot_software_xbox`).
- **Nodos nuevos que crea:** Ninguno (es un plugin de Gazebo, no un nodo ROS 2).
- **Sim-to-real:** El plugin solo afecta a la simulación. En el robot real, la misma orden `/suction_cmd` activa una electroválvula sin necesidad de plugin.

## 2. Requisitos funcionales
| ID | Requisito | Prioridad | Estado |
|----|-----------|-----------|--------|
| SP-001 | Crear un plugin C++ de Gazebo Ignition que se cargue al iniciar el mundo. | Alta | ✅ Funciona |
| SP-002 | El plugin debe escuchar órdenes de activar/desactivar succión vía topic de Ignition. | Alta | ✅ Funciona |
| SP-003 | Al activar: crear un joint fijo entre `suction_cup_link` y el link de la caja más cercana. | Alta | ✅ Funciona |
| SP-004 | Al desactivar: eliminar el joint fijo creado. | Alta | ✅ Funciona |
| SP-005 | El plugin debe compilar como librería compartida (`.so`) cargable por Gazebo Ignition. | Alta | ✅ Funciona |
| SP-006 | Debe integrarse con el nodo `suction_controller` vía `/suction_cmd` (ROS 2 `std_msgs/Bool`). | Alta | ✅ Funciona |

## 3. Interfaces ROS 2 y Gazebo Ignition

### Topics ROS 2
| Topic | Tipo | Publicador | Suscriptor | Descripción |
|-------|------|------------|------------|-------------|
| `/suction_cmd` | `std_msgs/Bool` | `xbox_teleop_node` | `suction_controller` + `parameter_bridge` | Comando de activar/desactivar ventosa |
| `/suction_state` | `std_msgs/Bool` | `suction_controller` | — | Estado lógico actual de la ventosa |

### Bridge ROS 2 ↔ Gazebo Ignition
El plugin de Gazebo Ignition no habla ROS 2 nativamente. El `sim.launch.py` incluye:

| Dirección | Topic Ignition | Tipo Ignition | Topic ROS 2 | Tipo ROS 2 | Argumento del bridge |
|-----------|---------------|---------------|-------------|------------|----------------------|
| ROS 2 → Ignition | `/suction_cmd` | `ignition.msgs.Boolean` | `/suction_cmd` | `std_msgs/Bool` | `/suction_cmd@std_msgs/msg/Bool]ignition.msgs.Boolean` |

El plugin se suscribe directamente al topic de Ignition `/suction_cmd`. El nodo `suction_controller` mantiene el estado lógico y publica `/suction_state`; el attach/detach físico lo ejecuta el plugin.

> ⚠️ Para probar comandos sueltos con `ros2 topic pub --once`, esperar ~1–2 s entre publicaciones. Un nodo efímero puede publicar antes de completar el descubrimiento con el bridge y el mensaje se pierde (no es un fallo del bridge).

### Parámetros del plugin (vía SDF)
| Parámetro SDF | Tipo | Valor por defecto | Descripción |
|---------------|------|-------------------|-------------|
| `suction_link` | string | `elevator_carriage_link` | Nombre del link del robot al que se une la caja |
| `caja_link` | string | `link` | Nombre del link dentro de cada modelo de caja |
| `control_topic` | string | `/suction_cmd` | Topic de Ignition para recibir órdenes |
| `num_cajas` | int | `30` | Número de cajas a considerar (`caja_1` … `caja_30`) |
| `max_distance` | double | `0.40` | Distancia máxima (m) entre el link y la caja para engancharla |

## 4. Diseño

### 4.1 Arquitectura del plugin
```
+-------------------+      ROS 2      +---------------------+   parameter_bridge   +-------------------+
| xbox_teleop_node | --/suction_cmd-->| suction_controller | --/suction_cmd------>| suction_plugin  |
| (botón A)         |  std_msgs/Bool | (estado lógico)      |  ignition.msgs.Bool | (Gazebo Ignition) |
+-------------------+                +---------------------+                      +-------------------+
                                                                                           |
                                                                                           | Crea/elimina
                                                                                           | DetachableJoint("fixed")
                                                                                           v
                                                                                  +-------------------+
                                                                                  | elevator_carriage |
                                                                                  | _link (ventosa)   |
                                                                                  +-------+-----------+
                                                                                          |
                                                                                  +--------v-----------+
                                                                                  | caja_N::link       |
                                                                                  +--------------------+
```

### 4.2 Flujo de datos
1. Usuario pulsa botón A en el mando Xbox.
2. `xbox_teleop_node` detecta flanco y publica `/suction_cmd` (`std_msgs/Bool`).
3. `parameter_bridge` convierte el mensaje a `ignition.msgs.Boolean` en `/suction_cmd`.
4. El plugin recibe la orden en su callback y la procesa en `PreUpdate`.
5. Con `true`: busca la caja `caja_1..caja_30` más cercana dentro de `max_distance` y crea un `components::DetachableJoint({suction_link, caja_link, "fixed"})`.
6. Con `false`: elimina la entidad del joint detachable (`RequestRemoveEntity`), y el sistema de físicas suelta la caja.
7. La caja se mueve físicamente junto con la ventosa (attach) o se suelta (detach).

### 4.3 Estructura del código C++
```
eurobot_software_simulacion/
├── src/
│   └── suction_plugin.cpp      ← Implementación del plugin
├── include/
│   └── suction_plugin.hpp      ← Cabecera del plugin
├── CMakeLists.txt              ← Compilación contra librerías de Ignition
├── package.xml                 ← Dependencias de Ignition
└── worlds/
    └── eurobot.sdf             ← Se añade el <plugin> aquí
```

Clase principal: `SuctionPlugin`, que hereda de `ignition::gazebo::System` e implementa
`ISystemConfigure` y `ISystemPreUpdate`.

Mecanismo de agarre: se usa el componente oficial
`ignition::gazebo::components::DetachableJoint({parentLink, childLink, "fixed"})`,
el mismo que emplea el sistema `DetachableJoint` de Gazebo Sim. La entidad se elimina
con `EntityComponentManager::RequestRemoveEntity`.

### 4.4 Carga en el SDF
En `worlds/eurobot.sdf`, dentro de `<world>`:

```xml
<plugin filename="suction_plugin" name="ignition::gazebo::SuctionPlugin">
  <suction_link>elevator_carriage_link</suction_link>
  <caja_link>link</caja_link>
  <control_topic>/suction_cmd</control_topic>
  <num_cajas>30</num_cajas>
  <max_distance>0.40</max_distance>
</plugin>
```

El `filename` se resuelve con `FindSharedLibrary`, por lo que basta `suction_plugin`
si el directorio está en `IGN_GAZEBO_SYSTEM_PLUGIN_PATH`. `sim.launch.py` añade
`install/.../lib/eurobot_software_simulacion` a `IGN_GAZEBO_SYSTEM_PLUGIN_PATH` y a
`GZ_SIM_SYSTEM_PLUGIN_PATH`.

### 4.5 Fixed joint lumping (decisión de diseño)
Gazebo fusiona los links unidos por un joint fijo al convertir URDF → SDF
(*fixed joint lumping*). Por eso `suction_cup_link` no existe como entidad independiente
en Gazebo. En lugar de forzar `preserveFixedJoint` (que añade un joint fijo extra al
robot y provoca tirones al mover), el plugin usa **`elevator_carriage_link`** como link
de referencia. Ese link sí existe como entidad y es el cuerpo rígido que contiene la
ventosa fusionada. El `DetachableJoint` fijo mantiene la caja en la posición relativa en
la que estaba al activar la succión, por lo que el resultado visual es el mismo.

## 5. Archivos afectados

### Creados
- `eurobot_ws/src/eurobot_software_simulacion/src/suction_plugin.cpp`
- `eurobot_ws/src/eurobot_software_simulacion/include/suction_plugin.hpp`
- `docs/11-especificacion-suction-plugin.md`

### Modificados
- `eurobot_ws/src/eurobot_software_simulacion/CMakeLists.txt` → compilación del plugin C++ contra `ignition-gazebo6`, `ignition-msgs8`, `ignition-transport11`, `ignition-plugin1`.
- `eurobot_ws/src/eurobot_software_simulacion/package.xml` → dependencias `libignition-*-dev`.
- `eurobot_ws/src/eurobot_software_simulacion/worlds/eurobot.sdf` → bloque `<plugin>`.
- `eurobot_ws/src/eurobot_software_simulacion/launch/sim.launch.py` → variables de entorno del plugin y bridge ROS→GZ.
- `docs/08-estado-avance.md` → estado de attach/detach físico actualizado.
- `docs/09-especificacion-xbox.md` → referencia al plugin para attach físico en Gazebo.

### NO tocar
- `eurobot_software_xbox/xbox_teleop.py` (ya funciona, publica `/suction_cmd`).
- `eurobot_software_xbox/suction_controller.py` (estado lógico y `/suction_state`).

## 6. Criterios de aceptación
- [x] El plugin compila como librería compartida (`.so`) sin errores.
- [x] Gazebo carga el plugin al iniciar el mundo (`Loaded system [ignition::gazebo::SuctionPlugin]`).
- [x] Al publicar `/suction_cmd` con `true`, se crea el joint fijo con la caja más cercana.
- [x] Al publicar `/suction_cmd` con `false`, se elimina el joint (`Detaching joint [...]`).
- [x] La caja se mueve físicamente con el robot tras el attach (validado en Gazebo).
- [x] El nodo `suction_controller` sigue funcionando sin cambios en simulación.

## 7. Notas para la IA
- **Versión de Ignition:** Gazebo Sim 6.17.1 (Fortress). Librerías `ignition-gazebo6`, `ignition-msgs8`, `ignition-transport11`, `ignition-plugin1`.
- **Namespaces de C++:** `ignition::gazebo`, `ignition::msgs`, `ignition::transport`.
- **Creación de joint:** usar `components::DetachableJoint({parentLinkEntity, childLinkEntity, "fixed"})` y `RequestRemoveEntity` para soltar. No usar `JointType`/`ParentLinkName`.
- **Poses:** `components::Pose` es local; para distancias reales usar `ignition::gazebo::worldPose(entity, ecm)`.
- **Detección de caja:** recorre `caja_i` con `i = 1..num_cajas`, obtiene `link` de cada modelo y elige el de menor distancia dentro de `max_distance`.
- **Lumping:** Gazebo fusiona `suction_cup_link` dentro de `elevator_carriage_link` al convertir URDF → SDF. El plugin usa `elevator_carriage_link` como link de referencia para evitar añadir un joint fijo extra (que provocaría tirones). No volver a añadir `preserveFixedJoint`.
- **Verificación del plugin:** `ign plugin -i -p install/eurobot_software_simulacion/lib/eurobot_software_simulacion/libsuction_plugin.so`.
- **Logs:** `ignmsg` se oculta a verbosidad por defecto; usar `-v 4` en `gz_args` para depurar.
- **Sim-to-real:** el plugin solo existe en simulación. En el robot real, `/suction_cmd` activa la electroválvula directamente.
- **Compilación:** el plugin se compila como `SHARED` en CMakeLists.txt para que Gazebo lo encuentre con `filename="suction_plugin"`.
