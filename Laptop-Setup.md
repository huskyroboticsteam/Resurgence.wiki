# Laptop Setup Instructions

Before beginning, ensure Ubuntu is installed. Version 20.04 LTS is preferable, but 22 is probably fine too.

## Rover connection setup

In order to connect to the rover, some ethernet settings should be changed. Go to wifi settings for Ethernet, and ensure that it's set to "Shared to other computers" under the IPv4 tab.

## Development setup

### GitHub Credentials

In order to develop and push code from these laptops, credentials must be set up.

Check if a default key is set up:
```bash
ls ~/.ssh/
```

If nothing shows up, generate a new one: (make sure to use an empty passphrase)
```bash
ssh-keygen -t ed25519 -C "uwrobots@uw.edu"
```

Then, upload the public key to GitHub so that this computer can push:
1. The Software lead should log into the huskyroboticsteam github using the team credentials
2. Under `Settings > SSH and GPG keys`, click `New SSH key`
3. Set the title to the name of this computer
4. Run `cat ~/.ssh/id_ed25519.pub`, and paste the output into the "Key" textbox
5. Click "Add SSH key"

### Clone code

1. If needed, clone [the rover codebase](https://github.com/huskyroboticsteam/Resurgence) into the home directory and follow setup instructions. Make sure to clone using ssh!
2. Clone [the mission control codebase](https://github.com/huskyroboticsteam/mission-control) into the home directory and follow setup instructions. Make sure to clone using ssh!

### Installing Chromium
The video streaming works best on Chromium. Install it using by running `sudo apt-get install chromium-browser`. It has been tested on version 145.0.7632.116.

### Development scripts

You can clone the scripts we use by cloning [our script repo](https://github.com/huskyroboticsteam/scripts) and following the instructions for  Laptop Setup.

> This section is incomplete. TODO: finish this! This should talk about a) the set_committer.sh script as well as the run scripts for mission control.
