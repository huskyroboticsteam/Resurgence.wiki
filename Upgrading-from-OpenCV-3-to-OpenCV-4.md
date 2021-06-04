Previously we used a custom source build of OpenCV 3.4 for our rover codebase but now that the stable version of Ubuntu has OpenCV 4 (with contrib modules) packaged we have moved to OpenCV 4.2.0. You will *need* to upgrade from the source build since we now use OpenCV features and library functions that are not backwards compatible with OpenCV 3. Follow these instructions to upgrade.

Note that these instructions are for Ubuntu, and assume that you installed OpenCV to `/usr/local/`; if you followed the build instructions that used to be on the README, this should be the case.

## Removing OpenCV 3
### Removing Libraries
The OpenCV build should have placed shared libraries in `/usr/local/lib`; to remove them do
```bash
sudo rm /usr/local/lib/libopencv*
```
### Removing Header Files
Header files should have been placed in `/usr/local/include/opencv2`; to remove them do
```bash
sudo rm -r /usr/local/include/opencv2
```
### Removing CMake config files
Additionally, after removing the libraries themselves, you will have to remove the configuration files that OpenCV ships to help CMake locate the libraries; these should be in `/usr/local/share/OpenCV`.
```bash
sudo rm -r /usr/local/share/OpenCV
```
## Installing OpenCV 4
OpenCV 4 should be available in the APT repositories; to install it do
```bash
sudo apt install libopencv-dev
```