# This file is the research log of the project
I will describe here the process chronologically of my questioning, the attempts and the things I understand from my mistakes. I will also put here the images of the first analysis of the results 
if there is. There will be links to the jupyter files describing the code and computing of the analysis. I will use a system of tags to find easily some things in the text and will put them below.

# tags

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
