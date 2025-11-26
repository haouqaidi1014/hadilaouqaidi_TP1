# hadilaouqaidi_TP1
1er projet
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

## EXERCICE 2

```
ALGORITHME echange_variables
VAR a, b, temp : ENTIER

DEBUT
ecrire("Donner la valeur de a : ")
lire(a)
ecrire("Donner la valeur de b : ")
lire(b)

temp ← a
a ← b
b ← temp

ecrire("Après échange : a = ", a, " , b = ", b)
FIN

```


## EXERCICE 3
# Q1 Methode 1 (avec boucles)
```
ALGORITHME pgcd_boucle
VAR a, b, reste : ENTIER

DEBUT
ecrire("Donner a : ")        1
lire(a)                      1
ecrire("Donner b : ")        1
lire(b)                      1

Tantque  (b != 0) Faire      n log(n)
    reste <-- a mod b
    a <-- b
    b <-- reste
Fin Tantque

ecrire("PGCD = ", a)         1
FIN

```
LA COMPLEXITE est O(1)= 5+nlog(n)

# Q2 Methode 2 (recursivite)
```
ALGORITHME pgcd_recursif
VAR a, b, resultat : ENTIER

Fonction pgcd(x : ENTIER, y : ENTIER) : ENTIER
Si (y = 0) ALORS                    1+max(1,log(n)) -->1+log(n)
    retourne x                       1
Sinon
    retourne pgcd(y, x mod y)     log(n)
Fin Si
Fin Fonction

DEBUT
ecrire("Donner a : ")               1
lire(a)                             1
ecrire("Donner b : ")               1
lire(b)                             1
resultat <-- pgcd(a, b)             2+log(n)
ecrire("PGCD = ", resultat)          1
FIN

```
LA COMPLEXITE est O(log(n))      =7log(n)
## EXERCICE 4
# Q1 :(test de 1 à n)
```
ALGORITHME diviseurs_methode1
VAR n : ENTIER

Procedure afficherDiviseurs1 (x : ENTIER)
VAR i : ENTIER
Pour i de 1 à x Faire                 1+x+2x
    Si (x mod i = 0) Alors            1*x
        ecrire(i)                     1*x
    Fin Si
Fin Pour
Fin Procedure                          

DEBUT
ecrire("Donner un nombre n : ")      1
lire(n)                              1
afficherDiviseurs1(n)                1+5x
FIN
```
LA COMPLEXITE est O(x)ou O(n)    =5x +3

# Q2 :(test jusqu’à RACINE(n))
```
ALGORITHME diviseurs_methode2
VAR n : ENTIER

Procedure afficherDiviseurs2 (x : ENTIER)
VAR i : ENTIER
Pour i de 1 à racineCarree(x) Faire    1+3 racine(x)   
    Si (x mod i = 0) Alors              1*racine(x)
        ecrire(i, " et ", x div i)        1*racine(x)
    Fin Si
Fin Pour
Fin Procedure

DEBUT
ecrire("Donner un nombre n : ")            1
lire(n)                                    1
afficherDiviseurs2(n)                      1+5racine(x)
FIN
```
LA COMPLEXITE est O(racine x).         = 5racine(x)+3
## EXERCICE 5
```
ALGORITHME deviner_le_nombre
VAR n_secret, tentative, i : ENTIER
VAR rejouer : CHAINE

DEBUT
Repeter
    n_secret <--> aleatoire(1, 100)                                     1
    Pour i de 1 à 5 Faire                                               1+5+2*5=16
        ecrire("Devinez un nombre : ")                                  1*5=5
        lire(tentative)                                                 1*5=5
        Si (tentative = n_secret) Alors                                 (1+1+1)*5=15
            ecrire("Bravo ! Vous avez trouvé le nombre secret.")        1
            i <-- 5                                                     1
            ecrire("Trop grand.")
        Sinon
            ecrire("Trop petit.")                                       1
        Fin Si
    Fin Pour
    Si (tentative ≠ n_secret) Alors                                     (1+1)*5=10
        ecrire("Le nombre était : ", n_secret)                           1
    Fin Si
    ecrire("Voulez-vous rejouer ? (oui ou non) : ")                      1
    lire(rejouer)                                                        1
Jusqu’a (rejouer ="non")                                                 1*5=5
FIN

```
LA COMPLEXITE est O(1)                                            =1+16+5+5+15+10+2+5=59   (constante )
## EXERCICE 6
```
ALGORITHME triangle_de_floyd
VAR n : ENTIER

Procedure afficherTriangleFloyd (nb : ENTIER)
VAR i, j, compt : ENTIER
compt<-- 1                                     1
Pour i de 1 à nb Faire                         1+3n
    Pour j de 1 à i Faire                      1+3n
        ecrire(compt, " ")                     1*n
        compt <-- compt + 1                    2*n
    Fin Pour
    ecrire("\n")                               1*n
Fin Pour
Fin Procedure

DEBUT
ecrire("Donner le nombre de lignes : ")         1
lire(n)                                         1
afficherTriangleFloyd(n)                        2+9n+18ncarre
FIN

```
LA COMPLEXITE est O(n carre).        =        18ncarre+9n+3
## EXERCICE 7
# Q1 
```
ALGORITHME somme_boucle
VAR n, i, somme : ENTIER

DEBUT
ecrire("Donner n : ")                   1
lire(n)                                 1
somme <-- 0                             1
POUR i de 1 à n Faire                   1+3n  
    somme <--somme + i                  2*n
Fin Pour
ecrire("Somme = ", somme)               1
FIN
```
LA COMPLEXITE est O(n).              =5n+5
# Q2 
```
ALGORITHME somme_recursive
VAR n,resultat : ENTIER

Fonction somme(x : ENTIER) : ENTIER
Si (x = 0) Alors                      1+max((1),(nlogn))
    retourne 0                         1
Sinon
    retourne x + somme(x - 1)        log(n)
Fin Si
Fin Fonction

DEBUT
ecrire("Donner un nombre:")           1
lire(n)                               1
resultat<--somme(n)                   1+1+log(n)
ecrire("Somme = ",resultat)            1
FIN

```
LA COMPLEXITE est O(log(n))  =log(n)+5