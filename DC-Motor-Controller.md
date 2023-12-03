> [!CAUTION]
> A H-Bridge is required to control a DC motor with this library

### Setup

```ino
struct setup pin[i] = { input1, input2, dc }
```

`[i]`
Number of the instance

`input1`
IN1 Pin

`input2`
IN2 Pin

`dc`
DC Pin

### Functions

#### moveDC

```ino
moveDC(int mode, const speed);
```