# 08 - Estado de avance del proyecto

Última actualización: plugin de succión C++ funcionando (attach/detach físico de cajas en Gazebo).

## 1. Qué funciona

| Funcionalidad | Estado | Comentario |
|---------------|--------|------------|
| Simulación Gazebo + robot spawn | ✅ | `sim.launch.py` lanza mundo, robot y bridges |
| Odometría y TF en simulación | ✅ | `diff_cont` publica `/diff_cont/odom` y TF `odom→base_link` |
| Visión ArUco | ✅ | `vision_node` detecta marcadores 4X4_50 en `/camera/image_raw` |
| ros2_control (diff_cont, joint_broad, actuator_cont) | ✅ | Controladores cargan y spawnean |
| Parámetros centralizados | ✅ | `parametros_robot.yaml` leído por URDF y sim.launch.py |
| Teleop por teclado | ✅ | `cmd_vel_timeout: 0.25` detiene el robot si no llegan comandos |
| Teleop por mando Xbox | ✅ | Movimiento (RB + stick izq.), actuador con flechas y rotación de cabezal con flechas izq./der. (`eurobot_software_xbox`) |
| Ventosa en simulación (attach/detach físico) | ✅ | Plugin C++ `SuctionPlugin` une la caja más cercana a `elevator_carriage_link` con `DetachableJoint`; el botón A publica `/suction_cmd` |
| Estrategia autónoma (base) | ✅ | `eurobot_software_estrategia`: `RobotInterface` con el mismo contrato de topics que la teleop + FSM `ESPERANDO/AVANZANDO/GIRANDO` con evitación de obstáculos |

## 2. Qué está a medio hacer o roto

| Funcionalidad | Estado | Problema conocido |
|---------------|--------|-------------------|
| Actuador prismático | ⚠️ Parcial | Controlable con las flechas del mando (0–0.38 m); falta ajustar PID, modelado y posición correcta para la ventosa |
| Filtro lidar | ⚠️ Prototipo no integrado | Código probado aparte por un compañero; sin entrypoint en `setup.py`, no se lanza en ROS 2 |
| Botón A / ventosa (robot real) | ⚠️ Parcial | En simulación el attach/detach físico ya funciona con el plugin C++ ([11-especificacion-suction-plugin.md](11-especificacion-suction-plugin.md)). Falta la electroválvula en el robot real. |
| Robot real (ESP32) | ❌ No hecho | Firmware básico siguelíneas; sin puente ROS 2 ni ros2_control |
| Publicar poses ArUco | ❌ No hecho | `vision_node` solo muestra en ventana, no publica topic con poses |
| Mapa 2D para Nav2 | ❌ No hecho | Pendiente crear archivo .yaml + imagen del escenario |
| Sensores inferiores | ❌ No hecho | Solo lidar superior existe; pendiente añadir sensores de suelo/rival |

## 3. Bugs conocidos

- Al mover el giro del cabezal dejando pulsado la flecha derecha/izquierda avanza normal y luego da un tirón

## 4. Próximas prioridades

| Prioridad | Tarea | Estado |
|-----------|-------|--------|
| 1 | Documentación SDD (esta fase) | 🔄 En curso |
| 2 | [Control Xbox](09-especificacion-xbox.md) (paquete `eurobot_software_xbox`) | ✅ Funciona (movimiento + actuador + rotación + botón A / ventosa) |
| 2b | [Paquete de estrategia autónoma](12-especificacion-estrategia.md) en `eurobot_software_comun` (`eurobot_software_estrategia`) | ✅ Base creada (interfaz de topics + FSM de evitación); pendiente estrategia de competición |
| 2c | [Plugin de succión Gazebo Ignition](11-especificacion-suction-plugin.md) (attach/detach físico de la ventosa) | ✅ Funciona en simulación (attach + detach + arrastre de caja validados) |
| 3 | [Actuador real](10-especificacion-actuador-real.md) (pilares + barra rotativa + ventosas) | Pendiente |
| 4 | Nav2 + odometría | Pendiente |
| 5 | Detección ArUco para centrado de caja | Pendiente |
| 6 | Sensores rivales/objetos (inferiores) | Pendiente |
| 7 | FSM de competición final | Pendiente |
| 8 | Perfeccionamiento iterativo | Pendiente |

## 5. Notas para la IA

- No tocar `parametros_robot.yaml` sin actualizar también `controllers.yaml` y los URDF afectados.
- `sim.launch.py` genera un YAML temporal en `/tmp/`; no editar ese archivo directamente.
- Los topics de cámara y lidar vienen de Gazebo; en el robot real habrá que sustituir por hardware real.
- El firmware ESP32 es independiente (PlatformIO) y aún no se comunica con ROS 2.

---

## Documentación relacionada

- [Índice general](00-indice.md)
- [Arquitectura general](01-arquitectura-general.md)
- [Guía de onboarding](07-guia-onboarding-companeros.md)
- [Plantilla de especificación](plantilla-especificacion.md)