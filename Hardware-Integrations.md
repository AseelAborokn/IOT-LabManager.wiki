# NFC PN532 & RFID Hardware Integration to ESP32


## NFC PN532 - SPI Protocol

### Hardware Setup

| ESP | NFC |
| --- | --- |
| GND | GND |
| VIN | VCC |
| D18 | SCK |
| D19 | MISO |
| D23 | MOSI |
| D21 | SS |
| EN | RSTO |

### Code

`// for SPI Communication
#include <SPI.h>
#include <PN532_SPI.h>
#include <PN532.h>
#include <NfcAdapter.h>
PN532_SPI interface(SPI, 21); // create a PN532 SPI interface with the SPI CS terminal located at digital pin 10
NfcAdapter nfc = NfcAdapter(interface); // create an NFC adapter object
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
}`

Should successfully scan student's card and print out UID.