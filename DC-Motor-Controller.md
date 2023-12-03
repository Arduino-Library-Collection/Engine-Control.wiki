> [!CAUTION]
> A H-Bridge is required to control a DC motor with this library

### Setup

```ino
struct setup pin[i] = { input1, input2, dc }
```

### Functions

#### moveDC

```ino
moveDC(int mode, const speed);
```