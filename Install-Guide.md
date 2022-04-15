# Parts List
* ESP32 or ESP8266 (ESP32 preferred)
* RS485 adapter - (https://www.amazon.co.uk/gp/product/B07DN115BZ)
* 8 pin Micro ATX 3mm connector (optional) (https://www.molex.com/molex/products/part-detail/crimp_housings/0430250800)
* 5V PSU (https://www.amazon.co.uk/Power-Module-DC-DC-Supply-Converter/dp/B071ZRXKJY)

## Parts Notes
Best to use the new Automatic RX/TX  rather than the older RE/DE ones

As the controller board has multiple top panel connectors, neater to connect ESP as if were new panel, you can also however splice your existing cable to create a "Y-cable" as he ports on the controller board
![160260243-c27b434c-71e8-42cb-9c65-6f359e59aed2](https://user-images.githubusercontent.com/442066/163555252-06282580-6706-4cb5-bcb7-2a4e56aa5ad1.png)
 are all just in parallel anyway. If you do go round the route of using your own connector, note the link I've sent is just for the connector, much better to try and buy pre-assembled cable

# Wiring
![160260243-c27b434c-71e8-42cb-9c65-6f359e59aed2](https://user-images.githubusercontent.com/442066/163555400-60b982ef-be21-4256-8447-578924b0d1cc.png)
* Pin1 - RS485
* Pin3 - RS485
* Pin6 - 9v connect to PSU +
* Pin8 - GND connect to PSU- / PSU GND

