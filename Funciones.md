# Función contador:
void say(int saydir) 
{ 

for (int i = 0 ;i<= saydir; i+1) 
{ 

val = digitalRead(signal_pin);
 
if (val == LOW) { 
  
situacion_actual = 0; 
}

else {  

situacion_actual = 1; 

}  
if(situacion_actual != situacion_anterior) 
{ 

if(situacion_actual == 1)
{ 

counter = counter + 1; 

Serial.println(counter);                                                                                     

i = i+1;                                                                                     
}                                                                                                                                                                         
else                                                                                                                                                                         
{                                                                                     

i = i ;                                                                                     

}                                                                                     
situacion_anterior= situacion_actual;                                                                                      
}                                                                                     

if (i == saydir)                                                                                                                                                                       
{                                                                                                                                                                                                         
                                                                                                                     
motor_izq_del.run(RELEASE);                                                                                                                                                                                       
motor_der_del.run(RELEASE);                                                                                                                                                                           
motor_izq_tras.run(RELEASE);                                                                                                                                                                      
motor_der_tras.run(RELEASE);                                                                                                                                                                           
}                                                                                                                                                                            
}                                                                                                             
}                                                                                                                        
                                                                                                                 
# Función configuración de los motores:                                                                                 
void motor_pinSetup()                                                                                                  
{                                                                                                                        
motor_izq_del.run(RELEASE);                                                                                    
motor_der_del.run(RELEASE);                                                                                      
motor_izq_tras.run(RELEASE);                                                                                             
motor_der_tras.run(RELEASE);                                                                                           
}


                                                                                                                       
# Función movimiento del robot:


void Robot_Movement(byte motor, byte spd)                                                                                                                                                                        
{                                                                                                             
if (motor == adelante)                                                                                                
{                                                                                                                       
motor_izq_del.setSpeed(spd);                                                                                          
motor_der_del.setSpeed(spd);                                                                                          
motor_izq_tras.setSpeed(spd);                                                                                          
motor_der_tras.setSpeed(spd);                                                                                          
motor_izq_del.run(FORWARD);                                                                                          
motor_der_del.run(FORWARD);                                                                                          
motor_izq_tras.run(FORWARD);                                                                                          
motor_der_tras.run(FORWARD);                                                                                          
}                                                                                          
if (motor == atras)                                                                                          
{                                                                                          
motor_izq_del.setSpeed(spd);                                                                                          
motor_der_del.setSpeed(spd);                                                                                          
motor_izq_tras.setSpeed(spd);                                                                                          
motor_der_tras.setSpeed(spd);                                                                                          
motor_izq_del.run(BACKWARD);                                                                                          
motor_der_del.run(BACKWARD);                                                                                          
motor_izq_tras.run(BACKWARD);                                                                                          
motor_der_tras.run(BACKWARD);                                                                                          
}                                                                                          
if (motor == izq)                                                                                          
{                                                                                         
motor_izq_del.setSpeed(spd);                                                                                          
motor_der_del.setSpeed(spd);                                                                                          
motor_izq_tras.setSpeed(spd);                                                                                          
motor_der_tras.setSpeed(spd);                                                                                          
motor_izq_del.run(BACKWARD);                                                                                          
motor_der_del.run(FORWARD);                                                                                          
motor_izq_tras.run(BACKWARD);                                                                                          
motor_der_tras.run(FORWARD);                                                                                          
}                                                                                          
if (motor == der)                                                                                          
{                                                                                          
motor_izq_del.setSpeed(spd);                                                                                          
motor_der_del.setSpeed(spd);                                                                                          
motor_izq_tras.setSpeed(spd);                                                                                          
motor_der_tras.setSpeed(spd);                                                                                                                                                                                   
motor_izq_del.run(FORWARD);                                                                                          
motor_der_del.run(BACKWARD);                                                                                          
motor_izq_tras.run(FORWARD);                                                                                          
motor_der_tras.run(BACKWARD);                                                                                           
}                                                                                          
}                                                                                         



# Función parar:



void Robot_Stop()                                                                                          
{                                                                                          
motor_izq_del.run(RELEASE);                                                                                          
motor_der_del.run(RELEASE);                                                                                         
motor_izq_tras.run(RELEASE);                                                                                          
motor_der_tras.run(RELEASE);                                                                                          
}                                                                                         
# Funciones Arduino:
void setup()                                                                                                       
void loop()                                                                                                           


***
> _Las funciones restantes se irán realizando a medida que podamos hacer pruebas con el hardware_