# Installing THiNXLib for NodeJS

## Raspberry Pi

_Seeking contributors here._

## Onion Omega 2+

1. Connect to your Onion Omega 2+ using Terminal (the web console is missing Paste function).

2. Enable LEDE repositories for OPKG by uncommenting `reboot_packages` in `nano /etc/opkg/distfeeds.conf`

3. Update OPKG repositories with: `opkg update`

4. Install unzip, node.js and npm: `opkg install unzip nodejs npm git git-http`

5. Download sources: `wget https://github.com/suculent/thinx-firmware-js/archive/master.zip`

6. Unzip and enter directory: `unzip master.zip && cd thinx-firmware-js-master`

7. Install dependencies: `npm install .`

8. Disable MQTT's readable stream as it is not supported on this HW: `export READABLE_STREAM="disable"`

8. Run THiNX Client: `node index.js`