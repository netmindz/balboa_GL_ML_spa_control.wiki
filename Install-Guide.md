# Parts List
* ESP32 or ESP8266 (ESP32 preferred)
* RS485 adapter - (https://www.amazon.co.uk/gp/product/B07DN115BZ)
* 5v to 3.3V level shifter
* 8 pin Micro ATX 3mm connector - (https://www.digikey.co.uk/en/products/detail/molex/2147562082/12180458)
* 5V PSU (https://www.amazon.co.uk/Power-Module-DC-DC-Supply-Converter/dp/B071ZRXKJY)

## Parts Notes
Best to use the new automatic RX/TX RS485 adapters rather than the older MAX485 RE/DE ones

As the controller board has multiple top panel connectors, we use or own. Do not try and use Y splitter

Do NOT connect pins 2, 4 or 5 directly to the ESP!

# Wiring
![160260243-c27b434c-71e8-42cb-9c65-6f359e59aed2](https://user-images.githubusercontent.com/442066/163555400-60b982ef-be21-4256-8447-578924b0d1cc.png)
* Pin1 - RS485 - B
* Pin3 - RS485 - A
* Pin4 - 5v digital pin
* Pin5 - 5v digital pin - Panel Select
* Pin6 - 9v connect to PSU +
* Pin8 - GND connect to PSU- / PSU GND

