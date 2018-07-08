  #include <SoftwareSerial.h> 
 using namespace std;
 
SoftwareSerial ModBluetooth(2, 3); // RX | TX 
 String message;                          // to store input character received via BT.
 String message2;
 char character; 

void setup()  
{ 
    pinMode(13, OUTPUT); 
    digitalWrite(13, LOW);  
     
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

       //  int messageInt = message.toInt();
         

        if(character == '#')
        {
    
          
       
            // if end of message received
               ModBluetooth.print("SEP_OK"); 
              //Serial.print(message); 
              ModBluetooth.print("#"); 
            
  
             

        }else if(character == '$'){

              ModBluetooth.print("NUMEL_OK"); 
              //Serial.print(message); 
              ModBluetooth.print("#"); 
        
        }

}
}
 