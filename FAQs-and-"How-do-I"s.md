
### Data storage, access and recovery

#### Where are logs stored?
1. For the logs that you see in the Log Table in the *Experiment Overview* page, these can be download on the *Download experiment data* page in the Pioreactor UI. Other logs are also available, including dosing logs and dosing algorithm change-logs. 

#### How do I access the raw data?

1. The *Download experiment data* page in the Pioreactor UI provides CSV exports of common datasets from a preselected experiment.
2. All data eventually lands in a SQLite database on the leader RaspberryPi, by default located in `/home/pi/db/pioreactor.sqlite`. This can be download using a tool like `scp`. 

#### My microSD card is corrupted - what can I do?
Unfortunately, the microSD card becoming corrupted is an infrequent but possible risk with using RaspberryPis. 
 - If the microSD card was inside a non-leader, it's best to try to reformat the microSD card and start fresh (i.e. [reinstall the Pioreactor software and reintroduce it to the cluster](https://github.com/Pioreactor/pioreactor/wiki/Installation#adding-workers-to-your-cluster)). This is usually okay as no critical data is stored locally in workers, except for some log files. 
 - If the microSD was inside the leader RaspberryPi, this is a bigger problem. Likely any running experiment will have to be restarted. Fortunately, if you have more than one Pioreactor other than the leader, then the leader's SQLite database has been periodically backing itself up to other Pioreactors every 12 hours. Using the command line, check other Pioreactors' `/home/pi/.pioreactor/` directory for the _latest_ backup named `pioreactor.backup.sqlite` (should be from within the past 12 hours). You can use this db to seed a new leader. 
