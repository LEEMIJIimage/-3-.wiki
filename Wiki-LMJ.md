# 20220127 진행상황


온도, 습도, 조도, 토양수분도, 팬모터 제어

센서 데이터 값 엑셀에 실시간으로 받아오기

아두이노와 node.js 서버 연결


# 20220128진행상황

아두이노에서 센서값 받아오는 아두이노 코드
```
#include <Servo.h>
#include <DHT.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// MMB BD HW Pin Assgnment 
#define LIGHTPIN 4
#define SERVOPIN 9
#define DHTTYPE DHT11
#define DHTPIN 12
#define FAN_PIN 32
int RBG_R = 23; 
int RBG_G = 35; 
int RBG_B = 36; 

#define DEBUG 1


// Global variable (전역변수 정의)
int angle = 0;
int get_co2_ppm = 0; 
float temperature, humidity; 
int cdcValue = 0;
int waterValue = 0;
int lightOutput = 0;
int fanOutput = 0;

int timeout = 0; 


char sData[64] = { 0x00, };
char rData[32] = { 0x00, };
char nData[32] = { 0x00, };
int rPos = 0;
int nPos = 0;
int right = 10;
int displayToggle = 1;

DHT dht(DHTPIN, DHTTYPE);
LiquidCrystal_I2C lcd(0x27, 16, 2);
Servo servo; 

void printLCD(int col, int row , char *str) {
    for(int i=0 ; i < strlen(str) ; i++){
      lcd.setCursor(col+i , row);
      lcd.print(str[i]);
    }
}

void setup() {
  // HW I/O define   
  pinMode(LIGHTPIN, OUTPUT);
  pinMode(FAN_PIN, OUTPUT);
  
  dht.begin();
  analogWrite(LIGHTPIN, 50);//LED 제어
  
  
  lcd.init();
  lcd.backlight();
  printLCD(0, 0, "Smart Farm ");
  printLCD(0, 1, "Are You Ready? "); 

  Serial.begin(9600); // Serial Monitor for Debug  
  Serial1.begin(9600);  //Bluetooth Module
  Serial.println("START");
  digitalWrite(FAN_PIN, 1);
 }



void loop() { // put your main code here, to run repeatedly:
	
	timeout += 1;
	if(timeout % 10 == 0) {

	cdcValue = analogRead(A0); // Analog adc Value 
	//Serial.print(cdcValue); Serial.print(",");
	  
	waterValue = analogRead(A1);
  waterValue = 100 - waterValue/10; //% Display
	// Serial.print(waterValue); Serial.print(",");
   
	int humidity = dht.readHumidity();
	int temperature = dht.readTemperature();

	lcd.clear();
  memset(sData, 0x00, 64);
  sprintf(sData, "tem %02dC Pho %04d ", (int)temperature,cdcValue) ;
  printLCD(0, 0, sData);
  memset(sData, 0x00, 64);
  sprintf(sData, "hum %02d%% soi %03d%%", (int)humidity, waterValue);
  printLCD(0, 1, sData);

  sprintf(sData,"{ \"temp\":%02d,\"humidity\":%02d,\"cdc\":%-04d,\"water\":%-04d,\"co2\":%-04d }", 
      (int)temperature, (int)humidity,cdcValue, waterValue, get_co2_ppm); 
      //%-04d 변수 4자리 표현 (-) 0표시를 제거하는 명령, (int)temperature 형변환 foat=>int      



  delay(1000);
  
  Serial.print(humidity);
  Serial.print(",");
  Serial.print(temperature);
  Serial.print(",");
  Serial.print(cdcValue); 
  Serial.print(",");
  Serial.print(waterValue);
  Serial.print("\n");

  
      
 }
}



```

아두이노에서 센서값 받아오는 js 코드

```
const SerialPort = require('serialport')
const Readline = require('@serialport/parser-readline')
const port = new SerialPort('COM5',{
    baudRate:9600
});

const parser = port.pipe(new Readline({ delimiter: '\n' }));
let array = [];

port.on("open",()=>{
    console.log('serial open');
});

parser.on("data",(data)=>{
    console.log('got word from arduino: ', data);
    data.split(",").map((word)=>array.push(word));
    console.log(array);
    array = [];
    port.write(data);
});

```

# 20220203 진행상황

servomortor 제어하는 nodejs 코드
```
const SerialPort = require('serialport')
const Readline = require('@serialport/parser-readline')
const port = new SerialPort('COM5',{
    baudRate:9600
});

port.on("open",()=>{
    console.log('serial open');
});

port.on('data',function(data){
    console.log('Data: '+ data);
});


setInterval(sendDataFunc, 3000);



function sendDataFunc(){


    port.write('30');

    console.log('Data Send...');

};
```
아두이노 시리얼통신으로 각도 입력받아서 서보모터 돌아가는 코드
```
#include <Servo.h>


Servo myservo;
int pos=0;

void setup(){
  myservo.attach(9);
  Serial.begin(9600);
  while(!Serial){
  Serial.println("Servo Mortor");
  }
}

void loop(){
  if(Serial.available()){
    pos=Serial.parseInt();
    Serial.print("angel: ");
    Serial.println(pos);
    myservo.write(pos);
    delay(1000);
  }
}

```



# 20220209 진행상황

아두이노 최종 코드(센서+제어)
LED 제어: L숫자(0~255)
서보모터 제어: S숫자(0~180)

```
#include <Servo.h>
#include <DHT.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>

#define LIGHTPIN 4
#define SERVOPIN 9
#define DHTTYPE DHT11
#define DHTPIN 12
#define FAN_PIN 32


int pos = 0;
int get_co2_ppm = 0; 
float temperature, humidity; 
int cdcValue = 0;
int waterValue = 0;
int LED = 0;
int fanOutput = 0;
int timeout = 0; 


char sData[64] = { 0x00, };
char rData[32] = { 0x00, };
char nData[32] = { 0x00, };



DHT dht(DHTPIN, DHTTYPE);
LiquidCrystal_I2C lcd(0x27, 16, 2);
Servo myservo; 

void printLCD(int col, int row , char *str) {
    for(int i=0 ; i < strlen(str) ; i++){
      lcd.setCursor(col+i , row);
      lcd.print(str[i]);
    }
}




void setup() {
  myservo.attach(9);
  
  pinMode(LIGHTPIN, OUTPUT);
  pinMode(FAN_PIN, OUTPUT);
  
  dht.begin();
  analogWrite(LIGHTPIN, 255);
  
  
  lcd.init();
  lcd.backlight();
  printLCD(0, 0, "Smart Farm ");
  printLCD(0, 1, "Are You Ready? "); 

  Serial.begin(9600);
  digitalWrite(FAN_PIN, 1);
 }



void loop() {
  
  timeout += 1;
  if(timeout % 10 == 0) {
  cdcValue = analogRead(A0);
  waterValue = analogRead(A1);
  waterValue = 100 - waterValue/10;
  
  int humidity = dht.readHumidity();
  int temperature = dht.readTemperature();

  lcd.clear();
  memset(sData, 0x00, 64);
  sprintf(sData, "tem %02dC Pho %04d ", (int)temperature,cdcValue) ;
  printLCD(0, 0, sData);
  memset(sData, 0x00, 64);
  sprintf(sData, "hum %02d%% soi %03d%%", (int)humidity, waterValue);
  printLCD(0, 1, sData);
  sprintf(sData,"{ \"temp\":%02d,\"humidity\":%02d,\"cdc\":%-04d,\"water\":%-04d,\"co2\":%-04d }", 
      (int)temperature, (int)humidity,cdcValue, waterValue, get_co2_ppm); 

  delay(1000);

  Serial.print(humidity);
  Serial.print(",");
  Serial.print(temperature);
  Serial.print(",");
  Serial.print(cdcValue); 
  Serial.print(",");
  Serial.println(waterValue);
  }

  while(Serial.available()){
    if(Serial.find("L")){
      LED=Serial.parseInt();
      analogWrite(4,LED);
      Serial.println(LED);
      delay(1000);
    }
    else{
      Serial.read();
      pos=Serial.parseInt();
      myservo.write(pos);
      Serial.println(pos);
      delay(1000);
    }
  }
  
}

```
