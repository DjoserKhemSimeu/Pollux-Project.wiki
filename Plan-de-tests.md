# 1. Présentation de tests
Ce document regroupe les tests utilisés afin d'attester du bon fonctionnement des différentes classes et méthodes de notre programme, ainsi que son efficacité dans le cadre de sa participation à la compétition.
## a. Attentes

## b. Liste des classes à tester
* [Actionneurs.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Actionneurs.java) : concerne les moteurs de Pollux.
* [Agents.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Agents.java) : structurer les ressources de Pollux.
* [Capteurs.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Capteurs.java) : concerne les capteurs de Pollux.
* [Case.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Case.java) : représentation d'une case (zone) de l'espace de jeu.
* [ColorSensor.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ColorSensor.java) : classe 
* [Competition.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Competition.java) : élaboration de la stratégie de jeu.
* [Espace.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Espace.java) : représentation de l'espace de jeu (composé d'un tableau de zones).
* [Etat.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Etat.java) : permet d'implémenter les états de Pollux.
* [Intersections.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Intersections.java) : représentation des intersections des lignes de couleurs sur l'espace de jeu.
* [Ligne.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Ligne.java) : représentation des lignes (zone) de couleurs sur l'espace de jeu.
* [TestColor.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/TestColor.java) : classe test de la classe [ColorSensor.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ColorSensor.java).
* [ThreadParam.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ThreadParam.java) : 
* [ThreadPollux.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ThreadPollux.java) : 
* [Zones.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Zones.java) : super-classe abstraite de Case et Ligne.
* [couleursPollux](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/couleursPollux) : fichier comprenant les RGB de chaque couleur captée par Pollux sur l'espace de jeu.

## c. Annexes
mettre liens cdc plan de dev etc...

# 2.Description des tests d’intégration. Pour chaque test : 
	public void rotateG(int t) {...}
	public void rotateR(int t) {...}
	public  void avance(int t) {...}
	public  void avance() {...}
	public void recule() {...}
	public void lacherPallet() {...}
	public boolean isMoving() {...}
	public double getAngle() {...}
	public void tournerTo(double différence) {...}
	public void tournerScan(boolean dir) {...}
	public void stop() {...}
	public void actionPince() {...}
	public void addAngle(int deg,boolean dir) {...}
	public void tourner(boolean dir,double nbQuartT) {...}
	public void tournerR(boolean dir,int nbQuartT) {...}
	public void endS() {...}
	public void startS() {...}
	public void speed(int s) {...}
	public void recule(int d) {...}
		
## a. Description du test : Décrire le test de façon externe
## b. But du test :Décrire ce que prouve le test
## c. Principe de réalisation : Décrire la procédure de test ainsi que les paramètres et
# 3. Description des tests unitaires : Pour chaque module/classe :
## a. Mise en œuvre
## b. Pour chaque jeu d’essai : Données d’entrées, résultats attendues, critère d’évaluation