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

## 1) ue.conf

Go to the [rf] settings and uncomment the device_name and the device_args field and set it to the following

`device_name = zmq`

`device_args = tx_port0=tcp://*:2001,rx_port0=tcp://localhost:2000,tx_port1=tcp://*:2101,rx_port1=tcp://localhost:2100,id=ue,base_srate=23.04e6
`

Go to the [gw] settings and set the netns field to

`netns = ue1`

To enable the 5G NR capabilities go to the [rat.nr] settings and set the bands and nof_carriers field

`bands = 3,78`

`nof_carriers = 1`

To create a 5G-NSA network go to the [rrc] settings and set the release field 

`release = 15`

## 2) enb.conf

# Testing
# Troubleshooting
# Refenceces