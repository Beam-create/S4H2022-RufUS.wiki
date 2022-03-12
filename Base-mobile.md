# Comment fabriquer la base mobile
![Base_mec_cool](https://user-images.githubusercontent.com/72213923/155202295-f0e4fc5b-6d43-4b49-9942-6be311430c08.jpg)

La base mobile est faite de matériaux et de composants faciles à trouver. Sa réalisation nécessite l'accès à une découpeuse laser à bois, une imprimante 3d et des outils électroniques tels qu'un fer à souder, un multimètre et une source d'alimentation 12V.

## Liste des matériaux et composantes
* Vis M3 X 0.5 
* Écrous M3 X 0.5 
* 2' X 3' X 1/4" contre-plaqué
* Roue Mecanum 80mm ([robotshop](https://www.robotshop.com/ca/en/80mm-mecanum-wheel-kit-4x.html))
* Moteur Pololu 50:1 12VDC  ([pololu](https://www.pololu.com/product/4753))
* Moyeu Servocity 1/4"  ([servocity](https://www.servocity.com/0-250-0-770-set-screw-hub/))
* Support moteur Pololu ([pololu](https://www.pololu.com/product/1084))
* Arduino Mega 2560 ([arduino](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3))
* Contrôleur Cytron MD13s ([cytron](https://www.cytron.io/p-13amp-6v-30v-dc-motor-driver))
* Convertisseur DC-DC ([amazon](https://www.amazon.ca/Yizhet-Module-dalimentation-r%C3%A9glable-LM2596/dp/B08Q2YKJ6Q/ref=sr_1_4_sspa?keywords=variable+buck+converter&qid=1645588038&sprefix=variable+buck%2Caps%2C87&sr=8-4-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyTzZQOVVRQUg1VTJYJmVuY3J5cHRlZElkPUEwMTczNjA2SlRaNlpGSUtMRkxFJmVuY3J5cHRlZEFkSWQ9QTA4NTUxOTYyQVM3Vjk5TzNHM0gyJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==))
* Ensemble connecteurs Dupont ([amazon](https://www.amazon.ca/Yangoutool-Dupont-connecteurs-cliquet-JST-XH/dp/B07X9MJ8G2/ref=sr_1_3_sspa?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=22K7F4Z52OQK1&keywords=jst+connector+kit&qid=1645481928&sprefix=jst+connector+kit%2Caps%2C71&sr=8-3-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFFVjVON0VMUDJCRUImZW5jcnlwdGVkSWQ9QTA0OTM2NDYzUFdHRDM1M1NMMUROJmVuY3J5cHRlZEFkSWQ9QTAwMjk1ODM5VlFUSjM0OTNUS0Emd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl))
* Ensemble Protoboard ([amazon](https://www.amazon.ca/-/fr/circuit-imprim%C3%A9-comprenant-prototypes-connecteurs/dp/B07CK3RCKS/ref=sr_1_19?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3NVZLTCBUQTI6&keywords=protoboard+kit&qid=1645482000&sprefix=protoboard+kit%2Caps%2C71&sr=8-19))
* Connecteur Grove ([robotshop](https://www.robotshop.com/ca/fr/connecteur-grove-4-broches-10.html))
* Ensemble espaceur PCB ([amazon](https://www.amazon.ca/Litorange-entretoises-hexagonales-femelle-circuit/dp/B07TP2YYQB/ref=sr_1_1_sspa?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3PX4RNR4ABLM5&keywords=pcb+spacer&qid=1645482172&sprefix=pcb+spacer%2Caps%2C74&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyMzhTRTFZSEFKTVYzJmVuY3J5cHRlZElkPUExMDMyMzczUlg1QkE5RUk1STRVJmVuY3J5cHRlZEFkSWQ9QTA3NTI5NDUyWEg1OUNPOEtOWDhXJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==))
* Fil 22 awg ([robotshop](https://www.robotshop.com/ca/fr/kit-fils-pvc-noyau-solide-plusivo-22awg-6-couleurs-10-m-chacun.html))

## Assemblage mécanique
Le dossier BASE/CAD contient plus de détails sur l'assemblage, ainsi que les STL et DXF pour fabriquer les pièces.
### Assemblage châssis
![S4H2022_Base_000](https://user-images.githubusercontent.com/72213923/155043265-a48b9cb9-ba62-4f9d-9cca-9c9b88f82a11.JPG)

### Assemblage roues
![S4H2022_Base_wheel_assy](https://user-images.githubusercontent.com/72213923/155043038-8b1f1ff6-de8e-483d-bc60-c8016de359c1.JPG)

## Assemblage électrique
![Base_elec](https://user-images.githubusercontent.com/72213923/155202543-286f9da8-20ac-4cc9-b509-e796d946be58.jpg)

### Circuit prototype
Un protoboard a été conçu comme une interface entre les moteurs, les encodeurs et l'arduino. Le protoboard redirige l'alimentation de l'alimentation vers tous les composants et connecte les broches pertinentes des contrôleurs et des encodeurs à l'arduino.

Schématique du circuit:
![Protoboard_bb](https://user-images.githubusercontent.com/72213923/155229780-27ae935b-ab3d-436e-97aa-f6ffdb75b204.jpg)

### Placement des composantes
![Component_diagram_bb](https://user-images.githubusercontent.com/72213923/155239577-a77ee172-6b0a-4ecf-ac75-24d401657928.jpg)

## Préparation logicielle
### Arduino
Une fois l'installation du projet fait dans un ordinateur, utilisez le module platformIO disponnible dans VScode afin de compiler et télécharger le code main.cpp dans l'arduino.

### Jetson Nano
* S'assurer que le Jetson Nano possède Ubuntu 20.04.
* Installer le projet en exécutant le fichier Installation.sh dans un terminal.
* Connecter l'arduino au Jeston Nano via un cable usb.
