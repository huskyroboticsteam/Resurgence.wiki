# Jetson Orin NX Configuration
## Required Hardware
- NVIDIA Jetson Orin NX
- reComputer J401 Carrier Board
- NVME SSD ([Prev. used](https://www.amazon.com/Crucial-Plus-500GB-PCIe-5000MB/dp/B0B25NXWC7/ref=mp_s_a_1_1?crid=3A95NUXWRLOGT&keywords=Crucial%2BP3%2B500GB%2BPCIe%2BGen4%2B3D%2BNAND%2BNVMe%2BM.2%2BSSD&qid=1701750489&sprefix=crucial%2Bp3%2B500gb%2Bpcie%2Bgen4%2B3d%2Bnand%2Bnvme%2Bm.2%2Bssd%2Caps%2C126&sr=8-1&th=1))
- Heat sink/fan ([Prev. used](https://www.mouser.com/ProductDetail/Advanced-Thermal-Solutions/ATS-NVP-3281-C2-R0?qs=Imq1NPwxi77Slpp%252B9ST1Gw%3D%3D&srsltid=AfmBOoqOixhhS5b64Tlt7qT3mMCOvHMzhBxT8WGijLQPIzzCctm298dB))
- External Monitor
- Mouse+Keyboard
- HDMI Cable
- 9-19V DC 5A (Barrel Jack 5.5/2.5mm) Power Supply

## Hardware Setup
1. Attach the heat sink to the Jetson chip. Make sure you have the back bracket in place, and plug the fan in.
2. Attach the chip to the carrier board
	- Insert at a ~45 degree angle until it snaps into place
	- Angle down until it is flush with the board
	- Put in retaining screws

## 1. Flashing
- Follow these instructions: [Getting Started with reComputer J40/J30 Series (J401 carrier board)](https://wiki.seeedstudio.com/reComputer_J4012_Flash_Jetpack/)
	- Use Jetpack version 5.1.1
		- This may not matter, but that's the version the current Jetson is on
	- For step 3, run `sudo tools/l4t_create_default_user.sh -u husky -p {ask lead} -a -n jetson-1 --accept-license`
- There is a 2-pin jumper in the small brown cardboard box in the bag with the Jetson
- NOTE: There’s some weird issues with the fan. This is how the first successful flash was performed:
	- Start with the fan completely removed from the Jetson
	- Run the flashing script
	- Wait for Jetson to get past the `Waiting for target to boot-up...` stage
	- Place the fan on top of the chip and plug it in
	- After a successful flash, you can fully attach the fan without issue
- If you did everything correctly, the Jetson should boot into Ubuntu 20.04 with the correct username, password, and hostname without any other setup needed

### 1.1. Configuration
- Set user as `husky` or something similar
- Set computer name as `jetson` or something similar
- (!) Make sure to update SSH configs on laptops/scripts if necessary
- Max APP partitioning is fine

## 2. SSH Key Setup
- Generate an SSH key and associate it with the `husky-robotics` GitHub user
	- See [Adding a new SSH key to your GitHub account](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

Also, enable SSH:
```bash
sudo apt update
sudo apt install openssh-client
sudo apt install openssh-server
sudo systemctl enable sshd
sudo systemctl start sshd
```

## 3. Setting up Repositories
- All of the following should be cloned into the `home` directory
- Clone via SSH, **not** HTTPS
	- Make sure step 2 has been completed to make this possible
- Clone [Resurgence](https://github.com/huskyroboticsteam/Resurgence)
```bash
git clone git@github.com:huskyroboticsteam/Resurgence.git
```
Follow rover config info in `/rover-config`, set up, compile, and build code
- Clone [ardupilot-driver](https://github.com/huskyroboticsteam/ardupilot-driver)
```bash
git clone git@github.com:huskyroboticsteam/ardupilot-driver.git
```
Follow setup instructions in the `README`
- Clone [science-cli](https://github.com/huskyroboticsteam/science-cli)
```bash
git clone git@github.com:huskyroboticsteam/science-cli.git
```
Follow setup instructions in the `README`
- Clone [scripts](https://github.com/huskyroboticsteam/scripts)
```bash
git clone git@github.com:huskyroboticsteam/scripts.git
```
Follow the "Rover Setup" section of the `README`

> Used the following to install PyTorch onto Jetson Orin NX on Jeptack 6.1:
```bash
python3 -m pip install --no-cache https://developer.download.nvidia.cn/compute/redist/jp/v61/pytorch/torch-2.5.0a0+872d972e41.nv24.08.17622132-cp310-cp310-linux_aarch64.whl
```

# Jetson TX2 Configuration

## Required Hardware
* NVIDIA Jetson TX2 (and included cables/power brick)
* USB Hub
* External Monitor
* Mouse+Keyboard
* HDMI Cable

## Hardware Connection
1. Connect mouse + keyboard to usb hub and connect usb hub to Jetson usb port
2. Connect HDMI cable from external monitor to HDMI port on Jetson
    * USB and HDMI ports are next to each other
3. Power on Jetson using red power button (read board to find)

## Software
1. Ubuntu 18.04 should boot
    * When setting up Ubuntu
        * Your name: husky
        * Computer name: jetson-1
        * Username: husky
        * Password: Ask lead
        * Wifi: Use HuskyRobotics and ask lead for password
2. Ensure current version of Ubuntu is 18.04 by using:
```bash
lsb_release -a # Should see 18.04
```
3. Update to Ubuntu 20.04 (either a window popup will appear or can be done through Software Updater)
4. Once 20.04 is installed and configuration complete confirm version again
```bash
lsb_release -a # Should see 20.04
```
5. Clone Resurgence repository
```bash
git clone https://github.com/huskyroboticsteam/Resurgence
```
6. Follow rover-config instructions [here](https://github.com/huskyroboticsteam/Resurgence/tree/master/rover-config)
7. Follow project setup instructions [here](https://github.com/huskyroboticsteam/Resurgence)
8. Set up development scripts [here](https://github.com/huskyroboticsteam/scripts)

## Configure UART

1. Add the user to the `dialout` group:
```bash
sudo usermod -aG dialout husky
```
2. Disable `nvgetty` service
```bash
systemctl stop nvgetty
systemctl disable nvgetty
udevadm trigger
```
3. Ensure you reboot before trying to use UART

## Troubleshooting

1. Ubuntu 18.04 will prompt you to update to 20.04, it will then install all it needs and reboot. This then
   seems like the end of the setup but it usually does not update 20.04 and stays on 18.04. Run the updater to 20.04
   again and after it installs more and reboots again, it should be on 20.04.
2. Update to 20.04 can sometimes fail in slight ways. A common situation is that in the process of updating
   the Jetson will reboot and leave you on a blank screen with a blinking cursor in the top left, if this
   happens:
   1. Switch to a shell using ```CTL + ALT + F3```
   2. Reconfigure dpkg ```sudo dpkg-reconfigure gdm3```
   3. Restart gdm3 ```sudo service gdm3 restart```
   4. Reinstall libappstream4 ```sudo apt install --reinstall libappstream4```
   5. If errors persist ```sudo dpkg --configure -a```