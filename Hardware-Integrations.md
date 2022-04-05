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
