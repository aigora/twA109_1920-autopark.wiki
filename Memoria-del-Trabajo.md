# MEMORIA DE TRABAJO


### PARTE 1
Tras consultar los materiales que necesitamos, pedimos nuestros componentes a través de internet (vía Amazon) y empezamos a montar el robot. Necesitaremos además de lo pedido un destornillador y un soldador.

![](https://github.com/aigora/twA109_1920-autopark/blob/master/Foto_PiezasRobot(2).jpg )
![](https://github.com/aigora/twA109_1920-autopark/blob/master/Foto_RobotSold.JPG )
                                                                      
Como se puede observar, el montaje no tiene ninguna complicación. Colocamos cada pieza en su lugar y soldamos los cables a las conexiones de los motores con estaño. Posteriormente, colocamos la placa de Arduino Mega al robot y hacemos las conexiones explicadas en las anteriores páginas (véase "[Diagrama del circuito](https://github.com/aigora/twA109_1920-autopark/wiki/Diagrama-del-circuito)" )

![](https://github.com/aigora/twA109_1920-autopark/blob/master/Foto_RobotArd1.jpg )




### PARTE 2
Comprobamos que todas las partes queden aseguradas y empezamos a probar el funcionamiento de nuestros motores y sensores mediante sus respectivos programas.


El siguiente programa sirve para probar los motores:
[Mover Motores](https://github.com/aigora/twA109_1920-autopark/blob/master/mover_motores/mover_motores.ino)


![ProbMotoresIMG](https://github.com/aigora/twA109_1920-autopark/blob/master/ProbMotores.png)

Aquí tenemos un[VIDEO PROBANDO MOTOR](https://www.youtube.com/watch?v=cYzBZb_9_Lw&feature=youtu.be)

Este siguiente código para el sensor ultrasonido:  [Midiendo Distancias](https://github.com/aigora/twA109_1920-autopark/blob/master/probando_Sensores_ultrasonido/probando_Sensores_ultrasonido.ino)


![ProbSenUltra](https://github.com/aigora/twA109_1920-autopark/blob/master/ProbSensUltra.png)

Probando los [SENSORES  ULTRASONIDO](https://www.youtube.com/watch?v=Trv4_HIxaJ8&feature=youtu.be)

Y este último para el LM393:                                                                                         
[Activación de optointerruptor/sensor de velodidad/LM393](https://github.com/aigora/twA109_1920-autopark/blob/master/optointerruptor_activado/optointerruptor_activado.ino)                                             
 [Probando sensor LM393 ](https://github.com/aigora/twA109_1920-autopark/blob/master/Lm393/Lm393.ino)                   
[Probando sensor LM393 con motor conectado](https://github.com/aigora/twA109_1920-autopark/blob/master/Lm393_con_shield_conectado/Lm393_con_shield_conectado.ino)                                                                

![ProbLM393](https://github.com/aigora/twA109_1920-autopark/blob/master/ProbLM393.png)

Vídeo mostrando [CÓDIGO LM393](https://www.youtube.com/watch?v=6m8hd2i9JF4&feature=youtu.be)

Como vemos que funcionan sin problema, empezamos a trabajar en el aparcamiento.


### PARTE 3

En esta parte, empezamos a configurar el código del aparcamiento, y para ello, utilizaremos las [Funciones del Código](https://github.com/aigora/twA109_1920-autopark/wiki/Funciones) y los [Algoritmos del Sistema](https://github.com/aigora/twA109_1920-autopark/wiki/Algoritmos) junto con el [Diagrama del Circuito](https://github.com/aigora/twA109_1920-autopark/wiki/Diagrama-del-circuito) para saber las distintas conexiones a la hora de la configuración del códido.

Tras haber realizado los diferentes aspectos, procedemos a realizar la primera prueba exitosa del robot 👍 : [AUTOPARK ROBOT](https://www.youtube.com/watch?v=42T6Qb8QsjE&feature=youtu.be)