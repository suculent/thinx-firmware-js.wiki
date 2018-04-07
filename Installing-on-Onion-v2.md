# Init
## Device factory reset & Setup
If you are starting from scratch, reset Omega to factory defaults by `power on, than press and hold reset for 10 sec`

Connect your computer to Omega's wifi `Omega-XXXX` with default password `12345678`.

Open http://omega-XXXX.local (or 192.168.3.1) in your browser and login as `root` with default password `onioneer`. Follow instructions onscreen to connect Omega's wifi to your local network and to perform firmware update (or see https://docs.onion.io/omega2-docs/first-time-setup.html).

We suggest NOT to [install Console](#console) at the end of init process to save some space. It can be installed later.

## Connecting to SSH

To work with shell or when Onion's web console is broken (you can see only Index of /console/), connect to device with secure shell:

```
ssh onion-XXXX.local -l root
```

Tell Omega to know your local wifi:

```
wifisetup
```

Than re-connect your computer to local wifi and log back into Omega to start THiNX Installation.

## Device Storage Notice
Onion Omega2 device has not enough resources to install all THiNX dependencies. You will need to start with external storage drive (SD or USB). Luckily, it is plug&play and also suitable for holding a swap file, that will help you free some system resources during installation.

## Enabling Swap on External Storage
Based on [Extending Omega Storage Memory](https://docs.onion.io/omega2-docs/extending-omega-memory.html)

```
opkg update
opkg install swap-utils block-mount
```

Insert SD card or USB stick, it will be mounted automatically into `/tmp/mount/` as SD-P1, USB-A1 etc.

NOTE: Storage should have the Ext2/3/4 filesystem (see [below](#extformat)), or errors with permissions will occur.

Create swap file on USB storage
```
dd if=/dev/zero of=/tmp/mounts/USB-A1/swap.page bs=1M count=256
sudo chmod 600 /tmp/mounts/USB-A1/swap.page
```

Enable swapping
```
mkswap /tmp/mounts/USB-A1/swap.page
swapon /tmp/mounts/USB-A1/swap.page
```

Verify the result - watch for /swap values
```
free
```

## Out of Memory Issues
If you are encountering Out of Memory issues with npm, try to free some space or install dependencies manually. You can also enable more aggressive swapping. This will free some RAM, but can hurt a performance:
```
echo 80 > /proc/sys/vm/swappiness
```
To keep this after reboot add line to `/etc/sysctl.conf`:
```
vm.swappiness=80
```

# Installation

## Git
Install Git and root certificates bundle to handle https. It is also one of firmware's dependency:
```
opkg install git git-http ca-bundle
```

Go to your external storage, clone THiNX device firmware and enter the /thinx-device-js folder:
```
git clone https://github.com/suculent/thinx-firmware-js.git
cd thinx-firmware-js
```

If you want to save some trouble with memory and space issues, remove the `snyk` dependency line from `package.json` now. **This is not recommended for production installs.**

## npm
```
opkg install npm
```

## THiNX Firmware
"The trickiest part"

Prepare device to install node modules that takes about 4 mins - until now it consumed at least 65% of internal storage, so it might fail on Low mem or Low space. Free as much space is possible now, you can uninstall git for a while.

Increase node memory limit
```
env NODE_OPTIONS=--max-old-space-size=4096
```

Snyk module should be installed first as it needs most resources to build
```
node --max-old-space-size=4096 `which npm` install snyk --production --verbose
```

Install rest of dependencies
```
npm cache clean

node --max-old-space-size=4096 `which npm` install ./ --production --verbose
```

If error occurs, try to free more resources (see [below](#space)), check swapping, remove `./node_modules` content (but you might want to keep modules, which succeeded) and repeat npm install process.

# Running THiNX App
If you haven't done yet, go to [Remote THiNX Management Console](https://rtm.thinx.cloud), where you can create your API key, get owner id and control your device afterwards.

Finally, paste your owner id and API key into /conf/config.json

Change `!#/bin/bash` to `!#/bin/ash` in `./run_script.sh`, and check if git is installed.

... and run the app!

```
./run_script.sh
```

## Passing data to transformer
```
var exec = require('child_process').exec;
var status = "";

// output as "20%" (space free)
var space_cmd = 'df | grep overlayfs |  awk \'{printf "%i%s", 100-$5, "%"}\'';
exec(space_cmd, function(error, stdout, stderr) {
  // command output is in stdout
  console.log(stdout);
  status += stdout + ";";
});

// output as "72%" (memory used)
var mem_cmd = 'free -h | grep Mem |  awk \'{printf "%i %s", $3/1024, "MB"}\''
exec(mem_cmd, function(error, stdout, stderr) {
  // command output is in stdout
  console.log(stdout);
  status += stdout + ";";
});

var defaults = require("./conf/config.json");
var thinx = require('./lib/thinx/thinx.js');
thinx.init(defaults.thinx.api_key, defaults.thinx.owner);
thinx.setCheckinCallback(function(){
  console.log("Checkin completed...");
});
thinx.setStatus(status);
```

# Troubleshooting

## <a name="space"></a> Making some space
When having troubles with space,
try to track down largest folders:
```
cd /
df
du -hs *
```

1. Remove node cache:
```
npm cache clear
```

2. Remove npm temp files (or reboot):
```
rm -r /tmp/npm-*
```

3. Remove git:
```
opkg remove git-https git
```

## <a name="console"></a> Console Install
Onion's console might be broken or missing. Install console by:
```
uci set onion.console.setup=1
uci set onion.console.install=1
uci commit onion
console-install-tool
```

## <a name="extformat"></a> Format SD Card as Ext3
To make your SD card play well with Onion, it should be ext2 or ext3. Depending on your platform, you can format it many ways, e.g. Windows (free MiniTool Partition Wizard),
or on Mac simply by:
```
brew install e2fsprogs
```
than find the right drive identifier, e.g.: disk2s1
```
diskutil list
```
change diskXXX with your drive identifier:
```
sudo $(brew --prefix e2fsprogs)/sbin/mkfs.ext3 /dev/diskXXX
```

## Factory Reset
Here is how to do the Factory Reset, if you want to start over. `WARNING: You will loose all changes made`:
```
firstboot -y
sync
reboot
```
