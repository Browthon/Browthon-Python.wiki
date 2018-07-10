Vous voulez ajouter des fonctionnalités à Browthon sans pour autant casser son code ? Les addons sont faits pour vous !

# Quels connaissances faut-il pour faire un addon ?

Tout d'abord, les addons sont faire en Python. Il est donc impératif d'avoir des compétences dans ce langage de programmation.

De plus, pour les addons les plus développés, des connaissances d'autres librairies comme PyQt ou celle que vous voulez peut être nécessaire !

# J'ai les connaissances, qu'es ce que je dois faire ?

## Création du dossier et du .json

Afin de développer votre addon, il va falloir commencer par créer un dossier dans "addons" qui est lui-même dans "files". Vous pouvez nommer votre dossier comme vous voulez, mais la convention est de le nommé comme le nom de la classe principal de votre addon.

Dans ce dossier, nous allons commencer par créer le fichier **"info.json"** (ATTENTION, le fichier doit **OBLIGATOIREMENT** avoir ce nom)

Voici la structure du fichier : 
```json
{
    "Name": "Addon Example",
    "NameCode": "example",
    "Author": "LavaPower",
    "Description": "Addon example",
    "Url": "http://pastagames.fr.nf",
    "Version": "0.0.1",
    "Logo": "logo.png",
    "Activation": "True"
}
```
Explication (assez obvious) : 

* **"Name"** : C'est le nom de votre addon
* **"NameCode"** : C'est le nom de votre addon que vous donnez dans son code (Nous en parlerons plus tard)
* **"Author"** : C'est votre pseudo
* **"Description"** : C'est la description de votre addon
* **"Url"** : C'est l'url du site de votre addon (vous pouvez mettre `#` si vous n'en n'avez pas)
* **"Version"** : C'est la version de votre addon
* **"Logo"** : C'est le lien vers le logo de votr addon à partir de son dossier
* **"Activation"** : "True" signifie que votre addon est en marche, "False" qu'il ne l'est pas.

## Création de l'addon en lui même

A coté de votre fichier .json, vous allez créer un fichier .py. Vous pouvez choisir n'importe quel nom mais la convention veut qu'il ait le même que celui défini par "NameCode" dans votre .json.

Ensuite, il va falloir le remplir. Voici sa syntaxe minimum : 
```python
import sys
sys.path.append('..')


class Example:
    def load(self, main):
        pass
    
    def keyPress(self, main, event):
        pass
    
    def enterUrl(self, main, url):
        pass
    
    def openOnglet(self, main, url):
        pass
    
    def unload(self, main):
        pass

instance = Example
name = "example"
```
Explication (moins obvious) : 

* **"class Example"** : Ici, vous pouvez mettre le nom que vous voulez mais la convention veut que clui-ci correspondent à celui du dossier
* **"instance = Example"** : Il est important de ne pas changer le nom de cette variable. De plus sa valeur doit être le nom de votre classe principale
* **"name = "example"** : Il est important de ne pas changer le nom de cette variable. De plus sa valeur doit être celle définit dans le "NameCode" du info.json

Il y a aussi 5 fonctions. Elles correspondent aux différents évènements que Browthon déclenche pour les addons : 

* **"def load(self, main):"** : Cet event est déclenché juste après le chargement de Browthon ou à l'activation de l'addon. L'argument "main" correspond au widget principal de Browthon.
* **"def keyPress(self, main, event):"** : Cet event est déclenché à l'appui d'une touche. L'argument "main" correspond au widget principal de Browthon et l'argument "event" correspond à l'event de type QKeyEvent.
* **"def enterUrl(self, main, url):"** : Cet event est déclenché à l'entrée d'un url. L'argument "main" correspond au widget principal de Browthon et l'argument "url" correspond à l'url entré.
* **"def openOnglet(self, main, url):"** : Cet event est déclenché à l'ouverture d'un onglet. L'argument "main" correspond au widget principal de Browthon et l'argument "url" correspond à l'url entré.
* **"def unload(self, main):"** : Cet event est déclenché juste avant la fermeture de Browthon ou à la désactivation de l'addon. L'argument "main" correspond au widget principal de Browthon.

# Où proposer mon addon ?

Vous avez deux choix : 
- Sur le discord : https://discord.gg/kxdK7BZ
- Sur le site : http://pastagames.fr.nf/browthon (NE FONCTIONNE PAS POUR L'INSTANT)