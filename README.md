# Ordis: asistente de voz local

Un asistente de voz que funciona sin servicios en la nube. Un ESP32-S3 con ESPHome
escucha "Hey Ordis" y Home Assistant resuelve el resto, con el reconocimiento de voz, la
síntesis y el modelo de lenguaje corriendo en una máquina virtual Ubuntu propia,
conectados por el protocolo Wyoming.

Además de hablar, tiene pantalla, perilla de volumen, botón para hablar y emisores
infrarrojo y de 433 MHz para controlar otros aparatos.

Este repositorio tiene el firmware del dispositivo: [`ordis.yaml`](ordis.yaml).

## Cómo viaja una orden

1. El **ESP32-S3** detecta "Hey Ordis" en el propio dispositivo, con microWakeWord, y
   suena un aviso. También se puede empezar con el botón, sin decir nada.
2. **Whisper** pasa la voz a texto.
3. **Home Assistant** resuelve la orden con sus intents locales o se la pasa a un modelo
   en **Ollama**.
4. **Piper** convierte la respuesta en voz y el ESP32 la reproduce. Si Ordis hizo una
   pregunta, vuelve a escuchar sin pedir la palabra de nuevo.

## Lo que hace el firmware

- **Escucha solo si hay alguien.** El radar LD2420 enciende la detección de la palabra
  cuando hay presencia en la pieza y la apaga 30 segundos después de que queda vacía. Si
  en ese momento hay una conversación en curso, no la interrumpe.
- **Muestra en qué está**, con un LED RGB y una pantalla OLED: círculos que se expanden
  mientras escucha, tres puntos mientras piensa y un ecualizador mientras responde. En
  reposo muestra la hora, la temperatura y la humedad, corridas unos píxeles cada minuto
  para que la pantalla no se marque. El bus I2C va a 400 kHz para que las animaciones
  fluyan.
- **Volumen con una perilla.** El encoder sube y baja el volumen, y la pantalla muestra
  la barra mientras se gira. Apretar la perilla cancela la respuesta.
- **Botón para hablar.** Un toque empieza a escuchar sin la palabra de activación; otro
  toque cancela.
- **Infrarrojo y RF de 433 MHz.** Los receptores aprenden los códigos de los controles
  remotos (aparecen en los logs) y los emisores los repiten. El YAML trae plantillas para
  convertir cada código en un botón de Home Assistant, que se le puede pedir a Ordis por
  voz.
- **Temporizadores** con aviso sonoro, y temperatura, humedad y luz ambiente de la pieza.
  El sensor de luz se calibra solo: guarda el mínimo y el máximo que ha visto.

## Problemas que hubo que resolver

- **Las respuestas largas se cortaban a la mitad.** Home Assistant avisa que terminó
  cuando cierra el pipeline, no cuando el audio termina de sonar en el ESP32. Ahora el
  firmware espera a que el parlante empiece a sonar y después a que termine.
- **Estática en el parlante.** Con el amplificador siempre activo, amplificaba el ruido
  de las líneas I2S. Ahora queda en silencio por su pin SD y solo se activa mientras suena
  algo.
- **El radar no se apagaba de verdad.** Un transistor PNP le corta la alimentación (por
  ejemplo, para callar su zumbido de noche), pero entraba corriente por la línea UART y
  quedaba en 1,9 V. Un segundo transistor, NPN, ancla la alimentación a tierra cuando
  está apagado.
- **La palabra de activación solo funcionaba con el pipeline ya activo.** Se separó del
  asistente: la presencia la enciende y la apaga, y al detectarla suena el aviso y recién
  ahí arranca el pipeline.

## Hardware

Armado en dos placas perforadas, una a cada lado del ESP32.

| Pieza | Conexión |
|---|---|
| ESP32-S3 DevKitC-1 N16R8 (16 MB de flash, 8 MB de PSRAM) | ESP-IDF |
| Micrófono I2S INMP441 | WS GPIO5, SCK GPIO6, SD GPIO7 |
| Amplificador I2S MAX98357A | DIN GPIO10, BCLK GPIO11, LRC GPIO12, SD (silencio) GPIO16 |
| Radar de presencia HLK-LD2420 | UART TX GPIO17, RX GPIO18; alimentación por GPIO15 (2N3906 + BC547) |
| BME280 y pantalla OLED de 1,3" SH1106 | I2C: SDA GPIO8, SCL GPIO9 |
| Fotorresistencia GL5528 | ADC GPIO4 |
| Encoder KY-040 | CLK GPIO13, DT GPIO14, pulsador GPIO21 |
| Botón para hablar | GPIO47 |
| LED RGB de estado | R GPIO1, G GPIO2, B GPIO42 |
| Infrarrojo: emisor KY-005 (con BC547) y receptor KY-022 | GPIO40 y GPIO38 |
| RF 433 MHz: emisor y receptor superheterodino | GPIO41 y GPIO39 |

## Del lado del servidor

En Home Assistant, un pipeline de Assist con los servicios de Wyoming para Whisper (voz a
texto) y Piper (texto a voz), y la integración de Ollama como agente de conversación de
respaldo cuando ningún intent local entiende la orden. Ollama, Whisper y Piper corren en
una máquina virtual Ubuntu.

## Compilar

1. Copia `secrets.example.yaml` como `secrets.yaml` y llénalo. `secrets.yaml` está en
   `.gitignore`: nunca se sube.
2. Compila e instala desde el panel de ESPHome en Home Assistant, o con la línea de
   comandos:

   ```sh
   esphome run ordis.yaml
   ```
