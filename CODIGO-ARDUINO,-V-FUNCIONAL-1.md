#include <SoftwareSerial.h>

SoftwareSerial ModBluetooth(2, 3); // RX | TX

String message;// to store input character received via BT. char character;
 int dato =0;
 void setup()
{ pinMode(13, OUTPUT); digitalWrite(13, LOW);

ModBluetooth.begin(9600); 
Serial.begin(9600);  
ModBluetooth.println("BLUETOOTH CONECTADO");  
ModBluetooth.print("#");  
}

void loop()
{

 
if (ModBluetooth.available())
{
    char character  = ModBluetooth.read();   // read input string from bluetooth 
     message.concat(character);// concatenamos los elementos de llegada

    if(character == '#')
    {
             int lengthOfString = message.length();//guardamos el tamaño del string que llega
             message.remove(lengthOfString-1);// removemos la ultima letra que llega
             ModBluetooth.print(message); // enviamos el  mensaje 
             Serial.println(message);  // imprimimos en el "serial monitor" el mensaje enviado
             ModBluetooth.print("#"); 
             message ="";// vaciamos la variable message

    }else if(character == '$'){

         int lengthOfString = message.length();//guardamos el tamaño del string que llega
          message.remove(lengthOfString-1);
          ModBluetooth.print(message); 
          Serial.println(message);    
          ModBluetooth.print("#");    
          message =""; 

    }else if(character == '*'){

         int lengthOfString = message.length();//guardamos el tamaño del string que llega
         
         message.remove(lengthOfString-1);
       
       dato  = analogRead(7);
       String numberString = String(dato);

        //--------
          ModBluetooth.print(numberString); 
          Serial.println(numberString);    
          ModBluetooth.print("#");
        
        message ="";

    }
    
} 
}