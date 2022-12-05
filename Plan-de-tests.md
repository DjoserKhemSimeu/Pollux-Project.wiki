# 1. Présentation de tests
Ce document vise à décortiquer les tests effectués dans le contexte du projet Intelligence Artificiel. Ces tests ont pu être effectués lors des séances de cours ou lors de nos moments disponibles durant lesquels nous avons fait des tests. Ces tests nous permettent de vérifier divers dimensions du projet, les tests unitaires permettent de vérifier le bon fonctionnement des modules indépendants du projet; les tests d’intégration permettent de vérifier le bon fonctionnement du système embarqué lors de l’utilisation de de différents modules indépendants simultanément; les tests fonctionnels nous permettent de vérifier que le système embarqué (structure de pollux + code) répondent bien aux exigences fixées au sein du cahier des charges. 
## a. Attentes

## b. Liste des classes à tester
* [Actionneurs.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Actionneurs.java) : concerne les moteurs de Pollux.
* [Agents.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Agents.java) : structurer les ressources de Pollux.
* [Capteurs.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Capteurs.java) : concerne les capteurs de Pollux.
* [Case.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Case.java) : représentation d'une case (zone) de l'espace de jeu.

* [Competition.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Competition.java) : appel a la methode run de la classe ThreadPollux
* [Espace.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Espace.java) : représentation de l'espace de jeu (composé d'un tableau de zones). 
* [Etat.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Etat.java) : permet d'implémenter les états de Pollux.

* [Ligne.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Ligne.java) : représentation des lignes (zone) de couleurs sur l'espace de jeu.
* [TestColor.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/TestColor.java) : classe qui permet l'étalonnage des couleurs.

* [ThreadPollux.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ThreadPollux.java) : classe qui contient la le switch definissant les action de pollux
* [Zones.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Zones.java) : super-classe abstraite de Case et Ligne.
* [couleursPollux](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/couleursPollux) : fichier comprenant les codes RGB de chaque couleur captée par Pollux sur l'espace de jeu.

## c. Annexes
* [Cahier des charges](https://github.com/DjoserKhemSimeu/Pollux-Project/wiki/Cahier-des-charges)
* [Diagramme à état](https://github.com/DjoserKhemSimeu/Pollux-Project/wiki/Diagrammes-%C3%A0-%C3%A9tat-de-Pollux)
* [Code source et documentation interne](https://github.com/DjoserKhemSimeu/Pollux-Project/tree/master/src/polluxPak)

# 2.Listes des methodes a testé pour chaque classes
- [Actionneurs.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Actionneurs.java) :
	public void rotateG(int t) {...};
	public void rotateR(int t) {...};
	public  void avance(int t) {...};
	public  void avance() {...};
	public void recule() {...};
	public void lacherPallet() {...};
	public boolean isMoving() {...};
	public double getAngle() {...};
	public void tournerTo(double différence) {...};
	public void tournerScan(boolean dir) {...};
	public void stop() {...};
	public void actionPince() {...};
	public void addAngle(int deg,boolean dir) {...};
	public void tourner(boolean dir,double nbQuartT) {...};
	public void tournerR(boolean dir,int nbQuartT) {...};
	public void endS() {...};
	public void startS() {...};
	public void speed(int s) {...};
	public void recule(int d) {...};

- [Agents.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Agents.java) : 
	public double getAngle() {...};
	public double getDistance() {...};
	public boolean detectionPallet() {...};
	public boolean tournerLigne(String c, int i) {...};
	public boolean passeLigne() {...};
	public String passeLigneR() {...};
	public String getColor() {...};
	public String majColor() {...};
	public static HashMap<Integer,Double>chercheDis(ArrayList<Double> dist) {...};
	public double tabMoy(double[]d) {...};
	private ArrayList<Double> tourScan(int deg, boolean dir) {...};		
	public double moyArrays(ArrayList<Double>t) {...};
	public double moy2Arrays(ArrayList<Double>t) {...};
	public double ecartType(ArrayList<Double>t) {...};
	public ArrayList<Double> distDiff() {...};
	public Map<Integer,Double> cleanDis(Map<Integer,Double> dis) {...};
	public Espace getEspace()  {...};
	public void scanf(int agl) {...};
	public int scan() size=distances.size() {...};
	public void chercheAngle()  {...};
	public void action() {...};
	public String MajPos() {...};

- [Capteurs.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Capteurs.java) : 
	public void maj() {...};
	public String getColor() {...};
	public void close() {...};
	public double getDistance() {...};
	public boolean getTouch() {...};

- [Case.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Case.java) : package polluxPak;
	public String getBord(int cote) {...};
	public int getNum() {...};



- [Competition.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Competition.java) : 

- [Espace.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Espace.java) : 
	private void initiliaze()  {...};
	public boolean changementEsp()  {...};
	private boolean changementLigne() {...};
	private boolean majLigne() {...};
	public boolean changementCase() {...};
	public Zones getZone() {...};
	public int[] getIJ() {...};
	public int getNumCase() {...};

- [Etat.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Etat.java) : 
	public int getNum() {...};
	public String toString() {...};



- [Ligne.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Ligne.java) : 
	public String getBord(int idx) {...};
	public int getNum() {...};
	public String getColor() {...};
	public double[] getMinMaxH() {...};
	public double[] getMinMaxB() {...};

- [TestColor.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/TestColor.java) :
	public void initialization() {...};
	public String getColor() {...};
	public static double scalaire(float[] v1, float[] v2) {...};



- [ThreadPollux.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ThreadPollux.java) : 
	public void run() {...}; 

- [Zones.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Zones.java) : 
(public abstract String getBord(int idx);)
(public abstract int getNum();)


- [couleursPollux](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/couleursPollux) : 
		

# 3. Description des tests unitaires :

## Test des méthodes de la classe Capteurs
Nous avons tester la classe Capteurs, chaque capteurs a été testé indépendamment: 
- le ColorSensor: la classe TestColor a pris en charge l’initialisation du ColorSensor, un objet TestColor a été définie comme attribut de la classe. La méthode getColor retourne une String représentant la couleur perçue par le capteur. Nous avons tester cette méthode en affichant la couleur capté sur la console pour vérifier qu'elle correspondait à la couleur présenter.
- le TouchSensor: Un attribut EV3TouchSensor est défini dans la classe Capteurs, son initialisation se fait dans le constructeur de cette classe. Une méthode getTouch retourne un booléen qui indique si le capteur est activé. Nous avons tester cette méthode via la console qui nous affichait si le "true" si le capteur été touché ou "false" sinon.
- l'UltrasonicSensor: Un attribut EV3UltrasonicSensor est défini dans la classe Capteurs, son initialisation se fait dans le constructeur  de cette classe. Une methode getDistance retourne un double représentant la distance perçue. Nous avons testé cette méthode en affichant sur la console la distance captée et vérifiée si ces information était cohérente .
## Test des méthodes de la classe Actionneurs
- avance(), recule(),actionPince() & stop(): Nous avons testé les méthodes avance, recule et stop en vérifiant le comportement du robot après l’appelle de ces méthodes

- l'ensemble des méthodes de rotation: Les attributs de classes QuartT et DQuartT représente l'angle de rotation des roues nécessaire à obtenir un angle de 90° en avant et en arrière. Il a fallu testé par tâtonnement pour obtenir les valeurs adéquate sur l'ensemble des méthode de rotation

# 4. Description des Test d'intégration
La classe Agent représente la coordination des classe Capteurs, Actionneurs et Espace.
## Test de la classe Agent
### Classe Espace:
La classe espace définie les différentes zones du terrain, le terrain est représenter sous forme d'un tableau de Zone et d'un tableau de booleen où une valeur est égale a true et les autre false, cette valeurs corespond à la Zone sur laquelle pollux se trouve. Nous avons dans un premier temps testé la mise a jour de la position de pollux sur un tableau de case 3x3 (ne pérennant pas en compte les lignes noires). Les test nous renvoyait des information cohérente. Mais lorsque l'on a implémenter la classe Ligne parmi le tableau de zones que l'on a agrandit en 5x5 les résultats n'était plus bon ce qui nous a fait renoncé à l'implémentation de la classe espace dans la classe Agents.
### Méthodes de classe
- detectionPallet(): La méthode detectionPallet permet à pollux lorsqu'il avance de détecter si il a un palet en face de lui ou non. Nous avons tester cette méthode dans plusieurs situation, avec un palet sans palet et face à un mur. les résultats observés étaient fiable.
- eviteRobot() : La methode eviteRobot() permet a pollux d'eviter un robot par la droite. Nous avons tester cette methode dans plusieurs condition: avec un obstacle en mouvement qui arrive en face, avec un obstacle en mouvement qui arrive par un coté. les résultats observé était plutôt aléatoire. 
- scan(int i) : la methode scan fait effectuer a pollux scan de i*90° et repérer les discontinuité (palets) pour ensuite aller attraper la plus proche. Nous avons tester cette methode dans plusieurs conditions : avec un palet, avec plusieurs palets, sans palets. Les résultats observés ont été variable : avec un palet à moins de 1 mètre les résultats étaient majoritairement corrects, mais dans les autres situations les résultats n'était pas satisfaisants.
# 5.Description des Test fonctionnel
Nous avons produit des simulation grace à la methode run de la classe ThreadPollux qui définis la strategie utiliser par pollux pour ramasser un nombre maximum de palets. Les différentes simulation que l'ont a effectuer nous produisait des resultat trés variables du a la non reproductibilité des resultat correct du scan.
 





