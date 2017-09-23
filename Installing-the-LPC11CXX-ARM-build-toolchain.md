## On Ubuntu 16.04 LTS

* First, to get the in-systems programmer for the LPC, `git clone https://github.com/MITEVT/lpc21isp` into any folder (e.g. ~/scripts/). Then `cd` into the directory, e.g., `cd ~/scripts/lpc21isp`. Then build the programmer: `make`. Add the binaries and folder to your `$PATH` by adding the following to your `~/.bashrc`: `export PATH="$PATH:$~/scripts/lpc21isp"`. Update your installed `.bashrc` with `source ~/.bashrc`.

You may need to elevate permissions on the binaries in `lpc21isp` by running `chmod a+x *` inside the `lpc21isp` directory that you cloned earlier.

* Next, download the ARM toolchain from apt package repositories: `gcc-arm-embedded` (https://launchpad.net/~team-gcc-arm-embedded/+archive/ubuntu/ppa) and follow the three instructions on there!

 - `sudo add-apt-repository ppa:team-gcc-arm-embedded/ppa`
 - `sudo apt-get update`
 - `sudo apt-get install gcc-arm-embedded`

It is possible to get the toolchain up and running on Mac OS X using `brew` (many team members have this setup), but the details are left to the reader. On Windows, the only known way of running the toolchain is via a Unix-based VM. A VMWare image does exist, but due to its large size, has not been uploaded online. Contact [this email](evt-contact@mit.edu) if interested. Username is `evt`, password is the last word in BJT.

### For getting and building EVT modules' firmware

* `git clone --recursive https://github.com/MITEVT/Opel_EE` in any directory. This will download all of the various submodules in the repository containing all Opel_EE projects and the shared FSAE/EVT BMS. Run `make` in the appropriate firmware folder (that has a Makefile) to compile any project.

## On Mac OS
Make a new folder '~/scripts'
Clone `lpc21isp-master` into Scripts Folder. cd into it and run `make`. Then run `sudo nano /etc/paths`. Then add the path of the  `lpc21isp-master` folder at the bottom of the file. Check that it worked by calling `echo $PATH`

Next to setup gcc to talk with the ARM processor run these commands in the terminal. 
- `brew tap PX4/homebrew-px4`
- `brew update`
- `brew install genromfs`
- `brew install gcc-arm-none-eabi`