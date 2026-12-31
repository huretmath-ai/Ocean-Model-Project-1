# This file is the research log of the project
I will describe here the process chronologically of my questioning, the attempts and the things I understand from my mistakes. I will also put here the images of the first analysis of the results 
if there is. There will be links to the jupyter files describing the code and computing of the analysis. I will use a system of tags to find easily some things in the text and will put them below.

# tags
<!--equations-->
<!--num-->
<!--questions-->
<!--sources-->
<!--approx-->
# start of the log

## 08/12/2026

Le but du projet est de modéliser un phénomène océanographique afin d'apprendre à utilise git, raffraichir mes cours de master, et réaliser un projet en autonomie. La première étape consiste
je pense à détailler les critères que le modèle doit respecter.

- Tourner sur mon ordinateur personnel
- Fonctionner en python
- pouvoir prendre en entrée des données netcdf disponible en ligne et les ressortir en netcdf.
- permettre d'explorer une problématique.

Je pensais me focaliser sur un modèle d'ondes internes afin de mobiliser ces concepts. Cependant plusieurs questions émanent : Si c'est un modèle essentiellement d'ondes internes, 
que prend il en entrées ? 
En fait j'aimerais avoir un modèle qui en fonction d'un champ de vitesse moyen et d'une topographie calcul la génération d'ondes internes et leur propagation. 
Mais est ce seulement la façon dont fonctionne le système ? 

Non, les ondes internes sont résolues par les équations de la dynamique elle même. On a un modèle océanique dans lequel on rentre une topographie, des conditions aux bords et des conditions initiales
et on obtient le champs de vitesses au court du temps. Champ qui contient les ondes internes. 

d'autres idées sont nécessaires il faut fouiller. 

De toutes façon, soit il faut créer un modèle de circulation 3D à faible résolution, soit un modèle 1D de quelque chose. Je pense qu'un modèle 1D serait sympathique pour commencer. 

## 22/12/2026
Recap :
Définition du modèle en modèle de transport de matière offline
Les objectifs sont :
- Calculer du transport de matière eulérien à partir de champs de vitesses récupérés.
- pouvoir s'adapter à plusieurs catégories de modèles différents et pourquoi pas des observations
- orientation plutôt haute résolution / régionale
- Focus océan
- langage Python ET Fortran

Comment faire ? Il faut répondre aux questions suivantes :
1) Equations du transport et approximations associées (étiquette equations)
2) Schémas numériques à utiliser (étiquette num)
3) formatage des données
4) architecture du code

pour le 4) l'idée pour l'instant est d'avoir un fichier main.py qui lance les instructions chronlogiquement en faisant appel à des sous fonctions type : fileread puis compute dans une boucle de t, puis save. Le tout en ayant initialisé des paramètres via un portail utilisateur qui peut être un autre fichier py. Les fonctions consommatrices de ressources seront en Fortran.

<!--questions-->
Faut il utiliser une boucle temporelle ?

Fondations physiques : <!--equations-->
Voir partie 1.2.3 Vallis (A general continuity equation)
On part de l'évolution temporelle d'un volume dV : 
$$\frac{D \Delta V}{Dt} = \Delta V div u$$ ...

notre équation est :
$$\frac{D \Phi}{Dt} = - \Phi divu + Q$$
avec Q le flux net des processus non conservatifs en C/ temps / volume. 

en fait cela revient à considérer $\frac{D \Phi}{Dt} = Q$ avec l'équation de continuite de la masse $\frac{D \rho}{Dt} + \rho divu = 0$


Il faut que notre équation aux dérivées partielles vérifie le théorême de cauchy - Lipschitz afin d'assurer l'unicité de la solution. 
(rappel ce n'est pas la même chose que le problème de cauchy ou il s'agit de trouver une solution particulière avec CI déterminées)
PE c'est la même chose au final ? <!--questions-->
Anyway il s'agit de dire que la dérivée de la fonction décrivant notre EDP est bornée sur I défini sur R. On va admettre que oui ca on fait pas d'opérations bizarre et on considère des grandeurs physiques.<!--approx-->


Premiers pas sur les schémas :<!--num-->

Comment numériser une EDP ? Donc une ED avec plusieurs variables (temporelle et spatiales)<!--questions-->
Il faut utiliser des méthodes particulières qui effectuent des pas dans toutes les directions 
- différences finies
- éléments finis
- volumes finis (conservatif)

Prochains objectifs : 
- Lire sur les méthodes (notamment volumes finis) cours de frederic hourdin
- déterminer un moyen de l'appliquer à notre équation

<!--sources--> 
Source : Pr Laurent Dumas cours sur les EDO,wikipedia cauchy lipschitz, wiki num methods for PDE, MNI cours partie MN, Vallis.

## 31/12/2026

<!--num--><!--approx-->
Quand on utilise les différences finies pour numériser une équation, il faut séparer le schéma temporel du schéma spatial. En schéma temporel, on se rapporte au problème d'intégration d'une
Equation différentielle ordinaire et on peut séparer les schéma en implicite, explicite et centré et d'ordre plus ou moins grand. Explicite veut dire qu'on calcul le terme suivant grâce
à des données qu'on possède déjà (c'est le schéma logique)(Euler explicite). Implicite veut dire qu'on inverse le sens du dévelopepment limité et qu'on doit résoudre une équation afin d'avoir les données nécessaires pour calculer le terme suivant (cela nécessite des étapes de calcul en plus mais montre une plus grande stabilité)(Euler implicite). Centré veut dire qu'on utilise un intervalle de deux pas de temps et une évaluation de la fonction différentielle au centre de cet interval (exemple : schéma leap frog). 

En schéma spatial il s'agit de calculer le plus précisément possible les termes de gradient et de flux. Nous utiliserons des schémas centrés d'ordre 1.
<!--approx-->
Afin de commencer nos essais et minimiser la quantité de calcul à faire nous allons nous concentrer sur un schéma final d'ordre 1. Nous avons donc Euler explicite en temporel et centré en spatial. Par la suite, on essaiera d'utiliser des schémas d'ordre supérieur et en volume fini. Cela permettra d'assurer plus de stabilité mais ajoute de la diffusion. On néglige aussi pour l'instant les termes non conservatifs Q.

L'équation numérisée est : 

$$\Phi_{ijk}^{n+1} = \Phi_{ijk}^{n} + g(n,i,j,k)$$

$$g(n,i,j,k) = - 1/2 . \omega^{n}_{ijk} . \overrightarrow{\nabla}(\Phi_{ijk}^{n}) . \overrightarrow{\Delta l}$$

$$\omega^{n}_{ijk} = \overrightarrow{u_{ijk}^{n}} . \overrightarrow{(1/\Delta l)}_{ijk}^{n} . dt$$



