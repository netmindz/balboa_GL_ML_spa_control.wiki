See: https://github.com/netmindz/balboa_GL_ML_spa_control/discussions/3

## Status Message (S)

**example**: fa 14 33 35 30 43 00 10 69 00 00 00 80 02 ff ff 5f 00 00 00 00 00 c4 ... etc

{prefix:4}{temp:6}{tempUnit:2}{pump:1}{heater:1}{light?:1} ?? ?? ?? {status:2}


* prefix = fa 14
* temp = 33 35 30 = 340 or "---" when temp unknown
* tempUnit = 43 = C or "-" when temp unknown
* pump = 0/2/8 (off, pump1on, pump2on)
* heater = 0/1/2 (off, on, flashing)
* light possibly? = 0/3/9 (off, on,  unknown - both pump1 and pump2 on)
* status = 00/04 (idle, blower/pump3 on)

### Repeating

We see the following message (let's call S1)
```
fa140800e90008008002ffff5d000000000095
```

then the slighting longer (let's call S2) - length differs

```
fa140800e90008008002ffff5d000000000095fb0603450e0000ff74
```
vs
```
fa140800e90008008002ffff5d000000000095fb0603450e0007f8
```

then will repeat (S1 again)

```
fa140800e90008008002ffff5d000000000095
```


## Unknown Message (U)

```
ae0d000000000000000000000000002d
```

### Repeating

This message also follows the same pattern of short (U1), longer form (U2), short again (U1)

The longer form does vary in length, e.g 

```
ae0d000000000000000000000000002dfb0603450e0006f918
```
vs
```
ae0d000000000000000000000000002dfb0603450e0007f8
```

# Message Stream

S1,S2,S1,U1,U2,U1 (and repeat)

