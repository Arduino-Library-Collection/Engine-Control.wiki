> [!CAUTION]
> A H-Bridge is required to control a DC motor with this library

# Get Started

```ino
DirectCurrentConfig pin[i] = { input1, input2, dc };
```

**Description** Configure the functions

**Parameters**
* `[i]` Number of the setup profile
* `input1` IN1 Pin
* `input2` IN2 Pin
* `dc` DC Pin

**Example**

```ino
DirectCurrentConfig pin1 = { 1, 2, 3 };
```

# Functions

## moveDirectCurrent

```ino
moveDirectCurrent(int i, int mode1, int mode2, const speed);
```

**Description** Control the Direct Current motor

**Parameters**
* `i` Index of the setup pin
* `mode` LOW or HIGH defined as 0 or 1
* `speed [optional]` Maximum Value of the rotation is 255

**Example**

```ino
moveDirectCurrent(1, 1, 0, 200);
```