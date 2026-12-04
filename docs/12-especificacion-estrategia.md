# 12 - Estrategia autónoma (eurobot_software_estrategia)

## 1. Contexto y objetivo
- **Problema que resuelve:** Dotar al robot de un punto de partida para el control autónomo de competición, reutilizando exactamente el mismo contrato de topics que la teleoperación Xbox para que los comportamientos funcionen igual en simulación y en el robot real.
- **Entorno de ejecución:** ☐ Simulación ☐ Robot real ☒ Ambos
- **Nodos existentes afectados:** `diff_cont`, `actuator_cont`, `motor_rot_cont`, plugin de succión (`SuctionPlugin`) y `suction_controller`.
- **Nodos nuevos que crea:** `estrategia_node` (paquete `eurobot_software_estrategia`) y la clase auxiliar `RobotInterface`.

## 2. Requisitos funcionales
| ID | Requisito | Prioridad | Estado |
|----|-----------|-----------|--------|
| RF-001 | Publicar los mismos topics de control que `eurobot_software_xbox`: `/cmd_vel`, trayectorias de actuador y `/suction_cmd`. | Alta | ✅ Funciona |
| RF-002 | Suscribirse a los sensores compartidos: `/odom`, `/scan`, `/joint_states` y `/suction_state`. | Alta | ✅ Funciona |
| RF-003 | Encapsular el contrato de topics en una clase reutilizable (`RobotInterface`). | Alta | ✅ Funciona |
| RF-004 | Máquina de estados base con activación/desactivación explícita por `/estrategia/start`. | Alta | ✅ Funciona |
| RF-005 | Estrategia inicial segura: avanzar y evitar obstáculos frontales con el lidar. | Media | ✅ Funciona |
| RF-006 | Publicar el estado de la máquina de estados en `/estrategia/state`. | Media | ✅ Funciona |
| RF-007 | Servir de base para las estrategias de competición (búsqueda, ArUco, transporte). | Media | 🔄 Base lista |

## 3. Interfaces ROS 2

### Topics publicados
| Topic | Tipo | Frecuencia | Descripción |
|-------|------|------------|-------------|
| `/cmd_vel` | `geometry_msgs/Twist` | 20 Hz (bucle de control) | Velocidad del robot |
| `/actuator_cont/joint_trajectory` | `trajectory_msgs/JointTrajectory` | Al cambiar el objetivo | Posición del `elevator_joint` |
| `/motor_rot_cont/joint_trajectory` | `trajectory_msgs/JointTrajectory` | Al cambiar el objetivo | Rotación del `motor_head_joint` |
| `/suction_cmd` | `std_msgs/Bool` | Al cambiar el estado | Activar/desactivar ventosa |
| `/estrategia/state` | `std_msgs/String` | 20 Hz | Estado actual (`ESPERANDO`, `AVANZANDO`, `GIRANDO`) |

### Topics suscritos
| Topic | Tipo | Descripción |
|-------|------|-------------|
| `/odom` | `nav_msgs/Odometry` | Odometría del robot |
| `/scan` | `sensor_msgs/LaserScan` | Lidar para detección de obstáculos |
| `/joint_states` | `sensor_msgs/JointState` | Posiciones actuales de las articulaciones |
| `/suction_state` | `std_msgs/Bool` | Estado lógico de la ventosa |
| `/estrategia/start` | `std_msgs/Bool` | Activa (`true`) o detiene (`false`) la estrategia |

### Parámetros
| Parámetro | Tipo | Valor por defecto | Descripción |
|-----------|------|-------------------|-------------|
| `control_rate` | double | `20.0` | Frecuencia del bucle de control (Hz) |
| `linear_speed` | double | `0.20` | Velocidad lineal de avance (m/s) |
| `angular_speed` | double | `0.80` | Velocidad angular de giro (rad/s) |
| `stop_distance` | double | `0.45` | Distancia frontal mínima antes de girar (m) |
| `front_angle` | double | `0.35` | Semiángulo del sector frontal del lidar (rad) |
| `auto_start` | bool | `false` | Arrancar la estrategia automáticamente |
| `elevator_min` / `elevator_max` | double | `0.0` / `0.38` | Límites del carro prismático (m) |
| `head_min` / `head_max` | double | `-1.5708` / `1.5708` | Límites de rotación del cabezal (rad) |

### Servicios / Acciones
| Nombre | Tipo | Descripción |
|--------|------|-------------|
| — | — | No se usan servicios ni acciones en esta primera versión |

## 4. Diseño
- **Flujo de datos:** sensores (`/odom`, `/scan`, `/joint_states`, `/suction_state`) → `EstrategiaNode` → `RobotInterface` → mismos topics que la teleop (`/cmd_vel`, trayectorias, `/suction_cmd`).
- **Lógica de decisión / máquina de estados:**
  - `ESPERANDO`: robot parado; se entra al arrancar o al recibir `/estrategia/start=false`.
  - `AVANZANDO`: publica `linear_speed`; si el lidar detecta un obstáculo a menos de `stop_distance` en el sector frontal, pasa a `GIRANDO`.
  - `GIRANDO`: gira en el sitio a `angular_speed`; cuando el frente queda despejado, vuelve a `AVANZANDO`.
- **Sello de tiempo:** las `JointTrajectory` se publican con `header.stamp = 0` ("empieza ahora"), igual que en la teleop, para evitar desajustes con `/clock`.
- **Diagrama:**
```text
/estrategia/start (true)
        |
        v
   +----------+   obstáculo    +---------+
   |AVANZANDO |--------------->| GIRANDO |
   +----------+                +---------+
        ^                           |
        |      frente despejado     |
        +---------------------------+

/estrategia/start (false) --> ESPERANDO (cmd_vel = 0)
```

### 4.1 Extensión futura
`RobotInterface` expone ya los métodos que necesitarán las estrategias de competición:
`move()`, `stop()`, `set_elevator()`, `set_head_rotation()`, `set_suction()` y
`front_min_distance()`. Las nuevas estrategias deben añadirse como estados o clases
que usen esta interfaz, sin volver a declarar publicadores/suscriptores.

## 5. Archivos afectados
- **Creados:**
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/package.xml`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/setup.py`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/setup.cfg`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/resource/eurobot_software_estrategia`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/eurobot_software_estrategia/__init__.py`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/eurobot_software_estrategia/robot_interface.py`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/eurobot_software_estrategia/estrategia_node.py`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/config/estrategia.yaml`
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_estrategia/launch/estrategia.launch.py`
  - `docs/12-especificacion-estrategia.md`
- **Modificados:**
  - `docs/00-indice.md` → nueva especificación
  - `docs/01-arquitectura-general.md` → mapa de paquetes y nodos
  - `docs/08-estado-avance.md` → estado del paquete de estrategia
- **NO tocar:**
  - `eurobot_ws/src/eurobot_software_comun/eurobot_software_xbox/` (la teleop se mantiene independiente; solo comparten contrato de topics).

## 6. Criterios de aceptación
- [x] El paquete compila con `colcon build --packages-select eurobot_software_estrategia`.
- [x] `estrategia_node` arranca sin errores y publica `/estrategia/state` = `ESPERANDO`.
- [x] Sin activación (`auto_start=false`), `/cmd_vel` es cero.
- [x] Con `/estrategia/start=true`, el robot avanza a `linear_speed`.
- [x] Con `/estrategia/start=false`, el robot se detiene y vuelve a `ESPERANDO`.
- [x] Con obstáculo frontal en `/scan` por debajo de `stop_distance`, gira en el sitio.
- [ ] Integración con visión ArUco para localizar y centrar cajas (pendiente).
- [ ] Estrategia completa de competición (pendiente).

## 7. Notas para la IA
- **Contrato compartido:** cualquier nuevo comportamiento debe publicar en los mismos topics (`/cmd_vel`, `/actuator_cont/joint_trajectory`, `/motor_rot_cont/joint_trajectory`, `/suction_cmd`). No crear topics de control alternativos.
- **Teleop vs estrategia:** ambos publican en `/cmd_vel`; no lanzar `xbox.launch.py` y `estrategia.launch.py` a la vez, o los comandos se mezclarán.
- **Seguridad:** la estrategia arranca parada (`auto_start=false`); no cambiar el valor por defecto sin avisar al equipo.
- **Sello de tiempo:** usar `header.stamp = 0` en las `JointTrajectory` (igual que la teleop). No usar `get_clock().now()`.
- **Límites:** las posiciones del elevador y del cabezal se recortan a `[min, max]` en `RobotInterface`.
- **Sim-to-real:** `use_sim_time=true` en simulación y `false` en el robot real; el resto del código es idéntico.
- **Reloj:** el lidar sintético de Gazebo publica en `/scan`; en el robot real se sustituirá por el driver correspondiente sin cambiar el código de estrategia.
- **Visión:** la detección de cajas todavía no publica poses; cuando se añada, la estrategia deberá suscribirse a ese topic nuevo y no modificar el contrato existente.
