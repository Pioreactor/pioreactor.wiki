When pairing the Pioreactor with dosing pumps, there are new capabilities and experiments you can run. In the below descriptions, values highlighted `like so` are configurable. 

## Sleep
**Requires:**
None

The Sleep IO algorithm is the simplest algorithm: doing nothing. The algorithm will still "wake up" every `duration` minutes, but does nothing. 

## Chemostat
**Requires:**
 - 2 peristaltic pumps:
   - 1 media pump
   - 1 waste pump
 - 2 containers with luer attachments
   - 1 labelled "waste"
   - 1 labelled "media"

The chemostat algorithm is the second simplest IO algorithm. Every `duration` minutes, the media and waste pumps run and exchange `volume` (mL) of liquid inside the Pioreactor. Initially, the culture is growing and consuming nutrients and energy. Eventually, a nutrient will become scarce and will stalling growing (and consuming). Upon a pump refresh, this _growth-limiting_ nutrient becomes abundant once again, and the culture can grow, up until consuming all of it again and stalling growth. Hence, eventually the culture enters into a nutrient _near_-equilibrium (hence the term "chemostat", for "chemical-static"). However, more long-term, because the culture is under an evolutionary pressure to grow, adaptions will occur that will improve the acquisition or utilization of the growth-limiting nutrient.



## PID Turbidostat
**Requires:**
 - 2 peristaltic pumps:
   - 1 media pump
   - 1 waste pump
 - 2 containers with luer attachments
   - 1 labelled "waste"
   - 1 labelled "media"

First, what is a turbidostat? A turbidostat ("turbidity-static") tries to keep the turbidity (also called optical density, or OD), constant over time. This is usually accomplished by taking frequent measurements of the turbidity, and performing a set media/waste pump cycle when the optical density exceeds some `target OD`. The Pioreactor improves upon this simple procedure by introducing a dynamic controller that will control _how much_ volume to exchange upon each cycle. This means that there needs to be no manual tuning after starting the algorithm. (Traditional turbidostats need to be tuned to adapt to the growth of the culture: either the volume exchanged or the frequency of exchanges). A `max volume` parameter needs to be set, and the PID Turbidostat algorithm will choose some value between 0 and `max volume`, and run a cycle every `duration` minutes. 


