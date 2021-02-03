Table of Contents
=================

  * [RaspberryPi Hardware](#raspberrypi-hardware)
     * [What RaspberryPi hardware can I use? I see RaspberryPi 1, 2, 3, A, B, +, Zero - it's confusing!](#what-raspberrypi-hardware-can-i-use-i-see-raspberrypi-1-2-3-a-b--zero---its-confusing)
     * [Do I need any cooling for the RaspberryPi?](#do-i-need-any-cooling-for-the-raspberrypi)
     * [Could a RaspberryPi-compatible board work, like Rock Pi 4?](#could-a-raspberrypi-compatible-board-work-like-rock-pi-4)
  * [Data storage, access and recovery](#data-storage-access-and-recovery)
     * [Where are logs stored?](#where-are-logs-stored)
     * [How do I access raw experiment data?](#how-do-i-access-raw-experiment-data)
     * [My microSD card is corrupted - what can I do?](#my-microsd-card-is-corrupted---what-can-i-do)




## RaspberryPi Hardware

### What RaspberryPi hardware can I use? I see RaspberryPi 1, 2, 3, A, B, +, Zero - it's confusing! 

We've designed the hardware and software to be compatible with any RaspberryPi that has onboard Wifi. That includes (at the time of writing): 
  - RaspberryPi 3
  - RaspberryPi Zero W (with header)
  - RaspberryPi 3 B+
  - RaspberryPi 3 Model A+
  - RaspberryPi 4 B

**Note**: RaspberryPi Zero W is on the list above, and is very low cost compared to the others. They can absolutely be used for Pioreactors _as workers_ - we don't recommend them to be your _leader_ (need to know what there terms mean? Here's an introduction to [leader and workers](https://github.com/Pioreactor/pioreactor/wiki/Leaders,-workers-and-inventory)). As workers, RaspberryPi Zero W perform well, but will respond slower to manual commands. 

### Do I need any cooling for the RaspberryPi?

Nope, you shouldn't, unless you are hooking up an external monitor. 

### Could a RaspberryPi-compatible board work, like Rock Pi 4? 

Probably. We haven't tested them, but so long as i) the GPIO pins are identical, and ii) Raspian can be installed, it should work. 

## Data storage, access and recovery

> 💡 For any important project, we suggest manually exporting or backing up critical data multiple different places. This doesn't just apply to using the Pioreactor, but is good advice in general. 

### Where are logs stored?
1. For the logs that you see in the Log Table in the *Experiment Overview* page, these can be download on the *Download experiment data* page in the Pioreactor UI. Other logs are also available, including dosing event and algorithm change-logs. 

Specific, more granular logs per Pioreactor are available in `/var/log/pioreactor.log` on the RaspberryPis. 

### How do I access raw experiment data?

1. The *Download experiment data* page in the Pioreactor UI provides CSV exports of common datasets from a preselected experiment.
2. All data eventually lands in a SQLite3 database on the leader Pioreactor, by default located in `/home/pi/db/pioreactor.sqlite`. This can be download using a tool like `scp`. 

### My microSD card is corrupted - what can I do?
Unfortunately, the microSD card becoming corrupted or damaged is an infrequent but possible risk with using RaspberryPis. 
 - If the microSD card was inside a non-leader, it's best to try to reformat the microSD card and start fresh (i.e. [reinstall the Pioreactor software and reintroduce it to the cluster](https://github.com/Pioreactor/pioreactor/wiki/Installation#adding-workers-to-your-cluster)). This is usually okay as no critical data is stored locally in workers, except for some log files. 
 - If the microSD was inside the leader RaspberryPi, this is a bigger problem. Likely any running experiment will have to be restarted. Fortunately, if you have more than one Pioreactor other than the leader, then the leader's SQLite database has been periodically backing itself up to other Pioreactors every 12 hours. Using the command line, check other Pioreactors' `/home/pi/.pioreactor/` directory for the _latest_ backup named `pioreactor.sqlite.backup` (should be from within the past 12 hours). You can use this db to seed a new leader. 
