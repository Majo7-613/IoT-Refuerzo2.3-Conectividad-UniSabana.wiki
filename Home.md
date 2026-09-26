# Actividad de refuerzo 2.3 — Conectividad en IoT

Equipo 7 · Internet de las Cosas 2026-2 · Universidad de La Sabana.

Esta actividad extiende el nodo de monitoreo hídrico del [Challenge #2](https://github.com/Majo7-613/IoT-Challenge2-UniSabana/wiki) a una red regional: varios nodos en Chía y Cajicá publican por MQTT sus mediciones a una plataforma en la nube, que las presenta a las autoridades en un tablero web. El diseño compara PAN, WLAN y LPWAN, propone una arquitectura híbrida y se valida en Cisco Packet Tracer 9.0.0.810.

> **El prototipo del Challenge #2 no usa MQTT.** Su tablero se aloja en el propio ESP32 dentro de la WLAN local, y sus alertas in situ funcionan sin depender de la red. MQTT solo se usa en esta actividad.

## Entregables

| Entregable | Enlace |
| :--- | :--- |
| Documento de la actividad | Esta Wiki (índice abajo) |
| Simulación de Packet Tracer | [`packet-tracer/red-sabana-centro.pkt`](https://github.com/Majo7-613/IoT-Refuerzo2.3-Conectividad-UniSabana/blob/main/packet-tracer/red-sabana-centro.pkt) |
| Capturas de la validación | [`capturas/`](https://github.com/Majo7-613/IoT-Refuerzo2.3-Conectividad-UniSabana/tree/main/capturas) |
| Guía para reconstruir la red | [`docs/GUIA_PACKET_TRACER.md`](https://github.com/Majo7-613/IoT-Refuerzo2.3-Conectividad-UniSabana/blob/main/docs/GUIA_PACKET_TRACER.md) |
| Video (5 min) | Pendiente: enlace del video |

## Índice

1. [Diseño y ecosistema](1.-Diseño-y-Ecosistema): necesidad de conectividad, tipo de red y ecosistema IoT completo.
2. [Protocolos y MQTT](2.-Protocolos-y-MQTT): protocolos por capa, por qué MQTT, tópicos con QoS, retención y LWT, y volumen de datos.
3. [Validación en Packet Tracer](3.-Validación-en-Packet-Tracer): topología construida, pruebas con evidencia y variante con MCU y sensores IoT.
4. [Troubleshooting y retos](4.-Troubleshooting-y-Retos): fallas reales y cómo se resolvieron.
5. [Limitaciones](5.-Limitaciones): limitaciones del simulador y relación con el prototipo del Challenge #2.
* [Referencias](Referencias)
* [Uso de IA](Uso-de-IA)

## Equipo

| Integrante | Aporte en la actividad | GitHub |
| :--- | :--- | :--- |
| María José Almanza Caviedes | Documentación y Wiki. Pendiente: demás aportes | [@Majo7-613](https://github.com/Majo7-613) |
| Pablo Andrés Tamayo González | Variante con MCU y sensores IoT. Pendiente: demás aportes | Pendiente |
| Simón Martínez García | Pendiente | Pendiente |
