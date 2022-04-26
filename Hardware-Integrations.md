# NFC PN532 & RFID Hardware Integration to ESP32
## NFC PN532 - SPI Protocol
### Hardware Setup

| ESP | NFC-PN532 |
| --- | --- |
| D18 | SCK |
| D19 | MISO |
| D23 | MOSI |
| D21 | SS |
| VIN | VCC |
| GND | GND |
| EN | RSTO |

### Software Setup
Using libraries: 
- [NDEF & PN532 & PN532_SPI](https://github.com/elechouse/PN532).

```
// for SPI Communication
#include <SPI.h>
#include <PN532_SPI.h>
#include <PN532.h>
#include <NfcAdapter.h>
PN532_SPI interface(SPI, 21);                // create a PN532 SPI interface with the SPI CS terminal located at digital pin 10
NfcAdapter nfc = NfcAdapter(interface);      // create an NFC adapter object
String tagId = "None";
 
void setup(void) 
{
  Serial.println("YEs");
 Serial.begin(115200);
 Serial.println("System initialized");
 nfc.begin();
}
 
void loop() 
{
 readNFC();
}
 
void readNFC() 
{
 if (nfc.tagPresent())
 {
   NfcTag tag = nfc.read();
   tag.print();
   tagId = tag.getUidString();
 }
}
```


## RFID RC522 - SPI Protocol
### Hardware Setup

| ESP | RFID-RC522 |
| --- | --- |
| 3V3 | 3.3V |
| D22 | RST |
| GND | GND |
| D19 | MISO |
| D23 | MOSI |
| D18 | SCK |
| D5 | SDA |

### Software Setup
Used Libraries:
- [MFRC522.h](https://github.com/miguelbalboa/rfid)

```
/*
 * --------------------------------------------------------------------------------------------------------------------
 * Example sketch/program showing how to read data from a PICC to serial.
 * --------------------------------------------------------------------------------------------------------------------
 * This is a MFRC522 library example; for further details and other examples see: https://github.com/miguelbalboa/rfid
 * 
 * Example sketch/program showing how to read data from a PICC (that is: a RFID Tag or Card) using a MFRC522 based RFID
 * Reader on the Arduino SPI interface.
 * 
 * When the Arduino and the MFRC522 module are connected (see the pin layout below), load this sketch into Arduino IDE
 * then verify/compile and upload it. To see the output: use Tools, Serial Monitor of the IDE (hit Ctrl+Shft+M). When
 * you present a PICC (that is: a RFID Tag or Card) at reading distance of the MFRC522 Reader/PCD, the serial output
 * will show the ID/UID, type and any data blocks it can read. Note: you may see "Timeout in communication" messages
 * when removing the PICC from reading distance too early.
 * 
 * If your reader supports it, this sketch/program will read all the PICCs presented (that is: multiple tag reading).
 * So if you stack two or more PICCs on top of each other and present them to the reader, it will first output all
 * details of the first and then the next PICC. Note that this may take some time as all data blocks are dumped, so
 * keep the PICCs at reading distance until complete.
 * 
 * @license Released into the public domain.
 * 
 * Typical pin layout used:
 * -----------------------------------------------------------------------------------------    ------------
 *             MFRC522      Arduino       Arduino   Arduino    Arduino          Arduino         ESP WROOM - 32
 *             Reader/PCD   Uno/101       Mega      Nano v3    Leonardo/Micro   Pro Micro
 * Signal      Pin          Pin           Pin       Pin        Pin              Pin
 * -----------------------------------------------------------------------------------------    ------------
 * RST/Reset   RST          9             5         D9         RESET/ICSP-5     RST               D22
 * SPI SS      SDA(SS)      10            53        D10        10               10                D5
 * SPI MOSI    MOSI         11 / ICSP-4   51        D11        ICSP-4           16                D23
 * SPI MISO    MISO         12 / ICSP-1   50        D12        ICSP-1           14                19
 * SPI SCK     SCK          13 / ICSP-3   52        D13        ICSP-3           15                18
 */

#include <SPI.h>
#include <MFRC522.h>

#define RST_PIN         22                // Configurable, see typical pin layout above
#define SS_PIN          5                 // Configurable, see typical pin layout above

MFRC522 mfrc522(SS_PIN, RST_PIN);         // Create MFRC522 instance

void setup() {
  Serial.begin(9600);                     // Initialize serial communications with the PC
  while (!Serial);                        // Do nothing if no serial port is opened (added for Arduinos based on ATMEGA32U4)
  SPI.begin();                            // Init SPI bus
  mfrc522.PCD_Init();                     // Init MFRC522
  delay(4);                               // Optional delay. Some board do need more time after init to be ready, see Readme
  mfrc522.PCD_DumpVersionToSerial();      // Show details of PCD - MFRC522 Card Reader details
  Serial.println(F("Scan PICC to see UID, SAK, type, and data blocks..."));
}

void loop() {
  // Reset the loop if no new card present on the sensor/reader. This saves the entire process when idle.
  if ( ! mfrc522.PICC_IsNewCardPresent()) {
    return;
  }

  // Select one of the cards
  if ( ! mfrc522.PICC_ReadCardSerial()) {
    return;
  }

  // Dump debug info about the card; PICC_HaltA() is automatically called
  
  Serial.println("Hello World!");
  mfrc522.PICC_DumpToSerial(&(mfrc522.uid));
}

```
## RFID RC522 - LED Lights
### Hardware Setup

| ESP | RGB |
| --- | --- |
| D25 | R |
| D26 | G |
| D27 | B |
| GND | GND |

### Software Setup


```
/*
 * --------------------------------------------------------------------------------------------------------------------
 * Example sketch/program showing how to read data from a PICC to serial.
 * --------------------------------------------------------------------------------------------------------------------
 * This is a MFRC522 library example; for further details and other examples see: https://github.com/miguelbalboa/rfid
 * 
 * Example sketch/program showing how to read data from a PICC (that is: a RFID Tag or Card) using a MFRC522 based RFID
 * Reader on the Arduino SPI interface.
 * 
 * When the Arduino and the MFRC522 module are connected (see the pin layout below), load this sketch into Arduino IDE
 * then verify/compile and upload it. To see the output: use Tools, Serial Monitor of the IDE (hit Ctrl+Shft+M). When
 * you present a PICC (that is: a RFID Tag or Card) at reading distance of the MFRC522 Reader/PCD, the serial output
 * will show the ID/UID, type and any data blocks it can read. Note: you may see "Timeout in communication" messages
 * when removing the PICC from reading distance too early.
 * 
 * If your reader supports it, this sketch/program will read all the PICCs presented (that is: multiple tag reading).
 * So if you stack two or more PICCs on top of each other and present them to the reader, it will first output all
 * details of the first and then the next PICC. Note that this may take some time as all data blocks are dumped, so
 * keep the PICCs at reading distance until complete.
 * 
 * @license Released into the public domain.
 * 
 * Typical pin layout used:
 * -----------------------------------------------------------------------------------------    ------------
 *             MFRC522      Arduino       Arduino   Arduino    Arduino          Arduino         ESP WROOM - 32
 *             Reader/PCD   Uno/101       Mega      Nano v3    Leonardo/Micro   Pro Micro
 * Signal      Pin          Pin           Pin       Pin        Pin              Pin
 * -----------------------------------------------------------------------------------------    ------------
 * RST/Reset   RST          9             5         D9         RESET/ICSP-5     RST               D22
 * SPI SS      SDA(SS)      10            53        D10        10               10                D5
 * SPI MOSI    MOSI         11 / ICSP-4   51        D11        ICSP-4           16                D23
 * SPI MISO    MISO         12 / ICSP-1   50        D12        ICSP-1           14                19
 * SPI SCK     SCK          13 / ICSP-3   52        D13        ICSP-3           15                18
 */

#include <SPI.h>
#include <MFRC522.h>

#define RST_PIN         22                // Configurable, see typical pin layout above
#define SS_PIN          5                 // Configurable, see typical pin layout above
#define redPin          25                //D25
#define greenPin        26                //D26
#define bluePin         27                //D27

MFRC522 mfrc522(SS_PIN, RST_PIN);         // Create MFRC522 instance
String uidToString(byte* uidByte, int size) {
  String cardID = "";
  for (byte i = 0; i < size; i++) {
    if(uidByte[i] < 0x10)
      cardID += (F(" 0"));
    else
      cardID += (F(" "));
    cardID += (uidByte[i]);
  } 
  return cardID;
}
void setup() {
  Serial.begin(9600);                     // Initialize serial communications with the PC
  while (!Serial);                        // Do nothing if no serial port is opened (added for Arduinos based on ATMEGA32U4)
  SPI.begin();                            // Init SPI bus
  mfrc522.PCD_Init();                     // Init MFRC522
  delay(4);                               // Optional delay. Some board do need more time after init to be ready, see Readme
  mfrc522.PCD_DumpVersionToSerial();      // Show details of PCD - MFRC522 Card Reader details
  Serial.println(F("Scan PICC to see UID, SAK, type, and data blocks..."));
   analogWrite(bluePin, 255);
}

void loop() {
  // Reset the loop if no new card present on the sensor/reader. This saves the entire process when idle.
  if ( ! mfrc522.PICC_IsNewCardPresent()) {
    analogWrite(redPin, 0);
    analogWrite(greenPin, 0);
   analogWrite(bluePin, 255);
    return;
  }

  // Select one of the cards
  if ( ! mfrc522.PICC_ReadCardSerial()) {
    return;
  }

  // Dump debug info about the card; PICC_HaltA() is automatically called
  
  Serial.println("Hello World!");
  byte b1[] = {0x6b, 0x8f, 0xd5, 0xab};
  byte* b2;
  b2 = mfrc522.uid.uidByte;
  bool isEqual = true;
  for(int i = 0; i<4; i++)
  {
    if(b1[i] != b2[i])
      isEqual = false;
  }
  if(isEqual){
   analogWrite(bluePin, 0);
    analogWrite(redPin, 0);
    analogWrite(greenPin, 255);
    // wait for 30 milliseconds to see the dimming effect
    delay(30);
  }
  else {
   analogWrite(bluePin, 0);
    analogWrite(redPin, 255);
    analogWrite(greenPin, 0);
    // wait for 30 milliseconds to see the dimming effect
    delay(30);
  }
    
}
```
With this code, should turn LED blue until a card is scanned and then will turn Green if Card UID has permission and red otherwise.

***
# LCD I2C 16x2
### Hardware Setup
| LCD | ESP32 |
| --- | --- |
| GND | GND |
| VCC | 5V |
| SDA | D21 |
| SCL | D22 |

These pins have the same names in TTGO T Display if it is used, there is no need to change pin numbers (code does not declare them).

### Software Setup 

First, run this code to scan for LCD Screen, should give you the address (probably 0x27);
```
#include <Wire.h>
 
void setup() {
  Wire.begin();
  Serial.begin(115200);
  Serial.println("\nI2C Scanner");
}
 
void loop() {
  byte error, address;
  int nDevices;
  Serial.println("Scanning...");
  nDevices = 0;
  for(address = 1; address < 127; address++ ) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();
    if (error == 0) {
      Serial.print("I2C device found at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
      nDevices++;
    }
    else if (error==4) {
      Serial.print("Unknow error at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
    }    
  }
  if (nDevices == 0) {
    Serial.println("No I2C devices found\n");
  }
  else {
    Serial.println("done\n");
  }
  delay(5000);          
}
```

Next you want to run this code which will print to the LCD Screen "Hello World!" firstly in the first line of LCD Screen and then on the the other line.

```
#include <LiquidCrystal_I2C.h>

// set the LCD number of columns and rows
int lcdColumns = 16;
int lcdRows = 2;

// set LCD address, number of columns and rows
// This 0x27 is the address we got in the scan of the previous code, adjust accordingly.
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows);  

void setup(){
  // initialize LCD
  lcd.init();
  // turn on LCD backlight                      
  lcd.backlight();
}

void loop(){
  // set cursor to first column, first row. Treat as an Array 
  lcd.setCursor(0, 0);
  // print message
  lcd.print("Hello, World!");
  delay(1000);
  // clears the display to print new message
  lcd.clear();
  // set cursor to first column, second row
  lcd.setCursor(0,1);
  lcd.print("Hello, World!");
  delay(1000);
  lcd.clear(); 
}
```

# Station Setup 

This is the hardware and software setup of the local station with a RFID RC522 card scanner, LED lights, LCD screen and two buttons.

This is the base for every Station in our lab.

LED Light is blue by default, scanning a card with the RFID should print to our LCD screen the UID to our card and if access is granted or denied as well as turn LED light green or red accordingly.

This example checks for a specifc card UID and only gives access to it, any other card will be denied.

We have two buttons as well: On Demand Configuration button, defined to GPIO 13 in our library StationConfigsManager, and A Scan Only option button, which you can press to scan your card and find your UID without requesting access to the station.


## Hardware Setup

### RFID

| ESP | RFID |
| --- | --- |
| 3V3 | 3.3V |
| D4 | RST |
| GND | GND |
| D19 | MISO |
| D23 | MOSI |
| D18 | SCK |
| D5 | SDA |

### LED Light

| ESP | RGB |
| --- | --- |
| D25 | R |
| D26 | G |
| D27 | B |
| GND | GND |

### LCD Screen

| LCD | ESP32 |
| --- | --- |
| GND | GND |
| VCC | 5V |
| SDA | D21 |
| SCL | D22 |

### Button

A button should be connecting one leg to GND and the other to a digital pin, in our case D13

## Software Setup

```
#include <LiquidCrystal_I2C.h>
#include <SPI.h>
#include <MFRC522.h>
#include "StationConfigsManager.h"


//LCD initalize
int lcdColumns = 16;
int lcdRows = 2;
LiquidCrystal_I2C lcd(0x27, lcdColumns, lcdRows); 

//RFID initalize
#define RST_PIN         4
#define SS_PIN          5

//Light initalize
#define RED_PIN          25                //D25
#define GREEN_PIN        26                //D26
#define BLUE_PIN         27                //D27

//Scan Card ID Button initalize
#define SCAN_PIN      12                //D12



MFRC522 mfrc522(SS_PIN, RST_PIN);         // Create MFRC522 instance

void setUpRFID() {
  while (!Serial);                        // Do nothing if no serial port is opened (added for Arduinos based on ATMEGA32U4)
  SPI.begin();                            // Init SPI bus
  mfrc522.PCD_Init();                     // Init MFRC522
  delay(4);                               // Optional delay. Some board do need more time after init to be ready, see Readme
  mfrc522.PCD_DumpVersionToSerial();      // Show details of PCD - MFRC522 Card Reader details
}

void turnOnBlueLight() {
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 0);
  analogWrite(BLUE_PIN, 255);
}

void setUpLCD() {
  lcd.init();                   
  lcd.backlight();
}

void grantAccess() {
  // Printing Access Granted Message on the LCD
  lcd.setCursor(0, 1);
  lcd.print("Access Granted!");
  // Trun Green Light On
  analogWrite(BLUE_PIN, 0);
  analogWrite(RED_PIN, 0);
  analogWrite(GREEN_PIN, 255);
}

void denyAccess() {
  // Printing Access Denied Message on the LCD
  lcd.setCursor(0,1);
  lcd.print("Access Denied!");
  // Trun Red Light On
  analogWrite(BLUE_PIN, 0);
  analogWrite(RED_PIN, 255);
  analogWrite(GREEN_PIN, 0);
}

//prints the UID to the LCD 
void printUIDToLCD(byte* b2, int size, int row)
{
  int j = 0;
  byte f = byte(15);
  byte zero = 0;
  for(int i = 0; i<4; i++)
  {
    if(b2[i] <= f && b2[i] >= zero)
    {
      lcd.setCursor(j,row);
      lcd.print(0);
      lcd.setCursor(j+1,row);
      lcd.print(b2[i], HEX);
    }
    else
    {
      lcd.setCursor(j,row);
      lcd.print(b2[i], HEX);  
    }
    j+=3;
  }
}

void setup() {
  setupStationConfigs();
  setUpRFID();
  setUpLCD();
  pinMode(SCAN_PIN, INPUT_PULLUP);

  // In case we want to reconfigure -> hold button + click on restart1
  while(onDemandConfigStation());
}

void loop() {
  // Reset the output lights and screen
  lcd.clear();
  turnOnBlueLight();
  int button_state = digitalRead(SCAN_PIN);
  if(button_state == LOW) {
    lcd.setCursor(0, 0);
    lcd.print("READY TO SCAN");
    delay(2000);
    // There is no new present
    if ( ! mfrc522.PICC_IsNewCardPresent()) return;
    //
    if ( ! mfrc522.PICC_ReadCardSerial()) return;
    
    byte* b2;
    b2 = mfrc522.uid.uidByte;
    int size = mfrc522.uid.size;
    printUIDToLCD(b2, size, 1);
  }
  else {
    // There is no new present
    if ( ! mfrc522.PICC_IsNewCardPresent()) return;
    // 
    if ( ! mfrc522.PICC_ReadCardSerial()) return;
  
    // There is a valid card present
    // Check if card has access or not.
    //TODO: This is a simple example, when we create Database, will send a request and recieve answer instead of using b1 and a loop.
    byte b1[] = {0x6b, 0x8f, 0xd5, 0xab};
    byte* b2;
    b2 = mfrc522.uid.uidByte;
    int size = mfrc522.uid.size;
    printUIDToLCD(b2, size, 0);
    
    // b2 is the scanned card
    delay(1000);
    bool isEqual = true;
    for(int i = 0; i<4; i++)
    {
      if(b1[i] != b2[i])
        isEqual = false;
    }
  
    // Check if we need to grand the access or deny it.
    if(isEqual){
      grantAccess();
      //Serial.println("ACCESS");
    }
    else {
      denyAccess();
      //Serial.println("NO ACCESS");
    }
  }

  // Print the result for 5 secs!
  delay(5000); 
}
```