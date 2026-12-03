### Network Setup from Linux Host

  Connect the USB cable between the host and USB ECM device.
- Detect the USB network interface: `ip link`
- Enable the host interface: `sudo ip link set enx00005e005301 up`
- Assign a static IP address to the host: `sudo ip addr add 192.168.10.1/24 dev enx00005e005301`
- Verify the host IP address: `ip addr show enx00005e005301`
- Verify the device IP address: `ip addr show usb0`
- Ping the USB ECM device from the host: `ping -c 4 192.168.10.2`
- Confirm successful communication by receiving ping replies.


## Install smpmgr 

`pip install smpmgr`

## Read Images 

`smpmgr --ip 192.168.68.167       --mtu 256        image state-read`

## upload an image 

`smpmgr --ip 192.168.68.167       --mtu 256        image upload build/usb_ecm/zephyr/zephyr.signed.bin`

## Confirm an Image 

` smpmgr --ip 192.168.68.167 --mtu 256 image state-write 0C24E77A3948D3FFD333D8D5514982FAF4E0677AB92CD73C38833D7B05D9C9B0`

## Reboot into Image 

`smpmgr --ip 192.168.68.167        --mtu 256        os reset`
