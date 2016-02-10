# How to build a Pd Pulp patch

Pd Pulp patches have to be PureData Vanilla. They should follow certain rules, to make them work as a plugin properly and to be able to control them in your DAW. Beside of that, they are just standard PureData patches.

**There are 2 versions of Pd Pulp (VST):**

1. "Pd Pulp" serves as instrument/generator source and can handle midi input
2. "Pd Pulp FX" serves as effect plugin and needs an adc~ module in the Pd patch for audio input 

Pd Pulp allows you to control up to 10 parameters of your patch. There are 2 rules you have to follow, to make parameters work inside your DAW:

1. To get updates from your DAW, you have to create receive objects in your Pd patch
2. To initially "inform" your DAW that these receive parameters exist, you have to send the parameter names to one of the 10 predefined pdpulp parameters (pdpulp_p1, pdpulp_p2, ... pdpulp_p10). This is done by sending the receive parameter names at the initial loading of the patch via loadbang. 

For a simple effect app with only 2 parameters controlled via the host DAW, it should look like this:

![PD-Pulp-Wiki](https://cloud.githubusercontent.com/assets/1574482/12931367/a7507d88-cf7d-11e5-8c66-68ae366ce378.png)