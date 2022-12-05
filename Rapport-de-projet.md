Ce rapport a pour objectif de compléter le travail effectué en amont, en revenant sur ce qui n'a pas fonctionné. 

Le jour de la compétition notre robot n'a pas été efficient. Lors des entrainements, il parvenait à rapporter 2 palets en moyenne tandis que lors de la compétition il n'en ramenait qu'un seul en moyenne. 

Notre objectif dans ce rapport est d'analyser pour quelles raisons notre robot n'a pas été efficace. 

La majorité des tests ont été effectués durant les moments disponibles en séance de TP au FabLab. De plus, d'autres test ont été fait sur le temps disponible, soit chez nous ou au FabLab durant les heures d'ouverture. Le diagramme d'états a été construit ensemble durant les heures de cours et a contribué à la construction de la classe ThreadPollux. 




# Construction du programme
Nous avons commencé la construction du code par l'implémentation des classes capteurs, actionneurs et agents. La classe Capteurs permet l'instanciation des capteurs et implémente les méthodes nous permettant d'obtenir les informations que Pollux capte de son environnement. La classe actionneurs permet d'instancier les différents actionneurs que le système embarqué possède et d'implémenter les schémas d'actions utiles au bon déplacement de Pollux dans son environnement. Finalement, la classe Agents intègre ensemble la classe Capteurs et Actionneurs dans le but d'implémenter des schémas d'actions de Pollux en fonction des informations perçues par ses capteurs.




# Difficultés rencontrées
I) Les roues 

Nous nous sommes rendus compte le jour de la compétition que notre robot ne roulait pas droit. Cela a nettement compromis sa capacité à se diriger sur le terrain de jeu. Nous pensions d'abord que c'était un problème de vitesse. Nous pensions que la roue droite et la roue gauche n'étaient pas synchronisé correctement. A posteriori, nous avons testé notre hypothèse en modifiant la vitesse. Elle s'est avérée fausse. Le problème est de nature mécanique, les roues n'étaient pas correctement reliées au chassis, ce qui a pour conséquence une marche qui n'est plus droite de la part de Pollux. Une méthode pour rectifier la trajectoire de Pollux aurait pu être 

II) Le diagramme d'état

Le diagramme d'état a permis de construire le switch/case avec lequel Pollux fonctionne, il n'a pas été respecté à la lettre car certaines classes et méthodes n'etant pas fonctionnelles, leur utilisation n'était pas possible.

III) Le scan 

Le jour de la compétition notre robot était capable de scanner le terrain de jeu et de s'orienter dans une direction. Cependant, il semblait détecter des palets fantômes. 

En conclusion, notre robot n'a pas été très efficace à cause de problème d'organisation du code et de problèmes techniques qui sont survenus pendant toute la durée du projet ( notamment le port USB pour la wifi qui a cessé de fonctionner pendant une semaine). Cela nous a permis d'apprendre ce qu'est la robotique et les contraintes techniques qui s'y associent. Nous avons aussi perçu la difficulté de programmer et concevoir un automate fonctionnel. 

IV) CamIR

Une classe CamIR a été implémenté dans le but de fournir à Pollux la perception qui la caméra infrarouge offre du plateau de jeu. Nous avons réussi à extraire les différentes positions des éléments sur la table dans l'ordre des abscisses croissant. Cependant, différencier les palets des robots n'a pas été fait correctement et la classe n'a pas pu être utilisé finalement. 



Bibliographie : 
S. Russell and P. Norvig, “[Artificial Intelligence: A Modern Approach](https://lig-membres.imag.fr/PPerso/membres/pellier/lib/exe/fetch.php?media=teaching:ia:ai_book.pdf)”, Prentice Hall, 2002

 




