# Technisch Ontwerp

# Compass
We wilden een kompas hebben zodat kinderen samen met hun ouders de route kunnen volgen. 

De kompas werkt doormiddel van unity's ingebouwde kompas systeem, deze wordt door de twee commando's aangezet in de start functie. Als _startTracking op true staat, dan gaat de kompas naar het noorde wijzen. Hiervoor wordt de waarde nog via een smoothDampAngle gesmooth om de kompas realistischer te laten bewegen.

![Screenshot (93)](https://user-images.githubusercontent.com/57196554/224997321-56c9cb51-9f5a-44e8-aa9f-1ec7745f1c03.png)

De prefab van de kompas werkt uit zich zelf en heeft geen references nodig van buitenaf.