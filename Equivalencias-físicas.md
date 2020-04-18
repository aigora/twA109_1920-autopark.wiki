**EQUIVALENCIAS FÍSICAS DEL ROBOT**

***
Para que el sofware de nuestro robot pueda utilizar distancias expresadas en centímetros, para que recorra un determinado espacio o bien para ordenarle que gire unos determinados grados sobre su centro geométrico, es necesario que realicemos una serie de transformaciones, las cuáles se explican a continuación.
 
En primer lugar comentaremos cuáles son las características físicas de nuestro  robot que afectan al diámetro de las ruedas y a la distancia entre los ejes de las ruedas.                                                                                
 
**Diámetro de las ruedas =>** cada una de las 4 ruedas motrices que lleva el robot tiene un diámetro de 6,5 cm.                     
**Distancia entre ejes =>** entendemos esta medida como la distancia existente entre los centros de cada una de las 4 ruedas motrices, según se aprecia en el dibujo que aparece a continuación. Esta distancia tiene un valor de 15 cm. 
                                                                                                                        
![](https://github.com/aigora/twA109_1920-autopark/blob/master/Anotaci%C3%B3n%202020-04-18%20142028.png)   

Bien, en primer lugar vamos a explicar como podemos indicar al robot que avance una distancia expresada en cm. Para lo
cual introduciremos el concepto de longitud de una circunferencia, cuyo valor se calcula de la siguiente manera:  
**L = 2πr**                                                                                                               
donde r es el radio, pero si sustituimos r por ½ de D, siendo D el diámetro, la fórmula nos queda:                                
**L = πD**                                                                                                    
En nuestro caso tendremos:                                                                                                                                                                       
**L = 6,5π**                                                                                                    
Esto significa que en una rotacion completa las ruedas de nuestro robot recorren 6,5π cm, por tanto a partir de aquí podemos aplicar una sencilla regla de 3, para calcular cuantas rotaciones de la rueda equivalen a una cantidad de centímetros a recorrer. Llamaremos Distancia_a_Recorrer a la distancia que queramos que el robot recorra en cada ocasión.                                                                                                              
                                                                                                                          
           6,5π cm               =======>   1 rotación                                                                     
           Distancia_a_Recorrer  =======>   X rotaciones                                                                     
                                                                                                                      
Si despejamos nos quedará la siguiente fórmula:                                                                          
X = Distancia_a_Recorrer / 6,5π                                                                                    
                                                                                                                    
En segundo lugar, vamos a ver como podemos convertir un ángulo expresado en grados a rotaciones de una rueda. Partimos también del concepto de que la longitud de una circunferencia es 2πr o lo que es lo mismo πD. Cuando el robot gira por ejemplo hacia la izquierda, hacemos girar la rueda derecha hacia delante y la izquierda hacia detrás y al revés cuando gira hacia la derecha, la rueda derecha gira hacia atrás y la izquierda hacia delante.
                                                                                                                         
![](https://juegosrobotica.es/wp-content/uploads/ev3-tipos-giro.jpg)
                                                                                                                
> _El giro que va a realizar nuestro vehículo es el que aparece en la segunda imagen, por ser el más rápido y que menos espacio necesita_                                                                                                       
                                                                                                                         
Bien, si el robot diera una vuelta completa es decir 360º, recorrería π.D que es la longitud entera de la circunferencia, en nuestro caso tiene un diámetro de dos veces la distancia de los ejes. Aplicamos una regla de 3 para calcular cuál es la longitud del arco que tendría que recorrer el robot expresada en cm, para girar los grados deseados. Llamamos Grados_a_Girar a los grados que queremos girar en cada ocasión y X_Arco a la distancia que vamos a obtener, por tanto la regla de 3 quedará:                                                                                                    
                                                                                                                     
             360º                      =======>   30π cm 
             Grados_a_Girar            =======>   X_Arco cm                                                             
                                                                                                
Si despejamos tendremos la fórmula siguiente:                                                                       
X_Arco = (30π * Grados_a_Girar) / 360                                                                                  
                                                                                                                      
Una vez tenemos los centímetros que debemos de recorrer con una rueda, sólo queda trasladar esos centímetros a rotaciones, para lo cual aplicamos la fórmula anterior:                                                                              
                                                                                                                             
               6,5π cm      =======>   1 rotación                                                      
               X_Arco cm    =======>   X_Rotaciones_Giro rotaciones                                                                                                                                    
                                                                                                                       
Al despejar tendríamos:                                                                                                
X_Rotaciones_Giro = X_Arco / 6,5π                                                                                      
                                                                                                                          
Una vez sabemos las rotaciones necesitamos se puede saber el tiempo gracias a que las revoluciones por minuto del motor son un dato. 

                          