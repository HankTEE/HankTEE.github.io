  I've had some untested CRT tubes lying around for some time now and decided to slap together a basic bias and ZVS controller. The tube I'll be building this 
controller around is an Orion, 6", 7 pin, magnetic deflection CRT tube. I was unable to find any useful information about the tube online. Through some testing
I was able to find the heating filament voltage is 12V. After inspecting the electron gun and connections to the 7 pin header I was able able to come up with a 
pin-out for the tube.
The CRT has two heater pins, a cathode pin, two grid one pins (G1), a grid two pin (G2), a grid four pin (G4), and the isolated Anode connector.
I then built a small ZVS driver that runs a spark ignition transformer I got off a broken furnace control board.
I have no clue what the output voltage of the ZVS is because there is no information about the transformer I salvaged online. 
I'll probably build a voltage diver or Buy a dedicated probe to measure the output voltage in the future.
I will not go into the detailed functionality of a ZVS circuit there is lots of that online already, just make sure if you build one you have large enough choke inductors. 
The next step for the CRT controller is the biasing circuit which I built using a 120V to 215V transformer, full bridge rectifier, and adjustable voltage divider.
The tube is biased in such a way that there is
0V on the cathode and grid four, 180V on grid two, and -35V on grid one. The adjustable voltage divider causes a decrease in G1 voltage and a equal decrease in 
G2 voltage. I'll upload some schematics and images to make the functionality more clear. 
The bad thing about this CRT is that it is missing the deflection yoke which I'll have to build or buy in the future. 


CRT pinout ![IMG Error]({{ '/Assets/CRT-pinout.jpg' | relative_url }})
Very detailed schematic ![IMG Error]({{ '/Assets/CRT-schematic.jpg' | relative_url }})
Side view, you can see the bias and ZVS boards ![IMG Error]({{ '/Assets/CRT-side.jpg' | relative_url }})
The transformer with electrical tape is the 215V, and the other one powers the filament and ZVS board ![IMG Error]({{ '/Assets/CRT-back.jpg' | relative_url }})
Front view ![IMG Error]({{ '/Assets/CRT-front.jpg' | relative_url }})
The dot ![IMG Error]({{ '/Assets/CRT-dot.jpg' | relative_url }})
