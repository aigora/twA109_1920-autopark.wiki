# Algoritmos del Sistema

Utilizaremos un algoritmo que resuelva como poder aparcar de dos maneras. Para estos casos, lo haremos de manera que se aparque el coche hacia su lado izquierdo.
Si el valor medido por los dos sensores en el lado izquierdo del automóvil es inferior a 15 cm, comprende que hay una pared y avanza. Luego comienza a buscar el lugar de estacionamiento. Mientras avanza, los dos sensores en el costado realizan mediciones continuas y, como resultado de estas mediciones, ambos deben decidir cómo estacionar si su valor es mayor de 15 cm al mismo tiempo.

### Algoritmo de selección del método de estacionamiento
El modelo de decisión que comienza los procedimientos de estacionamiento se basa en tres premisas, dependiendo del espacio de estacionamiento disponible o la distancia entre los automóviles:

-Caso 1: Si el valor medido es mayor que el ancho del automóvil y menor que la longitud del automóvil, operará el sistema de estacionamiento en paralelo.

-Caso 2: Si el valor medido es mayor que la longitud del automóvil, el robot se estacionará en posición vertical.

-Caso 3: Si el valor medido es más corto que los valores esperados, el automóvil se detendrá. 



## Aparcamiento en paralelo (en línea)

Este es el método 1 del apartado anterior. En este caso, cuando el automóvil pasa por el área de estacionamiento, se detiene cuando los dos sensores en el costado vuelven a ver la pared. El regresa un poco. y gira 45 grados a la derecha. Mientras se mueve hacia atrás, el sensor trasero toma medidas, ingresa al área de estacionamiento y comienza a girar hacia la izquierda. Durante el movimiento a la izquierda, los sensores en los bordes miden continuamente y continúan girando a la izquierda hasta que el valor medido por los dos sensores sea igual entre sí. Cuando es igual, se detiene. El sensor frontal mide y avanza hasta que mide menos de 10 cm. y se detiene si mide menos de 10 cm. Termina de estacionamiento.


![](https://github.com/aigora/twA109_1920-autopark/blob/master/DIAGRAMAINFOR.png)
Diagrama de Flujo del algoritmo de aparcamiento en paralelo.

## Aparcamiento en vertical (batería)

Este método pertenece al caso 2 del aparatado de selección. Si los sensores en los costados miden al mismo tiempo más que la longitud del automóvil, el automóvil se detendrá. y gira 90 grados a la izquierda. Comienza a moverse hacia el área de estacionamiento. Mientras tanto, el sensor frontal realiza mediciones continuas y si el valor medido es inferior a 10 cm, el automóvil se detiene. Se completa el proceso de estacionamiento. 

## Algoritmo del sistema usando lógica difusa
Los dos sensores en el lado izquierdo del automóvil entienden que la pared es 15 cm más pequeña que el valor medido y avanzan. Registra esto en la memoria. Los dos sensores en el borde miden continuamente, y cuando estos valores son los mismos que los valores resultantes, debe decidir cómo estacionar.
Algoritmo de selección del método de estacionamiento
  Caso 1: si el valor medido es mayor que el automóvil y menor que la longitud del automóvil, funcionará el sistema de estacionamiento en paralelo.
  Caso 2: si el valor medido es mayor que la longitud del automóvil, el robot se estacionará verticalmente.
 Caso 3: si el valor medido es más corto que los valores esperados, el automóvil se detendrá.
3.2.4 Reglas de salida de Fuzzy Logic
El modelo de Decisión que comienza los procedimientos de estacionamiento se basa en tres premisas, dependiendo del espacio de estacionamiento disponible o la distancia entre automóviles (DBC):
1. Si el espacio de estacionamiento es grande (más de 28 cm), se realizan movimientos de estacionamiento hacia adelante.
2. Si el espacio de estacionamiento es suficiente (más de 15 cm), se realizan movimientos de estacionamiento hacia atrás.
3. Pero si el espacio de estacionamiento es corto (menos de 15 cm), no se realiza ninguna acción.







## Parte mecánica

El sensor infrarrojo LM393 mide la velocidad del motor. Se va a encargar de medir el número de vueltas de las ruedas hasta llegar a estacionarse, esto garantizará el estacionamiento sin errores.


![](https://github.com/aigora/twA109_1920-autopark/blob/master/kisspng-robot-car-arduino-bluetooth-smart-robot-5ada8680c46458.4882691815242707208044.png)