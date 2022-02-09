## Status Message

**example**: fa 14 33 35 30 43 00 10 69 00 00 00 80 02 ff ff 5f 00 00 00 00 00 c4

{prefix:4}{temp:6}{tempUnit:2}{pump:1}{heater:1}{light?:1} ?? ?? ?? {status:2}

* prefix = fa 14
* temp = 33 35 30 = 340 or "---" when temp unknown
* tempUnit = 43 = C or "-" when temp unknown
* pump = 0/2/8 (off, pump1on, pump2on)
* heater = 0/1/2 (off, on, flashing)
* light possibly? = 0/3/9 (off, on,  unknown - both pump1 and pump2 on)
* status = 00/04 (idle, blower/pump3 on)