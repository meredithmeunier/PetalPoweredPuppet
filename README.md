# PetalPoweredPuppet
#include <Servo.h>

Servo myServo1;
Servo myServo2;
Servo myServo3;

int onButtonPin = 12;
boolean onState = false;  
boolean prevOnButton;

int moveButtonPin = 13;
boolean moveState = false;
boolean prevMoveState;

boolean systemOn = false; 

int state = 0;

void setup() {
  Serial.begin(9600);
  
  myServo1.attach(9);
  myServo2.attach(10);
  myServo3.attach(11);
  
 
}

void loop() {
  handleOnOffToggle();  

  Serial.println(state);
  
  if(systemOn){
    handleStateChange();
    handleStateMachine();
  }
}
         // used AI for help (citation on canvas)
void handleOnOffToggle(){
  boolean onButton = digitalRead(onButtonPin);
  
  if(onButton == LOW && prevOnButton == HIGH){  
    systemOn = !systemOn;  
    delay(300);  // Debounce
  }
  prevOnButton = onButton;
}

void handleStateChange(){
  prevMoveState = moveState;
  moveState = digitalRead(moveButtonPin);
  
  if(moveState == true && prevMoveState == false){ 
    state++;
    delay(15); 
    if (state >= 3){
      state = 0;
    }
    Serial.println(state);
    
  }
}
           // used AI for help (citation on canvas)
void smartDelay(int ms){
  unsigned long start = millis();
  while(millis() - start < ms){
    handleOnOffToggle();  // Check ON/OFF button
    handleStateChange();  // Check move button
    delay(10);
  }
}

void handleStateMachine(){
  switch (state){
    case 0:
      jump();
      break;
    case 1:
      silly();
      break;
    case 2:
      scared();
      break;
  }
}

void jump(){
  myServo1.write(200);
  myServo2.write(70);
  myServo3.write(200);
  smartDelay(700);
  
  myServo1.write(70);
  myServo2.write(70);
  myServo3.write(70);
  smartDelay(700);
}

void silly(){
  myServo1.write(180);
  myServo2.write(100);
  myServo3.write(90);
  smartDelay(700);
  
  myServo1.write(90);
  myServo2.write(70);
  myServo3.write(180);
  smartDelay(700);
}

void scared(){
  myServo1.write(200);
  myServo2.write(200);
  myServo3.write(200);
  smartDelay(700);
  
  myServo1.write(50);
  myServo2.write(70);
  myServo3.write(50);
  smartDelay(700);
}
