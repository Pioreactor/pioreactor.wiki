The following requires 

1. a RaspberryPi, 
2. a blank microSD card, 
3. power cord for the RaspberryPi, 
4. (optionally) the Pioreactor hardware. 

### Setting up your RaspberryPi

 1. Using the [RaspberryPi Imager](https://www.raspberrypi.org/software/) for your operating system, burn the `RaspberryPi OS Lite` on to your microSD card.
 2. After the "verifying" step, remove the microSD card, but then put it back in.
 3. In the `boot` folder, add the two files:
    1. An empty file called `ssh`
    2. A file called `wpa_supplicant.conf` with the following contents:
```
country=CA # Your 2-digit country code, ex: CA, GB, US, ...
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
network={
    ssid="<your wifi network name>"
    psk="<your wifi network password"
    key_mgmt=WPA-PSK
}
``` 
4. Eject the microSD card, and place it into the RaspberryPi.
5. Plug the power cord into your RaspberryPi in. The red/green LEDs should light up. 
6. 
   - If using your command line, type `ssh pi@raspberrypy.local`. When prompted for a password, enter `raspberry`
   - or if using [PuTTY](https://www.chiark.greenend.org.uk/~sgtatham/putty/), enter the following. `user`: `pi`, `password`: `raspberry`, `port`: `22`, and `host name`: `raspberrypi.local`.

7. If shown a new command line: congrats! You've successfully logged into your new RaspberryPi!

### Setting up the Pioreactor software on the RaspberryPi

You can decide on your Pioreactor cluster - it may be helpful to review the different clusters [here](https://github.com/Pioreactor/pioreactor/wiki/Leaders,-workers-and-inventory#possible-cluster-topologies). `Copy` and `paste` one of the following into your RaspberryPi's command line: 

 - **Leader is a worker**: 
```
wget -O install_pioreactor_leader_as_worker.sh https://gist.githubusercontent.com/CamDavidsonPilon/a910ac742a4df296545be0844ced3855/raw/install_pioreactor_leader_as_worker.sh && bash ./install_pioreactor_leader_as_worker.sh
```

 - **Leader only**
```
wget -O install_pioreactor_as_leader.sh https://gist.githubusercontent.com/CamDavidsonPilon/bf8eef724afdb733946beb19a7a02320/raw/install_pioreactor_as_leader.sh && bash ./install_pioreactor_as_leader.sh
```
 - **Worker only**
```
wget -O install_pioreactor_as_worker.sh https://gist.githubusercontent.com/CamDavidsonPilon/08aa165a283fb7af7262e4cb598bf6a9/raw/install_pioreactor_as_worker.sh && bash ./install_pioreactor_as_worker.sh
```
