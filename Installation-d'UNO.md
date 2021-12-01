# L'installation d'UNO step by step 👍 :


***


**En premier aller sur le lien suivant et suivre les instruction :** 

[Lien installation avec Visual Studio](https://platform.uno/docs/articles/get-started-vs-2022.html)

Un fois que tout est installer il faut utiliser UNO-Check afin de vérifier l'installation net corriger les erreur de pakcage :

Pour cela il faut ouvrir l'invite de commande (en mode administrateur) puis suivre le tutoriel de UNO :

![](https://github.com/Scyruss/Uno/blob/main/WebImage/Uno-Check.PNG)

[lien pour l'utilisation de UNO check](https://platform.uno/docs/articles/uno-check.html)

**A toute les question qui seront poser sur UNO-Check Répondre YES.**

***

Ensuite une erreur devrait persister, pour la corriger il faut taper dans la barre de rechercher windows : **Features**

![](https://github.com/Scyruss/Uno/blob/main/WebImage/Img.PNG)

Dans ce menu il faut cocher les cases :

* Sous-système Windows pour linux
* Platforme de l'hyperviseur Windows
* Platforme d'ordinateur virtuel

Ensuite il faut redémarrer l'ordinateur.


***

**L'installation est presque terminé 💯 !**

Retourner dans l'invite de commande en mode admin et utilisé les fonction suivante :

`uno-check --fix   et   uno-check --force-dotnet`

[Liste de toutes les commande UNO-Check](https://platform.uno/docs/articles/uno-check.html#-f---fix-fix-without-prompt)

Normalement l'installation devrait être terminé