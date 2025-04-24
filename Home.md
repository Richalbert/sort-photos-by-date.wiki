

### Source
[EXIF Format](https://fr.wikipedia.org/wiki/Exchangeable_image_file_format#Liste_des_principales_m%C3%A9tadonn%C3%A9es_EXIF)

[datetime](https://docs.python.org/fr/3.6/library/datetime.html)

[datetime format](https://www.geeksforgeeks.org/python-datetime-strptime-function/)

# Ce que fait le code

### 1. Les imports
<code>import os
import sys
from datetime import datetime
from PIL import Image
from PIL.ExifTags import TAGS</code>


- **os**, **sys** : manipuler le système de fichiers et les arguments en ligne de commande

- **datetime** : convertir des dates EXIF en objets dates

- **Pillow** (PIL) : pour lire les images et leurs métadonnées

- **ExifTags**.TAGS : pour traduire les codes EXIF en noms humains (comme 'DateTimeOriginal')


### 2. La fonction _get_exif_date()_

- Elle récupère **la date réelle de prise de vue** depuis l’image.

<code>image = Image.open(file_path)
exif_data = image._getexif()
</code>

- **_getexif()** retourne un dictionnaire de tags EXIF
- On cherche le tag **DateTimeOriginal**, qui contient un format du style : '2023:07:18 14:32:10'

S'il existe, on le convertit en objet **datetime** : return datetime.strptime(value, "%Y:%m:%d %H:%M:%S")


### 3. La Fonction _rename_photos_by_date()_
- Parcourt tous les fichiers du dossier
- Vérifie qu’ils sont bien .jpg ou .jpeg
- Appelle get_exif_date() sur chacun

- Si une date est trouvée, construit un nouveau nom de fichier basé sur cette date
- Vérifie s’il y a un doublon de nom → ajoute un compteur (_1, _2, …)
- Renomme le fichier avec **os.rename()**

<code>base_name = date_taken.strftime("%Y-%m-%d_%H-%M-%S")</code>

- On construit un nouveau nom : <code>new_name = base_name + ".jpg"</code>

- Et si ce nom existe déjà :
<code>counter[base_name] = counter.get(base_name, 1) + 1
new_name = f"{base_name}_{counter[base_name]}.jpg"
</code>
