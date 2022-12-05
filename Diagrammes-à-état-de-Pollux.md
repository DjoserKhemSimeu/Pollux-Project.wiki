
# Premier diagramme à états

![P0 (1)](https://user-images.githubusercontent.com/74156481/194590816-1c76dd63-02d4-4302-ae65-a2ed12c321b1.png)

##   Etats 
###  P0 = Etat initial 
###  B1 = premier but 
###  B2 = deuxième but 
###  Sc = Pollux scanne son environnement 
###  OT = objet trouvé 
###  ONP = l'objet trouvé n'est pas un palet 
###  OP = l'objet trouvé est bien un palet 
###  C = palet chopé par Pollux 
###  B = BUT  

# Deuxième diagramme à états

![image](https://user-images.githubusercontent.com/112876945/205754259-e99e9b14-7a44-42c9-a735-6f4dd575e8a9.png)

### paletA = palet Attrapé
### 0palet = pas de palet trouvé
### Secours1 vise à utiliser une stratégie de repli si le robot ne trouve plus de palets, cherche les palets en suivant les lignes.
### FinParcours = plus de palets sur le terrain 
### Secours2 vise à utiliser la caméra infrarouge en tant que dernier repli pour rechercher les palets, cette méthode n'étant pas fonctionnelle, elle ### n'a pas été utilisée
## 