#include <SoftwareSerial.h>

SoftwareSerial ModBluetooth(2, 3); // RX | TX

String message; // to store input character received via BT. char character;

void setup()
{ pinMode(13, OUTPUT); digitalWrite(13, LOW);

ModBluetooth.begin(9600); 
Serial.begin(9600);  
ModBluetooth.println("MODULO CONECTADO");  
ModBluetooth.print("#");  
}

void loop()
{

 
if (ModBluetooth.available())
{

    char character  = ModBluetooth.read();   // read input string from bluetooth 

     message.concat(character);

    if(character == '#')
    {

 
 
            int lengthOfString = message.length();//guardamos el tamaño del string que llega
         
         message.remove(lengthOfString-1);
        

 
   
        // if end of message received
           ModBluetooth.print(message); 
             Serial.println(message);  
          ModBluetooth.print("#"); 
        

         message ="";

    }else if(character == '$'){

        //--------
        
         int lengthOfString = message.length();//guardamos el tamaño del string que llega
         
         message.remove(lengthOfString-1);
       
       

        //--------
          ModBluetooth.print(message); 
          Serial.println(message);    
          ModBluetooth.print("#"); 

       
        
        message ="";

    }
    
} 
}