# LoRa_Environmental_Monitoring
Proyecto de transmisión de datos ambientales con módulos ESP32 y LoRa

_**Resultados del proyecto de fin del Taller**_ de hardware científico abierto para investigación y enseñanza de las ciencias dictado por la Facultad de Ciencias Exactas y Naturales de UNCuyo.

  [Programa y especificaciones del curso](https://fcen.uncuyo.edu.ar/upload/53dca227cc5fa8029f1ee1e3afade1f2.pdf)
  
  Docentes: Pablo Cremades, Fernando Castro, Fabricio Cano.

---
_Problemática abordada a resolver como trabajo de fin de curso_

  El monitoreo ambiental en zonas remotas donde la disponibilidad de redes WiFi o telefonía celular es limitada, se hace necesario instalar redes de comunicación propias, de relativo bajo costo y confiables.

  La opción del almacenamiento in situ en memorias SD, con recuperación periódica, es posible pero no permite monitorear el tiempo real una cantidad de puntos de monitoreo.

---
_Oportunidad_

Los datos a ser transmitidos se limitan a cadenas de caracteres alfanuméricos que representan valores de variables ambientales (temperaturas, humedad, material particulado PM, velocidad y dirección de viento, entre otras). 

Por esta razón la tecnología de radios LoRa es una opción interesante en ámbitos rurales o rur-urbanos, con [alcances probados de varias decenas de kilómetros en condiciones favorables](https://hackaday.com/2025/02/20/diy-yagi-antenna-sends-lora-signals-farther/).
---
_Desarrollo propuesto_

A través del uso de radios LoRa se implementa el núcleo de la comunicación desde los sitios de monitoreo (Emisores) hasta el sitio de registro final con comunicación a WiFi (Receptor). Se implementa una estación intermedia como Repetidora. 

El hardware de comunicación utilizado (Figura 1) son módulos [XIAO ESP32S3 con radios LoRa SX1262 de SeedStudio](https://wiki.seeedstudio.com/wio_sx1262_with_xiao_esp32s3_kit_class/) y módulos [HELTEC V4](https://heltec.org/project/wifi-lora-32-v4/).

Las variables ambientales a monitorear son inicialmente, y a modo de primeras pruebas, temperatura del aire y presión barometrica (BMP 180), temperatura de agua (DS18B20) y velocidad de viento (Lambrecht serie 00.14574). Se implementa la electrónica para este proyecto en placas protoboard y alimentación con baterias externas o power banks. Se utilizan antenas estándar de las radios LoRa.

<img width="731" height="590" alt="Hardware" src="https://github.com/user-attachments/assets/a8f598bb-67ba-41bd-87b5-e72d5a1d9852" />

Figura 1. Hardware utilizado.

---
_Resultados al momento_

La salida del Monitor serie del IDE Arduino del Receptor es como la siguiente:

<img width="500" height="108" alt="image" src="https://github.com/user-attachments/assets/1f871027-4003-4981-9252-79402f3ba1f2" />

Por cada dato del emisor aparecen dos registros porque el receptor esta recibiendo señal directa del emisor y del repetidor. La velocidad de viento aparece nula porque se desconectó el anemómetro para esta prueba. TDS es la temperatura del DS18B20 en °C, TBMP del BMP180 en °C como asi PRES en hPa. Los otros parámetros indican calidad de la señal.

Prueba de alcance

Se realizaron dos pruebas exploratorias de alcance con Emisor y Receptor tal cual descriptos, sin repetidor: prueba en área urbana de barrio (Figura 2 izquierda) y área rural (Figura 2 derecha). En ambas se indica con el punto rojo la ubicación del emisor y con verde las ubicaciones alternativas hasta donde se obtuvo señal. En el área urbana el emisor se localizó a una altura de 4,5m del suelo y receptor a 1m del suelo mientras que en área rural el emisor estuvo a nivel de suelo y el receptor a una altura de 1m del suelo.

<img width="768" height="466" alt="Alcances probados" src="https://github.com/user-attachments/assets/30ec4e75-321f-4ff7-9525-781f281acc5e" />

Figura 2. Pruebas de alcance.



