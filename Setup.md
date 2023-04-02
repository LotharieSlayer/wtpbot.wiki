# Introduction

Salut mon grand, on va apprendre à setup un environnement de développement de WhatThePhoqueBot ! (WAAAAAAAAAAAAAAAAAAAAAAA) 😲 <br/>
On va faire très simple et hyper néophyte/drôle pour bien comprendre tous les rouages du setup, ça va juste demander un peu de lecture.

Donc du coup ce qu'il faut faire pour setup déjà c'est d'**avoir une machine Linux**, alors oui c'est un peu relou mais c'est vachement mieux pour tout. Que ce soit développer, installer des logiciels, gérer les plugins wtpbot, mais c'est vrai que ça peut etre un peu relou si vous déployez pas sur des vrais serveurs de sortir de vos habitudes Windows... Bref **si vous préférez Windows** ya pas de problèmes mais malheureusement **vous n'aurez probablement pas accès à certaines features...** Genre installer la base de données (MongoDB) vous allez voir vous allez vous arracher les cheveux tellement Windows ça pue la merde.

Si vous souhaitez essayer Linux, je vous recommande **Debian ou Ubuntu** (plus Windows friendly) qui sont deux systèmes d'exploitations utilisant Linux, et vous le mettez en **Dual-Boot avec votre Windows sur votre PC**. Voilà le tuto de titouan pour le faire : https://www.youtube.com/watch?v=coEXi2SInZQ (en vrai c'est un crakito le bougre)

<details><summary> ◀️ Aparté pour les geeks ☝🤓 (si vous êtes un gros geek cliquez sur la flèche à gauche)</summary>
Fous fous dites furement : "MOI FE PEUX FAIRE AVEC WSL !" Malheureusement non, c'est de la merde aussi on a besoin d'outils assez avancés (genre systemctl), alors ptet que ça marche mtn, si c'est le cas tant mieux, mais à l'heure actuelle ça marche pas (genre meme des paquets snap à l'heure ou je rédige c'est incompatible), et la vous vous dites "OUI MAIS YA TOUFOURS LES VM", et perso si vous y arrivez je veux bien savoir comment vous avez fait car j'ai moi-même eu des problèmes avec MongoDB à cause de la virtualisation.
</details>

**Si vous souhaitez rester sur Windows sans Dual-Boot**, il y a plusieurs solutions qui s'offre à vous quand même : 
- **Docker** <br/>
Alors lui, je le recommande pas du tout parce que ça va détruire votre machine si elle n'est pas assez puissante, mais surtout cette solution n'est absolument pas adapté pour les néophytes. Cependant, je sais qu'elle marche mais elle reste super relou pour pas mal de points et je ne vous la conseille pas même en tant qu'utilisateur avancé pcq ya plus simple)
- **SSH / VS Code Server** (c'est ma solution personnellement) <br/>
Alors pour faire simple, vous allez vous connecter à une machine Linux distante via votre connexion Internet, c'est extremement pratique car vous n'avez plus qu'une seule machine pour tout. Si comme moi vous avez 4/5 PCs et que vous avez la flemme de re-configurer une énième fois un environnement de développement, c'est le meilleur bail car vous n'avez plus qu'à vous connecter à cette dites machine !
Deux ou trois désavantages : Faut toujours avoir une connexion Internet pour pouvoir coder, Faut avoir une machine Linux qui tourne H24 chez vous ou un VPS que vous payez (c'est un PC a distance mais pas chez vous), et si nécessaire faut comprendre c'est quoi des ports et comment les ouvrir
- **GitHub Codespaces** <br/>
Si vous êtes étudiant, vous pouvez avoir GitHub Pro et avoir cette machine VPS quasi gratuitement pour développer dessus. En gros Codespaces c'est un nombre d'heures qui vous est donné par mois, c'est pour ça que je dis que c'est gratuit pcq vous en avez largement assez avec GitHub Pro.

Honnêtement, si vous êtes prêt à setup ce genre de choses, c'est que vous êtes un utilisateur avancé, sinon **je vous conseille VIVEMENT un Dual-Boot Linux.**

Voilà déjà on a une bonne base.