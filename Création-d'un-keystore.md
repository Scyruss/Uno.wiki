Dans une premier temps il faut aller dans le répertoire ou l'on veux sauvegarder le keystore avec la commande `cd ...`

**Pour pouvoir créer un keystore et pouvoir signer son application :**

Pour cela, il faut utiliser cette commande dans le CMD windows **(Il faut personnaliser le nomdukeystore et le nom delalias)**:

`
keytool -genkey -v -keystore nomdukeystore.keystore -alias nomdelalias -keyalg RSA -keysize 2048 -validity 10000
`

Ensuite on vous demandera de entrer le mot de passes et quelques information que l'on peux l'aisser vide.

```
Entrez le mot de passe du fichier de clés :
Ressaisissez le nouveau mot de passe :
Quels sont vos nom et prénom ?
  [Unknown]:
Quel est le nom de votre unité organisationnelle ?
  [Unknown]:
Quel est le nom de votre entreprise ?
  [Unknown]:
Quel est le nom de votre ville de résidence ?
  [Unknown]:
Quel est le nom de votre état ou province ?
  [Unknown]:
Quel est le code pays à deux lettres pour cette unité ?
  [Unknown]:
Est-ce CN=Unknown, OU=Unknown, O=Unknown, L=Unknown, ST=Unknown, C=Unknown ?
  [non]:  oui

Génération d'une paire de clés RSA de 2 048 bits et d'un certificat auto-signé (SHA256withRSA) d'une validité de 10 000 jours
        pour : CN=Unknown, OU=Unknown, O=Unknown, L=Unknown, ST=Unknown, C=Unknown
[Stockage de nomdukeystore.keystore]
```

**Ensuite entrer ces information dans les paramètres du projet android :** _ProjetAndroid -> Propriété_

![](https://github.com/Scyruss/Uno/blob/main/WebImage/KeyStore.png)