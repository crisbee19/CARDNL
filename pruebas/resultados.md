# Resultados de las pruebas

## Prueba 1: pedido desde el nodo en Cirkit

- **Entrada:** oprimir el botón de agua en el circuito simulado.
- **Resultado esperado:** la pantalla OLED muestra el pedido y se enciende el LED.
- **Resultado obtenido:** la OLED pasó de «Status: READY» a «REQUEST SENT / Need Water» y el LED se encendió.
- **Ajustes:** leve ajuste de programación y cableado.

Antes:

![Nodo en espera](prueba1_cirkit_ready.jpg)

Después:

![Pedido enviado](prueba1_cirkit_request_sent.jpg)

## Prueba 2: pedido desde el simulador hasta el tablero

- **Entrada:** opción 3 (Request Medicine) en `esp32_sender.py` con la vivienda «House J».
- **Resultado esperado:** el pedido se guarda en la tabla requests y aparece en Active Requests.
- **Resultado obtenido:** el programa respondió «Medicine request sent.» y el tablero mostró «House J needs Medicine».
- **Ajustes:** al principio los datos no aparecían en el tablero. Se añadió a ambos programas una instrucción que imprime la ruta de la base de datos, para confirmar que usan el mismo archivo (`/home/picas/NeighborNet/neighbornet.db`).

![Simulador en la terminal](prueba2_terminal_house_j.jpg)

![Pedido en el tablero](prueba2_tablero_house_j.jpg)

## Prueba 3: alertas, recursos y entregas

- **Entrada:** alertas de inundación creadas con la opción 4 del simulador y con un script de prueba, además de recursos y entregas registrados.
- **Resultado esperado:** cada registro aparece en su panel del tablero.
- **Resultado obtenido:** los cuatro paneles mostraron los datos. Se observaron alertas repetidas, una fila vacía «None needs None» de una prueba anterior y un error al escribir «Houe A».
- **Ajustes:** eliminar los registros repetidos y vacíos, y validar los nombres de las viviendas antes de guardarlos.

![Tablero completo](prueba3_tablero_completo.jpg)
