### # Code

const int pwm = 2 ; //initializing pin 2 as pwm

const int in_1 = 8 ;

const int in_2 = 9 ;

//For providing logic to L298 IC to choose the direction of the DC motor


void setup() {

  Serial.begin(9600);

    //we have to set PWM pin as output

   pinMode(in_1,OUTPUT) ; //Logic pins are also set as output

   pinMode(in_2,OUTPUT) ;

}


void loop() {

   char data;

   data=Serial.read();

   if(data=='1'){

   //For Clock wise motion , in_1 = High , in_2 = Low

   digitalWrite(in_1,HIGH) ;

   digitalWrite(in_2,LOW) ;

   }

   else if(data=='0'){

   digitalWrite(in_1,HIGH) ;

   digitalWrite(in_2,HIGH) ;

   }

}

## Circuit
<img src="https://user-images.githubusercontent.com/105476353/186102510-79e95383-44e4-46c6-ba7c-43a324440bd8.png" weidth=600 height=600>


### Cost
  |SL.NO|Components|Quantity|Cost|
  |-----|----------|--------|----|
|1| Motor|01|200|
|2|Relay|01|200|
|3|Sieve|01|220|
|4|Wheels|04|140|
|5|Arduino and Connector|01|590|
|6|Gear's|02|230|
|7|Adaptor(12V,5V)|02|300|
|8|Jack|01|20|
|9|Paint|01|170|
|10|Dummy Wheel|01|40|
|11|Bluetooth|01|300|

#### Total Cost
   Total cost=2,410

