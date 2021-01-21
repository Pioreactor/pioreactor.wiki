
   * [Installation](#installation)
      * [Setting up your RaspberryPi](#setting-up-your-raspberrypi)
      * [Setting up the Pioreactor software on the RaspberryPi](#setting-up-the-pioreactor-software-on-the-raspberrypi)
         * [Initial setup of your cluster](#initial-setup-of-your-cluster)
         * [Adding workers to your cluster](#adding-workers-to-your-cluster)
            * [From the web UI](#from-the-web-ui)
            * [From the command line](#from-the-command-line)
   * [Troubleshooting](#troubleshooting)



# Installation


To get started with your Pioreactor, we'll first need to install the required software. 


The following requires 

1. a RaspberryPi (generation 3 and up suggested). 
2. a blank microSD card, 
3. power cord for the RaspberryPi, 
5. A computer with internet access and ability to read/write a microSD card.

## Setting up your RaspberryPi


If your RaspberryPi is already set up, you can skip this step and move to [Setting up the Pioreactor software on the RaspberryPi](https://github.com/Pioreactor/pioreactor/wiki/Installation#setting-up-the-pioreactor-software-on-the-raspberrypi) below. 


 1. Using the [RaspberryPi Imager](https://www.raspberrypi.org/software/) for your operating system, burn the `RaspberryPi OS Lite` on to your microSD card. [Here's a short video](https://www.youtube.com/watch?v=J024soVgEeM) on how to do this (Note we are using a different OS choice though, see below)

[[https://user-images.githubusercontent.com/884032/104867593-372cda80-590f-11eb-9021-45d5640bdee3.png|width=600px]]
----
[[https://user-images.githubusercontent.com/884032/104867592-36944400-590f-11eb-9012-02d017f814b6.png|width=600px]]

 2. After the verifying step, remove the microSD card, but then put it back into the computer (we have more to edit on it). 
 3. In the microSD's main folder (called `boot`), add the following two files:
    1. An *empty* file called `ssh` (Note: there is no file extension)
    2. A file called `wpa_supplicant.conf` with the following contents:
```
country=CA # Your 2-digit country code, ex: CA, GB, US, ...
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="<your wifi network name>"
    psk="<your wifi network password>"
    key_mgmt=WPA-PSK
}
``` 
4. Eject the microSD card, and place it into the RaspberryPi.
5. Plug the power cord into your RaspberryPi in. The red/green LEDs should light up. 


## Setting up the Pioreactor software on the RaspberryPi

If you are looking to add your new Pioreactor to an *existing* cluster of Pioreactors, see section [https://github.com/Pioreactor/pioreactor/wiki/Installation/_edit#adding-workers-to-your-cluster] below. To start a new cluster (even a cluster of a single Pioreactor!), start below:

### Initial setup of your cluster

6. After a minute or so, your RaspberryPi should be successfully connected to your Wifi network. 
   - If using your computer's command line, type `ssh pi@raspberrypi.local`. When prompted for a password, enter `raspberry` (Note: since it is a password, it won't show up when you type characters - that's normal)
   - or if using [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/), enter the following. `port`: `22`, and `host name`: `raspberrypi.local`. When prompted, used the credentials `user`: `pi`, `password`: `raspberry`.

7. If shown a new command line: congrats! You've successfully logged into your new RaspberryPi!

You can decide on your Pioreactor cluster - it may be helpful to review the different clusters [here](https://github.com/Pioreactor/pioreactor/wiki/Leaders,-workers-and-inventory#possible-cluster-topologies). *Copy and paste* one of the following into your RaspberryPi's command line. **Important:** you will be prompted to enter a new permanent name for the Pioreactor. For this initial Pioreactor (which will default to be the leader), we suggest either `leader`, `pioreactor`, or `pioreactor1`.  

 - Leader, and is also a worker: use this option if you want to use Pioreactor hardware with this RaspberryPi.
```
bash <(wget -qO- https://gist.githubusercontent.com/CamDavidsonPilon/a910ac742a4df296545be0844ced3855/raw/install_pioreactor_leader_as_worker.sh)
```

 - Leader only: this option is if you plan to have other RaspberryPi(s) use the Pioreactor hardware.
```
wget -O install_pioreactor_as_leader.sh https://gist.githubusercontent.com/CamDavidsonPilon/bf8eef724afdb733946beb19a7a02320/raw/install_pioreactor_as_leader.sh && bash ./install_pioreactor_as_leader.sh
```

After installation completes, the RaspberryPi will reboot. After a few moments, your Pioreactor is ready to go. Navigate to `<you Pioreactors permanent name>.local` in a web browser on your network to visit the UI. 

### Adding workers to your cluster

#### From the web UI

After you have an initial Pioreactor, adding new Pioreactors to your cluster is simple. On the *Pioreactors* page in the PioreactorUI, click the "Add new Pioreactor" button in the top right:

[[https://user-images.githubusercontent.com/884032/104632720-201a8e00-566c-11eb-9e80-6fb2346411c9.png|width=200px]]

Follow the instructions in the dialog that appears (the first part mimics the instructions above). At the end, choose a permanent name for the new Pioreactor worker. This should be a name that isn't currently in the cluster. Click the button to finish the installation. 

[[https://user-images.githubusercontent.com/884032/104633581-586e9c00-566d-11eb-9ea9-cffbf55d7303.png|width=800px]]

After a few minutes, the new Pioreactor should appear on the *Pioreactors* and *Experiment Overview* page. 

#### From the command line

On the leader, the command `pio add-pioreactor <new name>` should install the software onto the computer named `raspberrypi.local` on the network. 



# Troubleshooting

1. My Rpi won't connect to my Wifi.
  - Some RaspberryPis can't connect to Wifi natively, and some RaspberryPis can only connect to 2.4GHz connections. See table below:
![Rpi and wifi](https://user-images.githubusercontent.com/884032/105118696-e945dd00-5a9c-11eb-91f5-0cc77cdc1422.png)
  - If connecting to a 5GHz wifi connection, you _need_ to supply a valid country code. See the list here: <https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2/>

2. "I accidentally missed the prompt to enter a Pioreactor name on installation of leader / want to change it"
 - Easiest solution is to start over: reflashing the OS onto the microSD card will remove all previous data, and you can try again.

