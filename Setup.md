# Introduction

Salut mon grand, on va apprendre à setup un environnement de développement de WhatThePhoqueBot (wtpbot) ! (WAAAAAAAAAAAAAAAAAAAAAAA) 😲 <br/>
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

Voilà déjà on a une bonne base. 😎 <br/>
Maintenant il nous reste une bonne partie !

# Prérequis
Donc maintenant que je considère que vous êtes passé sous Linux, voici ce qu'il y a à installer : [Prérequis](https://github.com/LotharieSlayer/wtpbot/blob/main/README.md#pr%C3%A9requis) <br/>

D'abord, on va démarrer un terminal pour configurer et mettre à jour et installer git et Visual Studio Code à votre Linux si vous ne l'avez pas déjà fait : 

```
sudo apt update
sudo apt upgrade
sudo apt install git
sudo apt install snapd
sudo snap install code --classic
```

En effet, Linux est très centré sur le terminal, globalement beaucoup de choses passent par le terminal pour installer des logiciels sur Linux. Un terminal si vous ne savez vraiment pas ce que c'est, c'est comme faire des actions sur votre machine, sauf que plutôt que d'utiliser l'interface qu'on vous propose avec une souris, vous allez le faire avec des lignes de "code". Ça a des avantages et des inconvénients dont vous vous rendrez compte par vous même. Vous pouvez tester de changer de dossier par exemple avec la commande `cd` et `ls` pour voir l'intérieur de ce dossier.
```
ls # Pour voir ce qu'il y a dans le dossier dans lequel vous êtes
cd Documents # Pour accéder au dossier Documents
cd .. # Pour revenir au dossier parent
```

Ensuite NodeJS : https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-20-04-fr
```
sudo apt install nodejs npm
npm i -g nodemon
```
À noter, j'ai ajouté nodemon pour plus tard. <br/>

Maintenant MongoDB ici (facultatif, si vous êtes un/une néophyte, ne le téléchargez surtout pas) : https://www.mongodb.com/docs/manual/installation/ <br/>
Sélectionnez la plateforme que vous avez et suivez les instructions ! C'est facultatif, vous n'êtes pas obligé de setup Mongo car une base de données Enmap est déjà présente de base dans la bot sans que vous n'ayez rien à faire. Certains plugins peuvent nécessité MongoDB mais ce cas est très rare, vous n'en aurez pas besoin et pourrez l'intégrer plus tard.

# Installation
Et ensuite l'installation : [Installation](https://github.com/LotharieSlayer/wtpbot/blob/main/README.md#installation) <br/>

En premier lieu, il faut copier le code de WhatThePhoqueBot sur ta machine, pour déplace toi dans le dossier de ton choix avec le terminal et sa commande `cd` et clone le code : 
```
git clone https://github.com/LotharieSlayer/wtpbot/
```

### Ensuite on va configurer MongoDB rapidos (facultatif)
Tu vas dans `/etc/mongod.conf` et tu l'édites avec ce que tu veux, tu enlèves les # qui traines devant ces deux lignes.
```
replication:
   replSetName: "rs0"
```
Et tu fais `systemctl restart mongod` dans ton terminal. <br/>
Toujours dans ton terminal tu fais `mongosh` puis `rs.initiate()` puis tu fais entrée, entrée, entrée jusqu'à revenir sur le truc normal, et voilà c'est finito.

### Génération du token

Maintenant faut générer un token pour ton Bot pour le faire communiquer avec Discord <br/>
Du coup faut aller sur https://discord.com/developers/applications, créer une application, dans bot créer un bot, cliquez sur Reset Token, le copier, le coller dans un fichier nommé .env dans wtpbot/src/ sous la forme `TOKEN="votre token"` et voilà. <br/>
Pour l'ajouter a ton serveur, `https://discord.com/api/oauth2/authorize?client_id=VOTRE_CLIENT_ID&permissions=8&scope=bot%20applications.commands` ce lien tu le prends, tu remplaces `VOTRE_CLIENT_ID` par le Client ID de ton bot (PAS LE TOKEN), tu vas le trouver tkt, et ensuite tu colles ce lien dans ton navigateur et tu l'ajoutes à ton serveur.

# Démarrage
Enfin le démarrage : [Démarrage](https://github.com/LotharieSlayer/wtpbot/blob/main/README.md#d%C3%A9marrage) <br/>

Pour démarrer le bot la première fois :
Lancez votre terminal dans le dossier du bot (genre depuis wtpbot/) et ensuite faites
```
code .
npm i
npm run first
npm run dev
```
Visual Studio Code est lancé, le bot devrait être connecté, avoir chargé les plugins, et vous dire dans quels guilds (serveurs) il est ! <br/>
Plus tard pour le relancer, il n'y a plus qu'à faire `npm run dev` !

