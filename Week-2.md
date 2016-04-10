# ONTWERP
### #18 Probleem opdelen   

**Heldere begin- en doelsitatie van het probleem op de teampagina:**

**Beginpunt:**
De gebruiker wil film kijken en start netflix op. De gebruiker kijkt naar de beschikbare films maar kan niet kiezen uit de vele opties.

**Doel:**
De gebruiker wil film kijken en start Netflix op. Dit keer wordt de gebruiker zo geholpen waardoor de keuze snel is gemaakt.



# PROTOTYPE
### #12 Arduino vs. Q Edison   

**Laat de LED knipperen op de Q Edison én op de ingebouwde LED op een Arduino**

De code voor een knipperend lampje:  
  
// the setup function runs once when you press reset or power the board  
void setup() {  
  // initialize digital pin 13 as an output.  
  pinMode(13, OUTPUT);  
}  
  
// the loop function runs over and over again forever  
void loop() {  
  digitalWrite(13, HIGH);   // turn the LED on (HIGH is the voltage level)  
  delay(1000);              // wait for a second  
              // wait for a second  
}  
  
[Zie filmpje](https://www.dropbox.com/s/pktxfsnixyk7f04/MOV_0829.mp4?dl=0)

**Wat zou je nodig hebben om de LEDs op de Q Edison en Arduino synchroon te laten knipperen? Elke student verzint en beschrijft één andere oplossing.**  
- In beide codes een tijd instellen, zodat ze op exact het zelfde moment geactiveerd worden. Er dient evenveel tijd te zitten tussen de momenten van activatie. 
- Beide apparaten laten reageren op geluid. Bijvoorbeeld wanneer men klapt gaat het licht aan, hierdoor starten ze tegelijk met branden. 
-  Beide laten reageren op licht, zodra het licht uitgaat gaan beide apparaten aan. Hierdoor reageren ze beide op hetzelfde moment. 

**Wat zijn de verschillen tussen de Q Edison en de Arduino? Elke student beschrijft één verschil of overeenkomst.**

_Overeenkomsten:_  
- Beide apparaten kunnen geprogrammeerd worden doormiddel van software.   
- Beide apparaten maken gebruik van sensoren.   
- Beide apparaten registreren activiteiten in hun omgeving.   

_Verschillen:_  
- Een Arduino kan worden uitgebreid met extra sensoren. Omdat er niks ingebouwd is.  
- De Q Edison heeft wielen, waardoor deze gelijk mobiel is.   
- Bij een Arduino dient men eerst zelf alles aan te sluiten, om vervolgend te coderen. Bij een Q Edison kan men direct beginnen met het installeren van software. 

**In welke situatie kies je voor een Q Edison, in welke voor een Arduino-gebaseerde oplossing?**  
De Q Edison zullen wij gebruiken voor simpele basis testjes. Wanner wij een beter beeld hebben van waar we heen willen, kunnen wij Arduino gebruiken voor tests met specifieke sensoren. Onze voorkeur gaat uit naar de Arduino, omdat hier meer sensoren voor beschikbaar zijn. 


# TEST
### #16 YOUR OWN EXPERIMENTAL/TEST-SPACE & CHOOSE MAKING Workshop   
https://www.dropbox.com/s/xn2wotedl03z8cl/DSC_0810.JPG?dl=0    
    
top view schetsen van hoe we willen testen:     
https://www.dropbox.com/s/88v7opo5more5bx/DSC_0808.JPG?dl=0    

[Serie schetsen van de basiselementen van een gedragsexperiment](https://www.dropbox.com/s/6qes0a022cagdqw/DSC_0809.JPG?dl=0)  

# ANALYSE  
### #14 PERCEPTIE versus COGNITIE  

[Schets het verschil tussen gewaarwording /  perceptie @ cognitie verschil gewaarwording/cognitie & perceptie](https://www.dropbox.com/s/rqhoker9r2dprmc/DSC_0811.JPG?dl=0)
**Verschil Cognitief-model en een Mentaal-Model**  
Cognitief-model gaat over cognitieve functies: spraakvermogen, spraakvermogen, lerend vermogen. Functionele beschrijving.
Mentaal model is het beeld dat iemand heeft van zijn wereld aan de hand van psychologisch vlak. Hoe iemand de wereld ziet in sociale context.

**Relatie tussen Human-Centerd-Design en Semiotiek:**  
Human-Centerd-Design gaat er vanuit dat gebruikers de semiotiek begrijpen en weten dit toe te passen. De kern van Human-Centerd-Design is het user interface.

AFFORDANCE concept Het object moet de vorm van het object uitdragen. "Form follows function". Op deze manier weet de gebruiker welke handelingen er uitgevoerd moeten worden. [Affordance schets](https://www.dropbox.com/s/2b9sfwd26xip0m3/DSC_0812.JPG?dl=0)

Essentiële verschillen zijn tussen de begrippen Humanfactors / Human-centered-design / Neuro-Ethologie