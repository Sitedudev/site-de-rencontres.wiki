# Welcome to the site-de-rencontres wiki!

Pour vous aider au mieux lorsque vous allez utiliser le site.
 
Il faut impérativement que vous ayez **l'extension GD** et **intl** d'activé dans votre fichier **php.ini** (uniquement la version que vous utiliser en cours)
 ***
Sur **MAMP** ce fichier se trouve ici : 
* MAMP\conf\phpX.X.X (X.X.X --> la version du PHP que vous utilisez)
 
 
Sur **XAMP** ou **WAMP** ce fichier se trouve ici : 
* XAMP\php\phpX.X.X
 
*** 
Les lignes à décommenter sont : 

Sous MAMP :
<br/><br/>extension=php_gd.dll
<br/>extension=php_intl.dll

Sous **XAMP** ou **WAMP** :
<br/><br/>extention=gd
<br/>exention=intl

***
Une fois les modifications enregistrées, _**il ne faut pas oublier pas de redémarrer votre serveur **_(MAMP, XAMP ou WAMP)
***

extention GD --> problème pour l'importation des images (galerie d'images et avatar)
<br/>extention intl --> problème avec la fonction **grapheme_strlen** de PHP

Si vous rencontrez encore un problème alors il faudra que vous vous rendez dans le dossier php/phpX.X.X et que vous copiez les fichier ice*.dll et que vous les coller dans le dossier apache\bin

Sous MAMP :
* Copier les fichiers --> MAMP\bin\php\phpX.X.X
* Coller les fichier --> MAMP\bin\apache\bin\

Sous XAMP ou WAMP : 
* Copier les fichiers --> XAMP\php\phpX.X.X
* Coller les fichier --> XAMP\apache\bin\
