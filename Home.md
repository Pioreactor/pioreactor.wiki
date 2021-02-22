<img src="https://user-images.githubusercontent.com/884032/101398418-08e1c700-389c-11eb-8cf2-592c20383a19.png" width="250">
<br />
<br />
<br />

> 💡 This wiki is deprecated, use our docs at [pioreactor.com](https://pioreactor.com/pages/documentation)


The Pioreactor is an open-source, affordable, and extensible bioreactor platform. The goal is to enable biologists, educators, DIYers, biohackers, and enthusiasts to be able to reliably control and study microorganisms.

We hope to empower the next generation of builders, similar to the RaspberryPi's influence on our imagination (in fact, at the core of our hardware _is_ a RaspberryPi). However, the builders in mind are those who are looking to use biology, or computer science, or both, to achieve their goals. For research, the affordable price point enables fleets of Pioreactors to study large experiment spaces. For educators and students, the Pioreactor is a learning tool to study a wide variety of microbiology, electrical engineering, and computer science principles. For enthusiasts, the control and extensibility of the Pioreactor gives them a platform to build their next project on-top of. 

## Looking for help?

Contact us at `support@pioreactor.com`

## Components

### Pioreactor

The Pioreactor refers to the hardware that houses the micro-organisms, the RaspberryPi hat, and the pumps that control the IO. All the pieces are commodity pieces, which means they can be swapped out for replacements or improvements. The RaspberryPi computer controls the input and output of the bioreactor, a constant stream of biological data, and hosts our web-based user-interface for controlling the Pioreactors. 


### PioreactorApp

PioreactorApp is an application that lives inside the RaspberryPi and interfaces with the electronics on the bioreactors. It controls the configuration of bioreactors individually and in concert. The PioreactorApp also handles the data flow, webserver for PioreactorUI, and exposes an API for other apps to control the bioreactors. 

<img width="400" src="https://i.imgur.com/Glal3bb.png">

### PioreactorUI

The PioreactorUI is a web interface that users can use to create experiments, monitor progress, and control each aspect of Pioreactors. 

