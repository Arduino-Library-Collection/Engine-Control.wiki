> [!CAUTION]
> A H-Bridge is required to control a DC motor with this library

**Content**

* [Get Started](#get-started)
* [Functions](#functions)
  * [moveDirectCurrent](#moveDirectCurrent)

# Get Started

```ino
struct setup pin[i] = { input1, input2, dc };
```

**Description** Set the required pins

**Parameters**
* `[i]` Number of the instance
* `input1` IN1 Pin
* `input2` IN2 Pin
* `dc` DC Pin

**Example**

```ino
struct setup pin1 = { 1, 2, 3 };
```

## Functions

### moveDirectCurrent

```ino
moveDirectCurrent(int i, int mode1, int mode2, const speed);
```

**Description** Control the Direct Current motor

**Parameters**
* `i` Pin Number defined in the Setup
* `mode` LOW or HIGH defined as 0 or 1
* `speed [optional]` Maximum Value of the rotation is 255

**Example**

```ino
moveDC(1, 1, 0, 200);
```