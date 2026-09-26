# Uso de IA

## Herramientas
- **Gemini**, como asistente durante todo el refuerzo.
- **Claude**, como apoyo en la construcción de archivos de Packet Tracer.

## Para qué se usó
- **Guía en Packet Tracer:** Acompañamiento paso a paso en la configuración de la red (routers, DHCP, redes inalámbricas y broker MQTT) y en el diagnóstico cuando algo no funcionaba.
- **Documentación:** a partir de nuestra información y resultados, redactó esqueletos y secciones de las páginas de la wiki, que luego revisamos, ajustamos y volvimos a redactar.

## Qué hizo el equipo
- Montar y configurar la red en Packet Tracer, y ejecutar todas las pruebas.
- Recopilar evidencias del proceso en Packet Tracer.
- Decidir la topología, los tópicos y los niveles de QoS.
- Construir la variante con MCU y sensores.
- Construir la estructura de la wiki. 
- Revisión y redacción de las páginas de la wiki. 


## Errores de la IA que detectamos
- **Instrucciones que no coincidían con Packet Tracer 9.** Hubo que adaptarlas: el SBC solo tiene conexión inalámbrica, las etiquetas del WRT300N no se veían y algunos menús tenían otro nombre.
- **Una imagen mal interpretada.** Al ver la variante, tomó el cable de fibra (rojo) por un enlace caído. Lo corregimos al revisar el archivo.

## Reflexión
La IA nos ayudó a avanzar más rápido en la configuración y en la documentación, pero exigió verificar cada paso en el simulador, porque sus indicaciones no siempre coincidían con la versión de la herramienta. 