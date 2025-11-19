Build an image which automatically connects to the provided WiFi.

This is a very simple system which includes one of the built-in config files, overrides some settings and uses a custom layer to:

* Install the packages needed for starting the WiFi
* Install and run the set_wlan function from raspberrypi-sys-mods/imager_custom to enable the WiFi

```text
examples/wifi/
|-- config
|   `-- wifi.yaml
|-- layer
|   `-- wifi-config.yaml
`-- README.md
```

The hash can be find using the wpa_passphrase tool in the `wpasupplicant` package:

```text
> wpa_passphrase MyWiFi Th3WiFiP4ss
network={
        ssid="MyWiFi"
        #psk="Th3WiFiP4ss"
        psk=6352edd0cfd111cd74315a6d144c2b52caace34f2982b4dd457c9f526169961a
}
```

Usage of `-S` allows rpi-image-gen to locate the config file automatically because the source directory (`./examples/wifi/`) is prioritised in the search path.

```bash
rpi-image-gen build -S ./examples/wifi/ -c wifi.yaml
```
