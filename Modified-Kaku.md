<img alt="Exterior" src="https://github.com/arendst/arendst.github.io/blob/master/media/wkaku1a.jpg" height="300" align="left" />
<img alt="Kaku" src="https://github.com/arendst/arendst.github.io/blob/master/media/kaku2a.jpg" height="300" align="right" /> 
The Dutch Klik Aan Klik Uit PAR-1000 434MHz Power socket might suffer from Capacitor degeneration. In effect the power needed to engage the relay is to low. Replacing the Yellow Capacitor often solves the problem.
<br/>
<br/>
<br/>
I have several of these lying around and they can be used very well with sonoff functionality. As the sonoff PCA is a bit too large I decided to design my own PCA using kicad.
<br/>
<br/>
<br/>
<img alt="wKaku prototype" src="https://github.com/arendst/arendst.github.io/blob/master/media/wkaku2a.jpg" height="300" align="left" /> 
<img alt="wKaku v1.3" src="https://github.com/arendst/arendst.github.io/blob/master/media/wkaku4a.jpg" height="300" align="right" /> 
During Proof of Concept I used 5V power supplies from itead. Three units were built of which one blew up probably caused by a dirty PCA causing shorts. I also decided to change the relay as the original had the AC and control leads very close together.
<br/>
<br/>
<br/>
So then I decided to select the HiLink 5V power supply as it was also favourable on other sites. The relay now has the same connections as the one used in sonoff.
<br/>
<br/>
<br/>
<img alt="wKaku parts" src="https://github.com/arendst/arendst.github.io/blob/master/media/wkaku5a.jpg" width="100" align="left" /> 
<img alt="wKaku pca" src="https://github.com/arendst/arendst.github.io/blob/master/media/wkaku6a.jpg" height="180" align="right" /> 
The parts used are:<br/>
HiLink 5V power supply (aliexpress)<br/>
5V to 3V3 step down (aliexpress)<br/>
5V relay (ebay)<br/>
ESP12-F (aliexpress)<br/>
Capacitors and led from kaku PCA
<br/>
<br/>
<br/>
<br/>
<br/>
The image right shows how I mounted the ESP12-F vertically. Notice the 10k resistor from GPIO15 to the board.
