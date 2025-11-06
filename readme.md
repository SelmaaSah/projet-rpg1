# Mon Projet Mini-RPG en Java


Voici mon projet de RPG. Ce readme a pour but de rendre un peu plus comprehensible l'utilisation de mon rpg 


## Comment on joue ?

Le jeu est un RPG textuel. Le but est de trouver la sortie [S] du donjon, située en bas à droite de la carte.

1.  **Menu 2 (Magasin) :** On commence sans arme. Faut aller au magasin en acheter une.
2.  **Menu 4 (Explorer) :** C'est là que le jeu se passe. On peut bouger avec `haut`, `bas`, `gauche`, `droite`.
3.  **Les Combats :**
    * Si on bouge sur un `[M]` (Monstre) ou `[O]` (Obstacle), le combat se lance.
    * On choisit son arme et on attaque.
    * Tuer un `[M]` donne **15 pièces**. Tuer un `[O]` libère juste la case (pas d'argent).
4.  **Inventaire :** On peut voir ses armes et son argent.

---

##  Ma logique (Les concepts du cours)

J'ai essayé d'appliquer ce qu'on a vu, surtout le polymorphisme.

### 1. Le problème du "copier-coller"

En cours, il avait été vu que `Axe`, `Bow` et `Hammer` se ressemblaiet (tous les trois avaient des damage et un price).
Pareil pour `Monster` et `Obstacle` (tous les deux avaient des points de vies).

**Ma solution (Abstraites) :** J'ai fait deux classes "parents" `abstract` :
* `abstract class Weapon` (pour ranger `damage`, `price`)
* `abstract class Destructible` (pour ranger `ptsDeVie`, `recevoirDegats`)

Ça m'a évité de réécrire le même code partout.

### 2. Le Polymorphisme 


enir des `Monster` ou des `Obstacle` dans la même grille.

* **Avec les méthodes (Overriding) :**
    * J'ai forcée toutes les armes à avoir une méthode `asciiArt()` et `attack()` en les déclarant `abstract` dans `Weapon`.
    * Du coup, quand je fais `w.asciiArt()` dans l'inventaire, Java apelle la "bonne" version (cell de `Axe` ou de `Hammer`). 

* **Avec les paramètres (Overloading) :**
    * Ma classe `Axe` est un peu spéciale. Elle a 3 méthodes `attack()` :
        1.  `attack(Monster m)` (ratio 0.8)
        2.  `attack(Obstacle o)` (ratio 1.2)
        3.  `attack(Destructible d)` 
        Au depart j'avais fait que les deux première et j'ai rencontré pas mal d'ecrire quand il fallait détruire un monstre donc j'ai ajouté la troisieme methode
        
    



**Nom, prénom** : Sahraoui Selma
**Formation** : LP PROJET WEB
**Date** : Novembre 2025