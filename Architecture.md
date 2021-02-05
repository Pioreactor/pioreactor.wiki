### The big picture

The overall picture of the Pioreactor "ecosystem" looks like this:

[[https://user-images.githubusercontent.com/884032/101302610-0cc50900-380a-11eb-9330-c689712a1c2b.png|width=600px]]

Looking closer at the internals:

[[https://user-images.githubusercontent.com/884032/107071430-a8dfa200-67b2-11eb-8556-c800101983b3.png|width=800px]]

### Jobs and threads

A job (labelled activity on the PioreactorUI) is a Python process that controls some element of the Pioreactor. For example, the `stirring.py`  background job controls whether the stirring should be turned on, how fast it should spin, and reports its state to the cluster leader. Communication between the job and the leader / user is through MQTT. Specifically, the job spawns a thread that subscribes to the topic `pioreactor/<unit>/<experiment>/<job name>/<attribute>/set`. For example, to change the stirring duty cycle to 50 on `unit1`, we send a message to `pioreactor/unit1/my experiment/stirring/set/duty_cycle` with payload `50`. The job knows how to update it self. Similarly, to retrieve the current value of a job attribute (like `$state`), one can listen to the topic: `pioreactor/<unit>/<experiment>/<job name>/<attribute>`. 

Another thread on the job is used to publish messages from the job back to the MQTT broker (on the leader). 

Other threads may be used for timing, sensors, etc. 



