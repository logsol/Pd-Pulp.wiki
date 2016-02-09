# How to build a Pd Pulp patch

Pd Pulp patches have to be PureData Vanilla. Pd Pulp have to be PureData Vanilla, they should follow certain rules, to make them work as a plugin, and to be able to control them in a DAW. Beside of that they are just standard PureData patches.

**There are 2 versions of Pd Pulp (VST):**

1. "Pd Pulp" serves as instrument/generator source and can handle midi input
2. "Pd Pulp FX" serves as effect plugin and needs an adc~ module in the Pd patch for audio input 

### Pd Pulp allows you to control up to 10 parameters of your patch. There are 2 things you have to do, to make parameters working inside your DAW:
* a) To get updates from your DAW, you have to create receive objects in your Pd patch
* b) To initially "inform" your DAW that these parameters exist to get controlled from the DAW, you have to send the parameter names to one of the 10 predefined pdpulp parameters (pdpulp_p1, pdpulp_p2, ... pdpulp_p10). This is done by sending the parameters name with a loadbang at the initial loading of the patch. 

For a simple effect app with only 2 parameters controlled via the host DAW, it should look like this:

![PD-Pulp-Wiki](https://cloud.githubusercontent.com/assets/1574482/12931367/a7507d88-cf7d-11e5-8c66-68ae366ce378.png)