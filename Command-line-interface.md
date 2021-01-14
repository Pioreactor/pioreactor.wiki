For those interesting, you can use the command line to interact with the Pioreactors. This is called the command line interface (CLI). Log onto either the [leader or worker](https://github.com/Pioreactor/pioreactor/wiki/Leaders,-workers-and-inventory) and you can execute the following commands.  

### Worker commands
Interacting with the Pioreactor on the worker are through the `pio` command line tool. Available arguments are:

```
  logs
  kill
  run
```

 - `pio logs` will produce a stream of recent logs events. Logs are stored in `/var/log/pioreactor.log`. 
 - `pio kill <job>` will safely terminate a `<job>`.  
 - `pio run <job> <options>` will run the `<job>`. Each job has specific command line arguments.

### Leader commands 

The leader computer interacts with the worker computers using the `pios` command. Unless otherwise noted, the `pios` will target all worker computers (see `--units` to change this). Available `pios` commands on the leader computer are the following:

```
  kill
  run
  sync
  sync-configs
```
 - `pios kill <process>`: terminate the process `<process>` on the workers. Ex: `pios kill io_controlling`
 - `pios run <job>`: on each worker, run the job `<job>` in the background. Job specific arguments can be specified after. Ex: `pios run add_media --ml 1`
 - `pios sync`: pull the latest code from the `pioreactor` repository on each unit, install the latest code, and deploy the config.ini files. 
 - `pios sync-configs`: deploy the config.ini files to workers.

In each of the above commands, the specific workers can be invoked with `--units` (which can be used multiple times. Ex: `pios run stirring --units 1 --units 2`. 

`-y` will skip user confirmation of the command to run. 

The leader also has their own unique set of `pio` commands (these commands do not interact with the workers): 

 - `pio db`: open the sqlite3 CLI of the Pioreactor database.
 - `pio mqtt`: tail the MQTT broker. 
 - `pio run <jobname>`: run a leader-specific job (ex: `log_aggregating`).
 - `pio add-pioreactor <new name>`: add a Pioreactor to your cluster, with given (unique) name. Need a blank RPi on the network first. See instructions [here](https://github.com/Pioreactor/pioreactor/wiki/Installation).


