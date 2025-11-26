# hadilaouqaidi_TP1
1er projet
# TP1
### Nom :Aouqaidi
### Prenom: Hadil
## EXERCICE 1 :
```
ALGORITHME saisie_code_PIN
VAR pin, tentatives : ENTIER
CONST pin_correct = 8112 : ENTIER

DEBUT
tentatives <-- 0
Repeter
    ecrire("Entrer votre code PIN : ")
    lire(pin)
    Si (pin = pin correct) Alors
        ecrire("succès accès .")
        tentatives <-- 3 
    Sinon
        tentatives <-- tentatives + 1
        Si (tentatives < 3) Alors
            ecrire("erreur. ")
        Sinon
            ecrire("blocage après 3 erreurs.")
        Fin Si
    Fin Si
Jusqu’a(tentatives = 3)
FIN

```
la complixite est O(1).
## EXERCICE 2

```
ALGORITHME echange_variables
VAR a, b, temp : ENTIER

DEBUT
ecrire("Donner la valeur de a : ")
lire(a)
ecrire("Donner la valeur de b : ")
lire(b)

temp <-- a
a <-- b
b <-- temp

ecrire("Après échange : a = ", a, " , b = ", b)
FIN

```
La complixite est O(1).

## EXERCICE 3
# Q1 Methode 1 (avec boucles)
```
ALGORITHME pgcd_boucle
VAR a, b, reste : ENTIER

DEBUT
ecrire("Donner a : ")
lire(a)
ecrire("Donner b : ")
lire(b)

Tantque  (b != 0) Faire
    reste <-- a mod b
    a <-- b
    b <-- reste
Fin Tantque

ecrire("PGCD = ", a)
FIN

```
LA COMPLIXITE est O(1).

# Q2 Methode 2 (recursivite)
```
ALGORITHME pgcd_recursif
VAR a, b, resultat : ENTIER

Fonction pgcd(x : ENTIER, y : ENTIER) : ENTIER
Si (y = 0) ALORS
    retourne x
Sinon
    retourne pgcd(y, x mod y)
Fin Si
Fin Fonction

DEBUT
ecrire("Donner a : ")
lire(a)
ecrire("Donner b : ")
lire(b)
resultat <-- pgcd(a, b)
ecrire("PGCD = ", resultat)
FIN

```
LA COMPLIXITE est O(nlog(n)).
## EXERCICE 4
# Q1 :(test de 1 à n)
```
ALGORITHME diviseurs_methode1
VAR n : ENTIER

Procedure afficherDiviseurs1 (x : ENTIER)
VAR i : ENTIER
Pour i de 1 à x Faire
    Si (x mod i = 0) Alors
        ecrire(i)
    Fin Si
Fin Pour
Fin Procedure

DEBUT
ecrire("Donner un nombre n : ")
lire(n)
afficherDiviseurs1(n)
FIN
```
LA COMPLIXITE est O(n).

# Q2 :(test jusqu’à RACINE(n))
```
ALGORITHME diviseurs_methode2
VAR n : ENTIER

Procedure afficherDiviseurs2 (x : ENTIER)
VAR i : ENTIER
Pour i de 1 à racineCarree(x) Faire
    Si (x mod i = 0) Alors
        ecrire(i, " et ", x div i)
    Fin Si
Fin Pour
Fin Procedure

DEBUT
ecrire("Donner un nombre n : ")
lire(n)
afficherDiviseurs2(n)
FIN
```
LA COMPLIXITE est O(racine n).
## EXERCICE 5
```
ALGORITHME deviner_le_nombre
VAR n_secret, tentative, i : ENTIER
VAR rejouer : CHAINE

DEBUT
Repeter
    n_secret ← aleatoire(1, 100)
    Pour i de 1 à 5 Faire
        ecrire("Devinez un nombre : ")
        lire(tentative)
        Si (tentative = n_secret) Alors
            ecrire("Bravo ! Vous avez trouvé le nombre secret.")
            i <-- 5
        Sinon Si (tentative > n_secret) Alors
            ecrire("Trop grand.")
        Sinon
            ecrire("Trop petit.")
        Fin Si
    Fin Pour
    Si (tentative ≠ n_secret) Alors
        ecrire("Le nombre était : ", n_secret)
    Fin Si
    ecrire("Voulez-vous rejouer ? (oui ou non) : ")
    lire(rejouer)
Jusqu’a (rejouer ="non")
FIN

```
LA COMPLIXITE est O(1).
## EXERCICE 6
```
ALGORITHME triangle_de_floyd
VAR n : ENTIER

Procedure afficherTriangleFloyd (nb : ENTIER)
VAR i, j, compt : ENTIER
compt<-- 1
Pour i de 1 à nb Faire
    Pour j de 1 à i Faire
        ecrire(compt, " ")
        compt <-- compt + 1
    Fin Pour
    ecrire("\n")
Fin Pour
Fin Procedure

DEBUT
ecrire("Donner le nombre de lignes : ")
lire(n)
afficherTriangleFloyd(n)
FIN

```
LA COMPLIXITE est O(n carre).
## EXERCICE 7
# Q1 
```
ALGORITHME somme_boucle
VAR n, i, somme : ENTIER

DEBUT
ecrire("Donner n : ")
lire(n)
somme <-- 0
POUR i de 1 à n Faire
    somme <--somme + i
Fin Pour
ecrire("Somme = ", somme)
FIN
```
LA COMPLIXITE est O(n).
# Q2 
```
ALGORITHME somme_recursive
VAR n,resultat : ENTIER

Fonction somme(x : ENTIER) : ENTIER
Si (x = 0) Alors
    retourne 0
Sinon
    retourne x + somme(x - 1)
Fin Si
Fin Fonction

DEBUT
ecrire("Donner un nombre:")
lire(n)
resultat<--somme(n)
ecrire("Somme = ",resultat)
FIN

```
LA COMPLIXITE est O(n).




















