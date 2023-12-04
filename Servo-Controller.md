# Get Started

```ino
ServoConfig pin[i] = { int servo };
```

**Description** Configure the functions

**Parameters**
* `[i]` Number of the setup profile
* `servo` Pin of the servo

**Example**

```ino
ServoConfig pin1 = {5};
```

# Functions

## moveServo

```ino
moveServo(int i, int angle);
```

**Description** Move a servo

**Parameters**
* `i` Index of the setup configuration
* `angle` Angle to rotate