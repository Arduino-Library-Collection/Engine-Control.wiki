# Get Started

```ino
struct setup pin[i] = { int servo };
```

**Description** Configure the details

**Parameters**
* `servo` Pin of the servo

**Example**

```ino
struct setup pin[i] = {5};
```

# Functions

## attachServo

```ino
attachServo(int i, int pin);
```

**Description** Attach the Servo to a pin

**Parameters**
* `i` Index of the setup pin
* `pin` Pin of the servo

**Example**

```ino
attachServo(int i, int pin);
```

## moveServo

```ino
moveServo(int i, int angle);
```