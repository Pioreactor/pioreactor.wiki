The Pioreactor is an open-source, affordable, and extensible bioreactor platform. The goal is to enable biologists, educators, DIYers, biohackers, and enthusiasts to be able to reliably control microorganisms. The software provides a constant stream of data that can be visualized in the PioreactorUI, or that custom apps can be built on top of.  

We hope to empower the next generation of builders, similar to the RaspberryPi's influence on our imagination. In fact, at the core of our hardware _is_ a RaspberryPi. This computer controls the input and output of the bioreactor, the LEDs that provide us with data, and hosts the webserver for PioreactorUI. 

### PioreactorApp

PioreactorApp is an application that lives inside the RaspberryPi and interfaces with the electronics on the bioreactors. It controls the configuration of bioreactors individually and in concert. The PioreactorApp also handles the data flow, and exposes an API for other apps to control the bioreactors. 

![](https://i.imgur.com/Glal3bb.png)

### PioreactorUI

The PioreactorUI is a web server that users can use to create experiments, monitor progress, and control each aspect of a bioreactor. 
