# Automatic-solar-panel-tracker
To design an automatic solar panel tracking prototype

#include <Servo.h>

Servo trackerServo;

const int leftSensorPin = A0;
const int rightSensorPin = A1;
const int servoPin = 9;

int servoAngle = 90;       // Start centered at 90 degrees
const int tolerance = 30;  // Deadband to stop motor jitter

void setup() {
  trackerServo.attach(servoPin);
  trackerServo.write(servoAngle);
  Serial.begin(9600);
  delay(500);
}

void loop() {
  // Note: On most LM393 modules, brighter light produces a LOWER analog value
  int leftLight = analogRead(leftSensorPin);
  int rightLight = analogRead(rightSensorPin);
  int diff = leftLight - rightLight;

  Serial.print("Left: ");
  Serial.print(leftLight);
  Serial.print(" | Right: ");
  Serial.print(rightLight);
  Serial.print(" | Angle: ");
  Serial.println(servoAngle);

  // Move toward whichever sensor has a lower reading (more light)
  if (abs(diff) > tolerance) {
    if (leftLight < rightLight) {
      servoAngle++;
    } else {
      servoAngle--;
    }
    servoAngle = constrain(servoAngle, 10, 170); // Prevent straining servo limits
    trackerServo.write(servoAngle);
  }

  delay(30); // Controls tracking speed
}