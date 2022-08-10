# System macro
Refer to [BlueRetro mapping reference](https://docs.google.com/spreadsheets/d/e/2PACX-1vT9rPK2__komCjELFpf0UYz0cMWwvhAXgAU7C9nnwtgEaivjsh0q0xeCEiZAMA-paMrneePV7IqdX48/pubhtml) for specific buttons.

* Disconnect controller: Main Left Trigger + Main Right Trigger + Middle Left (Start) + Face Down  
* System reset: Main Left Trigger + Main Right Trigger + Middle Left (Start) + Face Left  
* Toggle Pairing mode on/off: Main Left Trigger + Main Right Trigger + Middle Left (Start) + Face Right  
* Factory Reset: Main Left Trigger + Main Right Trigger + Middle Left (Start) + Face Up + D-pad Up  
* Deep Sleep: Main Left Trigger + Main Right Trigger + Middle Left (Start) + Face Up + D-pad Down  


# LED usage (IO17)
* Solid: An error occurred, try power cycle, check serial logs for detail.
* Pulsing: Bluetooth inquiry mode enable (new pairing).
* Off: No error and Bluetooth inquiry mode disabled.

***

### NOTE: Further options require the use of a Desktop or Android version of the Chrome web browser

# Configure unit
Power on the RetroRosetta unit and connect via Web Bluetooth at https://blueretro.io/ to configure the adapter.
**The config mode is only available if no controller is connected. Supported only in Desktop or Android Chrome**

# Update firmware
1. Download the latest firmware from [BlueRetro](https://darthcloud.itch.io/blueretro/purchase)
2. Go to https://blueretro.io/ota.html and connect to your BlueRetro adapter (make sure it's powered on with no controller connected).
3. Select the BlueRetro*.bin you want then click Update Firmware button.  
**Via PC Chrome the update should take around 5 minutes, with Android Chrome it will take around 45 minutes.**