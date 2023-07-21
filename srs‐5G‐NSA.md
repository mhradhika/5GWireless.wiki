This page deals with the implementation of srsRAN-5G-NSA. This has been implemented on a single Ubuntu(22.04 LTS) system.

Note that because of the lack of hardware support , we use ZMQ which can be installed by following the steps mentioned in **Installations** or with the help of the official installation guide you can can find [here](https://docs.srsran.com/projects/4g/en/latest/app_notes/source/zeromq/source/index.html#zeromq-appnote)

# Installation

First install the ZMQ libraries using the command

`sudo apt-get install libzmq3-dev`

Now clone the srsRAN_4G from github using the command

`git clone https://github.com/srsRAN/srsRAN_4G.git`

You will now see a new srsRAN_4G folder in your current working directory. Enter the folder using

`cd srsRAN_4G` and then create a new folder build using the command

`mkdir build` 

Enter the build folder using `cd build` and execute the command

`cmake ../`

and make sure that the line 

`-- Found libZEROMQ: /usr/local/include, /usr/local/lib/libzmq.so` has appeared in the terminal

To build use the command

`make`

# Configuration

To generate the configuration files run the command

`sudo ./srsRAN_4G_install_configs.sh`

Now go to the /root/.config/srsran folder where 3 files have to be edited.



# Testing
# Troubleshooting
# Refenceces