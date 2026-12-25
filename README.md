<!--
SPDX-FileCopyrightText: 2021 Katie Mulliken <katie@mulliken.net>

SPDX-License-Identifier: Apache-2.0
-->

![Buy me a coffee](https://img.buymeacoffee.com/button-api/?emoji=&slug=seckatie&button_colour=BD5FFF&font_colour=ffffff&font_family=Cookie&outline_colour=000000&coffee_colour=FFDD00)


# Home Assistant - Wyze Integration

> [!IMPORTANT]
> **This is a fork of [SecKatie/ha-wyzeapi](https://github.com/SecKatie/ha-wyzeapi) by Katie Mulliken**, which does
> nearly all of the work here. It adds Wyze Sense Hub sensors and fixes for the Home Monitoring alarm panel, until they
> are available in the original. If you don't need those, use the original.

### What this fork changes

| | Original 0.1.44 | This fork |
|---|---|---|
| Door, motion and leak sensors, temperature and humidity, with battery levels | Not available | Available, updated every 30 seconds |
| Arming from Home Assistant without a code | Rejected, unless you set a default code | Works (Wyze doesn't use a code) |
| While the system is arming | Shows disarmed | Shows arming |
| Before Wyze reports a state | Shows disarmed | Shows unknown |

It can't show when the alarm has been **triggered**, and sensor changes can take 30 seconds to appear. Don't rely on it as
your only alarm; keep notifications on in the Wyze app.

Versions follow the original: `0.1.44.1` is the first release of this fork based on `0.1.44`.

### Credits

* [SecKatie](https://github.com/SecKatie) and the contributors to [ha-wyzeapi](https://github.com/SecKatie/ha-wyzeapi)
  and [wyzeapy](https://github.com/SecKatie/wyzeapy)
* [crazytimmy](https://github.com/crazytimmy), who wrote the hub sensor support in
  [SecKatie/ha-wyzeapi#929](https://github.com/SecKatie/ha-wyzeapi/pull/929) that this fork builds on
* [jfarmer08](https://github.com/jfarmer08) and the maintainers of
  [homebridge-wyze-smart-home](https://github.com/wyze-smart-home/homebridge-wyze-smart-home), used as the reference for
  polling and leak sensor values

## About the integration

This is a custom component to allow control of various Wyze devices in Home Assistant using the unofficial API. Please
note this mimics the Wyze app and therefore access may be cut off at anytime.

### Highlights of what **WyzeApi** can do

* Control Wyze Bulbs as lights through HA
* Control Wyze Plugs as switches through HA
* Use Wyze Cameras as motion sensors **NOTE:** Disabled following API usage incident with Wyze
* Turn on and off Wyze Cameras
* Lock, unlock, and view status of lock and door for the Wyze Lock

### Potential Downsides

* This is an unofficial implementation of the api and therefore may be disabled or broken at anytime by WyzeLabs
* ~~***It requires two factor authentication to be disabled on your account***~~ 
* ***Two Factor Authentication is supported as of version 2021.9.2***

## Funding

If you like what I have done here and want to help I would recommend that you firstly look into supporting Home
Assistant. You can do this by purchasing some swag from their [store](https://teespring.com/stores/home-assistant-store)
or paying for a Nabu Casa subscription. None of this could happen without them.

After you have done that if you feel like my work has been valuable to you I welcome your support through BuyMeACoffee or Github Sponsers in the right hand menu.

## Requirements

Home Assistant **2026.11.0 or newer**. HACS installs the Wyze library
automatically.

See [what changed in 0.1.44.1](RELEASE_NOTES.md) before updating.

## Installation using Marketplace (formerly HACS)

If you have the original installed, uninstall it from the Marketplace first, but leave the integration set up in _Devices
and services_. This fork uses the same `wyzeapi` domain, so it keeps your login, entities and automations.

1. Navigate to _Marketplace_ under the _Settings_ interface
2. Select _Add from link_ and enter `https://github.com/yargok/ha-wyzeapi`
3. Install the integration
4. Restart HA
5. Navigate to _Integrations_ in the config interface.
6. Click _ADD INTEGRATION_
7. Search for _Wyze Home Assistant Integration_
   **NOTE:** If _Wyze Home Assistant Integration_ does not appear, hard refresh the browser (ctrl+F5) and search again
9. Enter your email, password, keyid & apikey when prompted.
   **NOTE:** If you do not know how to generate your keyid & apikey, please see the following official Wyze documentation: [Creating an API Key](https://support.wyze.com/hc/en-us/articles/16129834216731-Creating-an-API-Key)
10. Click _SUBMIT_ and profit!

## Usage

* Entities will show up as `light.<friendly name>`, `switch.<friendly name>`, `binary_sensor.<friendly name>`
  or `lock.<friendly name>` for example (`light.livingroom_lamp`).
* Instructions for interacting with lights can be found here: https://www.home-assistant.io/integrations/light/
    * Switches: https://www.home-assistant.io/integrations/switch/
    * Camera motion sensors: https://www.home-assistant.io/integrations/binary_sensor/

## Contributing

The default development environment uses Python 3.14.2 or newer (below 3.15)
and Home Assistant 2026.11.0. Compatibility CI tests the minimum supported HA
version with only the manifest requirements, the way HACS installs it.

* For development contributions please join our IRC channel #wyzeapi on Libre.Chat
* For instructions on intercepting data from the Wyze app see: https://mulliken.net/p/intercepting-pinned-tls-connections-on-android/

## Support

If you need help with anything then please connect with the community!

* Visit us on IRC at librechat in the #wyzeapi channel!
* Visit the discussions tab on this repo
* For bugs or feature requests create an issue
* Check out the [wiki](https://github.com/SecKatie/ha-wyzeapi/wiki)!

## Reporting an Issue

1. Setup your logger to print debug messages for this component by adding this to your `configuration.yaml`:
    ```yaml
    logger:
     default: warning
     logs:
       custom_components.wyzeapi: debug
       wyzeapy: debug
    ```
2. Restart HA
3. Verify you're still having the issue
4. File an issue in this Github Repository (being sure to fill out every provided field)

