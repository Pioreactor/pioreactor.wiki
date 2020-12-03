The Pioreactor is an open-source, affordable, and extensible bioreactor platform. The goal is to enable biologists, educators, DIYers, biohackers, and enthusiasts to be able to reliably control and study microorganisms.

We hope to empower the next generation of builders, similar to the RaspberryPi's influence on our imagination. In fact, at the core of our hardware _is_ a RaspberryPi. This computer controls the input and output of the bioreactor, a constant stream of biological data, and hosts our web-based user-interface for controlling the Pioreactors. 

### Pioreactor

The Pioreactor refers to the hardware that houses the micro-organisms, the RaspberryPi hat, and the pumps that control the IO. All the pieces are commodity pieces, which means they can be swapped out for replacements or improvements.


### PioreactorApp

PioreactorApp is an application that lives inside the RaspberryPi and interfaces with the electronics on the bioreactors. It controls the configuration of bioreactors individually and in concert. The PioreactorApp also handles the data flow, webserver for PioreactorUI, and exposes an API for other apps to control the bioreactors. 

![](https://i.imgur.com/Glal3bb.png)

### PioreactorUI

The PioreactorUI is a web server that users can use to create experiments, monitor progress, and control each aspect of a bioreactor. 
