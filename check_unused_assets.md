# Vérification de l'utilisation des images

Le script python suivant indique la liste des images présentes dans le dossier `docs/assets` qui ne sont pas utilisées dans la documentation. Il doit être exécuté depuis la racine du dépôt.*

```python
# -*- coding: UTF-8 -*-

from os import walk
from pathlib import Path
from pprint import pprint


script_folder = Path(__file__).parent.resolve()

assets_folder = script_folder / "docs/assets"
if not assets_folder.exists() or not assets_folder.is_dir():
    exit("Unable to find specified assets_folder: {}".format(assets_folder))
else:
    pass

dict_assets_names = {}
for tup in walk(assets_folder):
    for filename in tup[2]:
        if filename.endswith(".png"):
            dict_assets_names[filename] = []
        else:
            pass
# pprint(dict_assets_names)

li_markdown_file_path = []
for tup in walk(script_folder):
    for filename in tup[2]:
        if filename.endswith(".md") or filename.endswith("mkdocs.yml") or filename.endswith("mkdocs.yaml"):
            li_markdown_file_path.append(Path(tup[0]) / filename)
        else:
            pass

for markdown_file_path in li_markdown_file_path:
    with open(markdown_file_path, "r", encoding="utf-8") as markdown_file:
        markdown_content = markdown_file.readlines()
        line_num = 1
        for line in markdown_content:
            for assets_name in dict_assets_names:
                if assets_name in line and markdown_file_path not in dict_assets_names[assets_name]:
                    dict_assets_names[assets_name].append(markdown_file_path)
                else:
                    pass
            line_num += 1

for assets_name in dict_assets_names:
    if not len(dict_assets_names[assets_name]):
        pprint(assets_name)
    else:
        pass

```