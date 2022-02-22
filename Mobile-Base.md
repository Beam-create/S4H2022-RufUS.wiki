# How to build the mobile base
![Base_mec_cool](https://user-images.githubusercontent.com/72213923/155202295-f0e4fc5b-6d43-4b49-9942-6be311430c08.jpg)

The mobile base is made out of easy to find materials and components. Its completion require access to a wood laser cutter, 3d printer and electronics tools such as a welding iron, multimeter and 12V power source.

## Bill Of Material
* M3 X 0.5 screws
* M3 X 0.5 nuts
* 2' X 3' X 1/4" plywood
* 80mm Mecanum Wheels ([robotshop](https://www.robotshop.com/ca/en/80mm-mecanum-wheel-kit-4x.html))
* Pololu 50:1 12VDC motor ([pololu](https://www.pololu.com/product/4753))
* Servocity 1/4" hub ([servocity](https://www.servocity.com/0-250-0-770-set-screw-hub/))
* Pololu motor mount ([pololu](https://www.pololu.com/product/1084))
* Arduino Mega 2560 ([arduino](https://store-usa.arduino.cc/products/arduino-mega-2560-rev3))
* Cytron MD13s drives ([cytron](https://www.cytron.io/p-13amp-6v-30v-dc-motor-driver))
* Dupont Connector kits ([amazon](https://www.amazon.ca/Yangoutool-Dupont-connecteurs-cliquet-JST-XH/dp/B07X9MJ8G2/ref=sr_1_3_sspa?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=22K7F4Z52OQK1&keywords=jst+connector+kit&qid=1645481928&sprefix=jst+connector+kit%2Caps%2C71&sr=8-3-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUFFVjVON0VMUDJCRUImZW5jcnlwdGVkSWQ9QTA0OTM2NDYzUFdHRDM1M1NMMUROJmVuY3J5cHRlZEFkSWQ9QTAwMjk1ODM5VlFUSjM0OTNUS0Emd2lkZ2V0TmFtZT1zcF9hdGYmYWN0aW9uPWNsaWNrUmVkaXJlY3QmZG9Ob3RMb2dDbGljaz10cnVl))
* Protoboard kit ([amazon](https://www.amazon.ca/-/fr/circuit-imprim%C3%A9-comprenant-prototypes-connecteurs/dp/B07CK3RCKS/ref=sr_1_19?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3NVZLTCBUQTI6&keywords=protoboard+kit&qid=1645482000&sprefix=protoboard+kit%2Caps%2C71&sr=8-19))
* Grove connector ([robotshop](https://www.robotshop.com/ca/fr/connecteur-grove-4-broches-10.html))
* PCB spacer kit ([amazon](https://www.amazon.ca/Litorange-entretoises-hexagonales-femelle-circuit/dp/B07TP2YYQB/ref=sr_1_1_sspa?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=3PX4RNR4ABLM5&keywords=pcb+spacer&qid=1645482172&sprefix=pcb+spacer%2Caps%2C74&sr=8-1-spons&psc=1&spLa=ZW5jcnlwdGVkUXVhbGlmaWVyPUEyMzhTRTFZSEFKTVYzJmVuY3J5cHRlZElkPUExMDMyMzczUlg1QkE5RUk1STRVJmVuY3J5cHRlZEFkSWQ9QTA3NTI5NDUyWEg1OUNPOEtOWDhXJndpZGdldE5hbWU9c3BfYXRmJmFjdGlvbj1jbGlja1JlZGlyZWN0JmRvTm90TG9nQ2xpY2s9dHJ1ZQ==))
* 22 awg wires ([robotshop](https://www.robotshop.com/ca/fr/kit-fils-pvc-noyau-solide-plusivo-22awg-6-couleurs-10-m-chacun.html))

## Mechanical Assembly
Refer to the BASE/CAD folder for details about assembly, STL and DXF files for making the parts.
### Frame assembly
![S4H2022_Base_000](https://user-images.githubusercontent.com/72213923/155043265-a48b9cb9-ba62-4f9d-9cca-9c9b88f82a11.JPG)

### Wheel assembly
![S4H2022_Base_wheel_assy](https://user-images.githubusercontent.com/72213923/155043038-8b1f1ff6-de8e-483d-bc60-c8016de359c1.JPG)

## Electrical Assembly
![Base_elec](https://user-images.githubusercontent.com/72213923/155202543-286f9da8-20ac-4cc9-b509-e796d946be58.jpg)

### Custom protoboard
A protoboard was designed as an interface between the motor drives, the encoders and the arduino. The protoboard redirect power from the power-supply to every components, and connects the relevent pins from the drives and encoders to the arduino.

Electrical schematics of the protoboard:
![Protoboard_bb](https://user-images.githubusercontent.com/72213923/155229780-27ae935b-ab3d-436e-97aa-f6ffdb75b204.jpg)

### Components layout

## Setup
