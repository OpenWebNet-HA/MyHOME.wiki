Once your gateway is integrated in Home-Assistant, you can start adding your different devices.  
This configuration needs to take place in the `/config/myhome.yaml` file. (This means the file is in the same folder as your main Home-Assistant `configuration.yaml`)

The file is structured as follows:

```yaml
f454:
  mac: '00:03:50:xx:xx:xx'
  light:
    [...]
  switch:
    [...]
  cover:
    [...]
  climate:
    [...]
  binary_sensor:
    [...]
  sensor:
    [...]
```
It is absolutely **mandatory** and critical that you supply your gateway's correct MAC address, as this is what is used as an identifier and will link the devices in the config to your gateway in Home-Assistant.

Each platform (`light`, `cover`, `climate`, etc...) then follows a similar structure detailed below.  
A somewhat complete sample config can be found [here](Sample-config-(v0.9-and-up))

# Lights
For clarity, the OpenWebNet elements of WHO 1 have been split in two domains, first and obvious one is lights:

```yaml
  light:
    garage:
      where: '01'
      name: Garage
      dimmable: False
      manufacturer: Arnould
      model: 64391
    dining_room:
      where: '17'
      name: Dining room
      dimmable: False
      manufacturer: BTicino
      model: F411U2
    main_bedroom_1:
      where: '23'
      interface: '2'
      name: Main bedroom
      dimmable: True
      manufacturer: BTicino
      model: F418
```
Here, as almost everywhere throughout this configuration, `where` is the OpenWebNet address of your device (the 'APL').  
`interface` is the optional Bus interface ID when you use a `F422` BUS-BUS Interface (such as the OpenWebNet message address would be `<where>#4#<interface>`)  
`name` is a required "friendly name".  
`dimmable` is an optional boolean defaulting to `False` that you need to set to `True` if your device supports dimming. (Only "F418" and "F418U2" DIN modules seem to do to this day)  
`manufacturer` and `model` are optional and purely cosmetic (as they are reported in the device detail in Home-Assistant's interface).