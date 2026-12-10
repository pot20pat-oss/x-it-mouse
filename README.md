# X-IT Mouse

**Français** · [English](README.en.md) · [Español](README.es.md) · [Deutsch](README.de.md)

**Remappage de souris portable et gratuit pour Windows — par souris physique, aucun compte, aucune télémétrie, ~4 Mo.**

X-IT Mouse distingue vos souris : chaque souris *physique* (par Raw Input) a son propre remappage de boutons, ses propres profils par application, un anneau d'actions, des gestes, une couche HyperShift et un éditeur de macros complet (touche simple, combinaison, enfoncer, maintenir — durée fixe ou *jusqu'à ce que vous relâchiez le bouton* —, relâcher, clic, délai, texte, répétition/auto-fire). Aucun installeur, aucune inscription, aucun nuage : dézippez, lancez, supprimez le dossier pour désinstaller.

![Écran Boutons — G502 X Plus](images/boutons-g502.png)
![Éditeur de macros](images/editeur-macros.png)

---

## Pourquoi celui-ci ?

- **4 Mo**, portable : un exe, aucun installeur, aucun service.
- **Aucun compte, aucune télémétrie, aucune connexion réseau.** La configuration est un fichier local, chez vous.
- **Profils par application ET par souris**, bascule automatique selon le programme actif.
- **Macros poussées** : touche simple, combinaison, enfoncer, maintenir (durée fixe ou jusqu'à ce que vous relâchiez le bouton), relâcher, clic, délai, texte tapé, vibration haptique ; répétition (une fois, N fois, pendant la tenue, bascule) et bouton Tester.
- **Anneau d'actions** (avec dossiers et programmes), **gestes** en 5 directions, **couche HyperShift**.
- Interface sombre en français, photo cliquable de la souris : on clique un nom, la touche s'allume ; on clique la touche, le nom se sélectionne.

## Téléchargement

Voir les **Releases** : dézippez `X-IT-Mouse-1.02.zip`, lancez `IxItMouse.exe`. Le LISEZ-MOI inclus dans l'archive dit tout, y compris les avertissements ci-dessous.

## Exigences et limites connues (honnêtes)

- **Windows 10/11 64 bits** seulement.
- Remappage de base : toute souris. **Détournement complet** des boutons spéciaux (Retour, Avance, Gestes, anneau) : souris Logitech compatible **HID++** sur récepteur Bolt ou Lightspeed. Développé et testé sur **MX Master 4** et **G502 X Plus** ; d'autres modèles HID++ peuvent fonctionner sans garantie.
- Manette virtuelle : pilote **ViGEmBus** requis (séparé).
- L'exe **n'est pas signé** : SmartScreen avertira au premier lancement (« Informations complémentaires » → « Exécuter quand même »). Les outils à crochets clavier/souris attirent parfois l'attention des antivirus — c'est le mécanisme normal du remappage.
- Certains jeux interdisent macros et auto-fire : à vos risques en compétitif.
- Consommation mémoire mesurée sur la machine de l'auteur : environ 180 Mo en service.

## Feuille de route (courte)

- Prouver d'autres modèles HID++ au fil des retours.
- Traduction anglaise de l'interface (l'outil est français d'abord).
- Correctifs au fil des bogues rapportés.

## Bogues et idées

Ouvrez une **issue** sur ce dépôt : modèle de souris, récepteur, version de Windows, et ce que vous attendiez contre ce qui s'est passé.

## Licence

Logiciel **gratuit**. L'archive peut être redistribuée **intacte** (sans modification). Fourni **sans aucune garantie**, tel quel. Le code source n'est pas publié.

*X-IT Mouse n'est pas un produit Logitech et n'y est pas affilié.*
