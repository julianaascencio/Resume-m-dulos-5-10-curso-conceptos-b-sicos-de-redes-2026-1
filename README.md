# Resumen Módulos 5–18  
## Curso Conceptos Básicos de Redes – Cisco Networking Academy  

### Integrante  
Lesly Juliana Ascencio Pérez  

---

## Introducción

El presente documento recopila y analiza los contenidos desarrollados en los módulos 5 al 18 del curso Conceptos Básicos de Redes. A través de este recorrido se abordan los principios fundamentales del funcionamiento de las redes de datos, integrando aspectos teóricos y prácticos que permiten comprender la comunicación entre dispositivos en distintos niveles.

El enfoque adoptado se basa en la interpretación crítica de los conceptos, con el fin de consolidar un aprendizaje significativo y aplicable en contextos reales.

---

## Módulo 5: Direccionamiento IPv4

El direccionamiento IPv4 constituye la base del identificador lógico en redes, permitiendo la comunicación entre dispositivos mediante direcciones de 32 bits representadas en formato decimal punteado.

Estas direcciones se dividen en una porción de red y una porción de host, determinada por la máscara de subred. Esta segmentación es fundamental para organizar y administrar eficientemente los recursos de red.

Históricamente, las direcciones se clasificaban en clases (A, B y C), sin embargo, este esquema fue reemplazado por CIDR, que permite una asignación más flexible mediante prefijos.

Desde una perspectiva técnica, el uso de CIDR optimiza el aprovechamiento del espacio de direcciones y facilita la agregación de rutas en redes de gran escala.

---

## Módulo 7: Servicios de red

Los servicios de red representan la capa funcional que permite la interacción entre usuarios y sistemas dentro de una infraestructura de red.

Entre los servicios más relevantes se encuentran DNS, encargado de la resolución de nombres; DHCP, que automatiza la asignación de direcciones IP; y protocolos como HTTP, HTTPS y FTP, que permiten el acceso a recursos y la transferencia de información.

Asimismo, los servicios de correo electrónico utilizan protocolos específicos como SMTP, POP3 e IMAP para gestionar el envío y recepción de mensajes.

Estos servicios operan sobre puertos bien definidos, lo que permite diferenciar el tráfico y garantizar la correcta entrega de la información.

---

## Módulo 8: Capa de transporte

La capa de transporte tiene como función principal garantizar la comunicación extremo a extremo entre aplicaciones.

Se basa principalmente en dos protocolos: TCP y UDP. TCP ofrece un servicio confiable mediante el establecimiento de conexiones, control de errores y mecanismos de confirmación. En contraste, UDP prioriza la velocidad, eliminando controles adicionales, lo que lo hace adecuado para aplicaciones en tiempo real.

El uso de puertos permite la multiplexación de servicios, facilitando múltiples comunicaciones simultáneas en un mismo dispositivo.

---

## Módulo 9: Capa de red

La capa de red se encarga del direccionamiento lógico y del enrutamiento de paquetes entre diferentes redes.

El protocolo IP opera bajo un modelo no orientado a conexión, ofreciendo un servicio de entrega “best-effort”. Los routers desempeñan un papel fundamental al determinar la mejor ruta para el envío de datos, basándose en tablas de enrutamiento.

Este proceso permite la interconexión de redes a gran escala, siendo un componente esencial del funcionamiento de Internet.

---

## Módulo 10: Capa de enlace de datos

Esta capa es responsable de la comunicación entre dispositivos dentro de la misma red.

Utiliza direcciones físicas (MAC) y estructuras de datos denominadas tramas para encapsular la información. Tecnologías como Ethernet dominan esta capa, utilizando mecanismos de acceso al medio como CSMA/CD.

Su correcta operación garantiza la entrega confiable de datos entre nodos directamente conectados.

---

## Módulo 11: Capa física

La capa física se encarga de la transmisión de bits a través de distintos medios, como cables de cobre, fibra óptica y tecnologías inalámbricas.

Factores como la atenuación, el ruido y la interferencia afectan directamente la calidad de la señal, por lo que es fundamental considerar estos aspectos en el diseño de redes.

---

## Módulo 12: Redes inalámbricas

Las redes inalámbricas permiten la comunicación sin necesidad de medios físicos, utilizando estándares como IEEE 802.11.

Existen distintos modos de operación, como infraestructura y ad hoc, y mecanismos de seguridad como WPA2 y WPA3 que protegen la transmisión de datos.

Sin embargo, estas redes presentan desafíos como la interferencia y la saturación del espectro.

---

## Módulo 13: ARP

El protocolo ARP permite la conversión de direcciones IP en direcciones MAC dentro de una red local.

Este proceso se realiza mediante solicitudes y respuestas que se almacenan en tablas ARP para agilizar futuras comunicaciones.

A pesar de su importancia, presenta vulnerabilidades como el ARP spoofing, lo que representa un riesgo de seguridad.

---

## Módulo 14: Enrutamiento

El enrutamiento consiste en seleccionar la mejor ruta para el envío de paquetes.

Puede realizarse de forma estática o dinámica, utilizando protocolos como RIP y OSPF, los cuales emplean métricas para determinar la ruta más eficiente.

Este proceso es esencial en redes complejas, donde existen múltiples caminos posibles.

---

## Módulo 15: Configuración de routers

La configuración de dispositivos Cisco se realiza principalmente a través de la interfaz de línea de comandos (CLI).

Existen distintos modos de operación, como usuario, privilegiado y configuración global, que permiten administrar el dispositivo de forma jerárquica.

El dominio de comandos básicos es fundamental para la implementación y mantenimiento de redes.

---

## Módulo 17: Seguridad de red

La seguridad en redes busca proteger la información frente a amenazas como malware, phishing y ataques de intrusión.

Se basa en principios fundamentales como confidencialidad, integridad y disponibilidad, y se implementa mediante herramientas como firewalls, autenticación y cifrado.

Este aspecto es transversal a todas las capas del modelo de red.

---

## Módulo 18: Troubleshooting

El troubleshooting consiste en la identificación y resolución de problemas en redes.

Se basa en una metodología estructurada que incluye la identificación del problema, el análisis de posibles causas y la aplicación de soluciones.

Herramientas como ping, traceroute e ipconfig son esenciales para el diagnóstico, y el modelo OSI se utiliza como referencia para aislar fallos.

---

## Conclusión

El desarrollo de estos módulos permitió consolidar una comprensión integral de las redes de datos, abarcando desde los fundamentos del direccionamiento hasta la gestión y resolución de problemas.

El proceso de aprendizaje fortaleció tanto las competencias técnicas como la capacidad de análisis, permitiendo interpretar el funcionamiento de las redes de manera estructurada.

En este sentido, el curso contribuye significativamente a la formación en el área de redes, proporcionando bases sólidas para su aplicación en entornos académicos y profesionales.
