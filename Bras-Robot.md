# Assemblage du bras robot
![Assy_01](https://user-images.githubusercontent.com/72101538/155218583-c9a0ce5c-ee49-43b1-aeca-87d1dcef55dc.PNG)
![Assy_02](https://user-images.githubusercontent.com/72101538/155218696-53f7c8d3-b42a-4746-a43b-115a53e3259f.PNG)
![Assy_03](https://user-images.githubusercontent.com/72101538/155218711-ccd4dd86-3952-426d-abf7-b90e274ac9fe.PNG)
![Assy_04](https://user-images.githubusercontent.com/72101538/155218725-6f8069de-32a1-40ec-8c57-f6e775a46a18.PNG)
![Assy_05](https://user-images.githubusercontent.com/72101538/155218739-c18f408d-9c9c-4a00-9e3a-a34436ca6f6c.PNG)
![Assy_06](https://user-images.githubusercontent.com/72101538/155219073-554a89ef-d5c4-43ee-92c7-5b3669086785.PNG)
![Assy_07](https://user-images.githubusercontent.com/72101538/155219093-d2fe7822-c6d2-4790-9413-2cb5542a0ef8.PNG)
![Assy_08](https://user-images.githubusercontent.com/72101538/155219110-cf531d74-145a-4319-8b2d-9036f1ba4118.PNG)
![Assy_09](https://user-images.githubusercontent.com/72101538/155219142-dd60b79a-7b96-4cbc-952e-6ecce12d6809.PNG)
![Assy_10](https://user-images.githubusercontent.com/72101538/155219160-6328379a-d310-42c3-9e47-5d3ca503e482.PNG)
![Assy_11](https://user-images.githubusercontent.com/72101538/155219178-62812b2a-5228-40f1-8b94-2ee06b2e0042.PNG)
![Assy_12](https://user-images.githubusercontent.com/72101538/155219194-1777b69b-4979-4155-9b52-105670c856dd.PNG)

Tout crédit pour le modèle utilisé se réserve à: Carlo Franciscone, daGHIZmo (profil thingiverse: https://www.thingiverse.com/daghizmo/designs).

Certaines modifications au niveau du dimensionnement ont été apportés afin de répondre au besoin du projet RufUS: 
 1- Assise de servo moteur.
 2- Longueur des membrures.

Lien pour la license CC: https://www.thingiverse.com/thing:1454048

# Contrôle du bras robot

## Cinématique inverse

## Calibration des servo
Afin de bien modéliser le comportement réel des servos moteurs, une calibration est utilisée dans le but d'extraire une fonction approximative du signal PWM en fonction de l'angle désiré. 

Les étapes de calibration sont :

 1- Création d'une série de donnée [angles_réels, PWM_envoyés] pour chaque servo.

 2- Selon l'allure de la courbe, on utilise une fonction de linéarisation à plusieurs coefficients afin d'approximer la courbe de données discrète. 

 3- Mesuré les erreurs quadratiques afin d'assurer une précision adéquate.

 4- Modéliser la fonction de writeMicroseconds selon la fonction linéarisée obtenue.

*Pour ce faire, Matlab/Python sont de bons outils d'analyse numérique. 

# Dépendances logicielles
Pour le fonctionnement bas-niveau du bras, le code c++ doit inclure les librairies externes suivantes:

1- Servo.h, librairie Arduino pour le contrôle de servo moteur selon une commande PWM ou un angle. Lien de téléchargement: https://github.com/arduino-libraries/Servo

2- Ramp.h, librairie d'interpolation de donnée afin d'adoucir les mouvements du bras robot.

# Schéma électriques 