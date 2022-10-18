Next Steps
1) research 

What do I want? A really good proofing setup, then add the data recording and CV?

# ROADMAP
## mvp
- temperature controlled environment
  - PID controller 
## rev1 - data reporting/recording on proof (open-loop)
- enable data recording on temperature of environment through proof
## rev1.5 - add humidity control
## rev2 - add feedback
- quantify the rise over time
  - utilize a simple sensor to measure distance
    - this would require the removal of the clear food wrap, need to consider how to limit humidity loss in bread
      - could seal proofing environment 

## hardware changes
- convert from heater to pelieter heater/cooler
- improve the enclosure

## key technologies
- pid temperature control to a setpoint temperature
  - tech risk : minimal, mvp release demonstrates capability 
- data analytics to capture a signature for each bread
  - tech risk : low, demonstrated feasibility with kegerator with influxDB
  - challenges : to be predictive on responses (crumb quality, oven spring), need a good way of measuring with continuous and controling process
- computer vision to capture change in volume of dough
  - tech risk : high, minimal experience

# VISION FOR PROOFER
- more predictable bread proofing times
  - be able to speed up proof time by increasing temperature
  - better understand progression of proof
- know exactly when the bread is at its "most optimal" state (x gain in volume, dVolume/dt = 0)

# OVERALL VISION
- characterize the biology of sourdough bread making, 
  - understand how input variables (flour, water temp, etc.) impact response variables (crumb rise, etc.)
  - be able to set an objective (rise time) and have controllable process variables (temp, humidity) adjust accordingling.
- make the best tasting bread with the least effort
