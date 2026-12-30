const int pirPin = 6;
const int ledPin = 7;

void setup() {
  pinMode(pirPin, INPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  int motion = digitalRead(pirPin);
  digitalWrite(ledPin, motion);
  delay(100);
}# fusion-hackathon