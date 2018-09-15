## Using Docker

* Follow instructions [here](https://github.com/MITMotorsports/arm-toolchain-docker), which uses the Docker container [skoppula/arm-toolchain](https://hub.docker.com/r/skoppula/arm-toolchain/)

## On Ubuntu 16.04 LTS

* First, to get the in-systems programmer for the LPC, `git clone https://github.com/MITEVT/lpc21isp` into any folder (e.g. ~/scripts/). Then `cd` into the directory, e.g., `cd ~/scripts/lpc21isp`. Then build the programmer: `make`. Add the binaries and folder to your `$PATH` by adding the following to your `~/.bashrc`: `export PATH="$PATH:$~/scripts/lpc21isp"`. Update your installed `.bashrc` with `source ~/.bashrc`.

You may need to elevate permissions on the binaries in `lpc21isp` by running `chmod a+x *` inside the `lpc21isp` directory that you cloned earlier.

* Next, download the ARM toolchain from apt package repositories: `gcc-arm-embedded` (https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa) and follow the three instructions on there!

 - `sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`
 - `sudo apt-get update`
 - `sudo apt-get install gcc-arm-embedded`

If you have access denied error messages when using lpc21isp, You may need to add yourself to the group `dialout` with the following command
 - `sudo usermod -a -G dialout <username>`

If you still have trouble accessing the USB device without root, you can also try removing modemmanager
 - `sudo apt remove modemmanager`

Both of the above actions will require you to log out of your account and log back in before changes take effect.

It is possible to get the toolchain up and running on Mac OS X using `brew` (many team members have this setup), but the details are left to the reader. On Windows, follow the steps below or use a Unix-based VM. A VMWare image does exist, but due to its large size, has not been uploaded online. Contact [this email](evt-contact@mit.edu) if interested. Username is `evt`, password is the last word in BJT.

### For getting and building EVT modules' firmware

* `git clone --recursive https://github.com/MITEVT/Opel_EE` in any directory. This will download all of the various submodules in the repository containing all Opel_EE projects and the shared FSAE/EVT BMS. Run `make` in the appropriate firmware folder (that has a Makefile) to compile any project.

## On Mac OS
Make a new folder `~/scripts`
Clone `lpc21isp-master` into Scripts Folder. cd into it and run `make`. Then run `sudo nano /etc/paths`. Then add the path of the  `lpc21isp-master` folder at the bottom of the file. Check that it worked by calling `echo $PATH`

Next to setup gcc to talk with the ARM processor run these commands in the terminal.
- `brew tap PX4/homebrew-px4`
- `brew update`
- `brew install genromfs`
- `brew install gcc-arm-none-eabi`

## On Windows
1. **Install MinGW.** Go to the [MinGW website](http://www.mingw.org/) and click "Download Installer." Run the installer and make sure the box for "...also install support for the graphical user interface" is checked. After selecting "All packages," scroll down until you find the packages named `mingw32-make` or `mingw32-gcc`. Right click on each of them and select "Mark for Installation." Go to the Installation menu at the top and click "Apply Changes."
2. **Clone LPC21ISP.** Clone the LPC21ISP repository into any directory using `git clone https://github.com/MITEVT/lpc21isp`.
3. **Add LPC21ISP and MinGW to your path.** Search your computer for "Edit the system environment variables" and select the first option. Click the "Environment Variables" button and select Path. Click "Edit" and then "New". Paste in the path the directory where MinGW installed its binaries, probably `C:\MinGW\bin`. Click "New" again and paste the path to the LPC21ISP repository. You will have to restart your terminal for this to take effect.
4. **Build LPC21ISP.** In your terminal, navigate to the directory for the LPC21ISP repository. Run `mingw32-make`.
5. **Download the ARM toolchain.** Go to the [ARM Developer Website](https://developer.arm.com/open-source/gnu-toolchain/gnu-rm/downloads) and click Download. Select the first Windows 32-bit option. Run the installer and make sure to check the "Add path to environment variable" box.
6. **Add `make` alias.** *Optional.* If you use PowerShell, you set an alias for `mingw32-make` so that you can just type `make` into the terminal. To do this, create the folder "WindowsPowerShell" in "Documents". Create a file `Microsoft.PowerShell_profile.ps1` and add the line `Set-Alias make mingw32-make`. Finally, run PowerShell as administrator and run the command `Set-ExecutionPolicy RemoteSigned`.

*Note:* Whenever you use a Makefile, you will need to make sure that `COMPORT` is set correctly. To do this, open the Device Manager while the board you are trying to program is plugged in. Under "Ports (COM & LPT)", check what COM number shows up. Set `COMPORT` equal to that in your Makefile (for example, `COMPORT = COM5`).

*Note:* It's unclear whether Powershell implements VT-100 protocol properly, so it is recommended to use [Termite](https://github.com/thestinger/termite) or [Putty](http://www.putty.org/) to communicate over UART, especially if you're using `microrl` like in the BMS.

*Note:* Windows COM ports greater than COM9 must be entered as described [here](https://support.microsoft.com/en-us/help/115831/howto-specify-serial-ports-larger-than-com9). Alternatively, a lower port can be used.