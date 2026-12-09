#include <Wire.h>
#include <LiquidCrystal_I2C.h>

// I2C address is usually 0x27. If the LCD stays blank, try 0x3F.
LiquidCrystal_I2C lcd(0x27, 16, 2);

const int IR_SENSOR_PIN = 2;  // IR sensor OUT -> D2
const int RELAY_PIN     = 3;  // Relay IN      -> D3

void setup() {
  Serial.begin(9600);
  pinMode(IR_SENSOR_PIN, INPUT);
  pinMode(RELAY_PIN, OUTPUT);

  // Keep wireless transmitter OFF initially
  digitalWrite(RELAY_PIN, LOW);

  lcd.init();
  lcd.backlight();
  lcd.setCursor(0, 0);
  lcd.print("SOLAR WIRELESS");
  lcd.setCursor(0, 1);
  lcd.print("EV CHARGER READY");
  delay(2000);
  lcd.clear();
}

void loop() {
  // IR sensor outputs LOW when the EV is parked over the pad
  bool carDetected = (digitalRead(IR_SENSOR_PIN) == LOW);

  if (carDetected) {
    digitalWrite(RELAY_PIN, HIGH);   // Relay ON -> wireless TX ON
    lcd.setCursor(0, 0);
    lcd.print("CAR DETECTED    ");
    lcd.setCursor(0, 1);
    lcd.print("CHARGING ON     ");
  } else {
    digitalWrite(RELAY_PIN, LOW);    // Relay OFF -> wireless TX OFF
    lcd.setCursor(0, 0);
    lcd.print("PLACE EV ON PAD ");
    lcd.setCursor(0, 1);
    lcd.print("CHARGING OFF    ");
  }
  delay(250);
}
