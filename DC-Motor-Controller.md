### Functions

#### attachInput1

```ino
attachInput1(int pin);
```

#### attachInput2

```ino
attachInput2(int pin);
```

#### Input1

```ino
Input1(int mode, int speed);
```

`pin → Int`

`ⓘ required`

DC Motor Input Pin [ Forward or Backward Pin ]

`dc_pin → Int`

`ⓘ required`

DC Motor Pin

`mode → Int`

`ⓘ required`

`Values`

- `0` Disables the Engine
- `1` Enables the Engine

`speed → Int`

`ⓘ optional`

`Min. Value`

- `0`

`Max. Value`

- `240`

Speed of the rotation

### Example

```ino
dc_control(13, 12, 1, 210);
```