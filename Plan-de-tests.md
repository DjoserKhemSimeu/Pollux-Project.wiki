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

# 2.Description des tests d’intégration. Pour chaque test : 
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

- [ColorSensor.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ColorSensor.java) :
    public boolean onPath() {...};
    public static double scalaire(float[] v1, float[] v2) {...};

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

- [Intersections.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Intersections.java) : *
	public boolean getHoriOnVert() {...};
	public String getBord(int idx) {...};
	public int getNum() {...};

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

- [ThreadParam.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ThreadParam.java) :
	public void run() {...};

- [ThreadPollux.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/ThreadPollux.java) : 
	public void run() {...}; 

- [Zones.java](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/Zones.java) : 
(public abstract String getBord(int idx);)
(public abstract int getNum();)


- [couleursPollux](https://github.com/DjoserKhemSimeu/Pollux-Project/blob/master/src/polluxPak/couleursPollux) : 
		
## a. Description du test : Décrire le test de façon externe
## b. But du test : Décrire ce que prouve le test
## c. Principe de réalisation : Décrire la procédure de test ainsi que les paramètres
# 3. Description des tests unitaires : Pour chaque module/classe :
## a. Mise en œuvre
## b. Pour chaque jeu d’essai : Données d’entrées, résultats attendues, critère d’évaluation