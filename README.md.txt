 # TP1
Nom:Makouar
PRENOM:Akram


## EXERCICE 1

ALGORITHME Saisie_PIN

CONST
    PIN_CORRECT <== "1234"

VAR
    pin_saisi : CHAINE
    tentatives : ENTIER

DEBUT
    tentatives <== 0

    REPETER
        Ecrire("donner votre code PIN : ")
        Lire(pin_saisi)  

        SI pin_saisi = PIN_CORRECT ALORS
            Ecrire("succes,Code correct")
            tentatives <== 3  
       SINON
            tentatives <== tentatives + 1
            Ecrire("Code incorrect. Tentative : ", tentatives, "/3")

            SI tentatives = 3 ALORS
                Ecrire("Carte SIM BLOQUÉE après 3 erreurs !")
            FIN SI
        FIN SI

    JUSQU'A tentatives = 3

FIN






### EXERCICE 2
ALGORITHME Echange_Des_Variables

VAR A, B, C : Entier

DEBUT

    Ecrire("Donnez la valeur de A : ")
    Lire(A)

    Ecrire("Donnez la valeur de B : ")
    Lire(B)

    Ecrire("Avant L’échange : A = ", A, "  B = ", B)

    C <== A
    A <== B
    B <== C

    Ecrire("Après échange : A = ", A, "  B = ", B)

FIN

#### EXERCICE 3
   
ALGORITHME pgcd
      VAR a, b, r : ENTIER

DEBUT
      ecrire("Donner a : ")
      lire(a)
      ecrire("Donner b : ")
      lire(b)

      Tantque b ≠ 0 Faire
            r <== a mod b
            a <== b
            b <== r
      Fin Tantque

      ecrire("Le PGCD est : ", a)
FIN


methode de recursivité

ALGORITHME pgcd_rec
      VAR a, b, resultat : ENTIER

      Fonction PGCD(x : ENTIER, y : ENTIER) : ENTIER
            Si (y = 0) Alors
                  retourne x
         Sinon
                  retourne PGCD(y, x mod y)
            Fin Si
      Fin Fonction

DEBUT
      ecrire("Donner a : ")
      lire(a)
      ecrire("Donner b : ")
      lire(b)

      resultat ← PGCD(a, b)

      ecrire("Le PGCD est : ", resultat)
FIN

3)) Les deux ont la même complexité temporelle 


##### EXERCICE 4

Premiére méthode Algorithmediviseur

ALGORITHME diviseurs

   VAR n, i : ENTIER

DEBUT

    ecrire( "Donner un entier n" )
    lire( n )

    POUR i <== 1 à n FAIRE
        SI n MOD i = 0 ALORS
            ecrire( b )
        FIN_SI
    FIN_POUR

FIN
Methode 2
ON modifie la boucle
~#

   VAR n, i : ENTIER

DEBUT

POUR i=1 à i=racinecaree(n) FAIRE
  SI n mod (1)=0 Alors ecrireln (1)
   ecrire(n div i)
  FIN SI
Fin


#### Exercice 5

ALGORITHME secret_nombre

   VAR secret, tentative, essai : ENTIER
   VAR reponse: CHAINE

DEBUT

    reponse <== "oui"

    TANTQUE reponse = "oui" FAIRE

        secret <== aleatoire( 1,100 )
        essai <== 0

        ecrire("Un nombre secret entre 1 et 100" )

        TANTQUE essai < 5 FAIRE

            ecrire( "Devinez le nombre : " )
            lire( tentative )

            essai <== essai + 1

            SI tentative = secret ALORS
                ecrire( "Félicitations nombre correct" )
                essai <== 5  
            SINON
                SI tentative > secret ALORS
                    ecrire( "Trop grand " )
                SINON
                    ecrire( "Trop petit " )
                FIN_SI
            FIN_SI

        FIN TANTQUE

        SI tentative != secret ALORS
            ecrire( "le nombre secret était : ", secret )
        FIN_SI

        ecrire( "Voulez-vous rejouer ? (oui - non)" )
        lire( reponse )

    FIN TANTQUE

FIN


#### Exercice 6

Algorithme Triangle_FLOYD

VAR n, 2,J,compt : ENTIER

DEBUT
   ecrire("entrer le nombre de lignes:")
   lire(n)
compt<==1
    POUR i de 1 à n FAIRE 
      POUR j de 1 à i FAIRE ecrire (compt)
      compt<== compt+1
      FIN POUR
        ecrineln（""）
   FIN POUR
FIN

La complexité de l'exercice 6 est o(n^2)


####  Exercice 7

 ALGORITHME somme_avec_boucle

   VAR n, i, somme : ENTIER

DEBUT

    ecrire( "Donner la valeur de n : " )
    lire( n )

    somme <== 0

    POUR i <== 1 à n FAIRE
        somme <== somme + i
    FIN_POUR

    ecrire( "La somme des entiers de 1 à ", n, " est : ", somme )

FIN


dexieme methode (correction deja faite)

ALGORITHME somme_des_entiers
      VAR nombre,somme:ENTIER

      Fonction sommeEntier (n:ENTIER): ENTIER
            Si (n = 1 ) Alors
                  retourne  n
            Sinon
                  retourne  n + sommeEntier(n-1)
            Fin Si
      Fin Fonction

DEBUT
      
      ecrire("Donner un nombre: ")
      lire(nombre)
      somme <-- sommeEntier(nombre)
      ecrire(" La somme est: ", somme)
FIN
























































