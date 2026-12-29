![Motion Lab · WebGL, Blender et Remotion](images/motion.webp)

# Motion Lab

Six outils de production vidéo. Le choix du moteur dépend du type de scène et de ce qu’on veut contrôler par script.

## 3D Dark Explainer

![Sept scènes verticales produites avec le moteur 3D Dark Explainer](images/planche.jpg)

[Voir le montage de cinq rendus fixes (MP4, 10 s)](https://github.com/noan-hbt/motion-lab/raw/refs/heads/main/rendus.mp4)

Un fichier JSON décrit la succession des plans, la voix et les sous-titres. Deux styles partagent ce format. Le premier anime des objets en volume sur fond sombre. Le second met en scène des personnages dans des décors éclairés par des sources ponctuelles.

**Chaîne de rendu** · JSON → scènes WebGL → montage et son avec FFmpeg.

## Autres moteurs

| Projet | Entrée | Résultat |
| --- | --- | --- |
| **Pénombre** | Scénario YAML | Séquences narratives en 3D avec cadrage et éclairage dans Blender |
| **All Around the World** | Suite de destinations | Trajet animé sur un globe 3D et fiches d’étape avec Remotion |
| **Pixel Slice Studio** | Image fixe | Découpe progressive d’une plaque en relief au format vertical |
| **TikTok Live ASMR** | Messages et événements du direct | Réactions d’un personnage 3D en temps réel |
| **Essais vidéo rétro** | Script et médias | Montage MP4 avec effet d’écran cathodique |

## Quel moteur choisir ?

Pour expliquer un mécanisme par une suite d’objets, j’utilise **3D Dark Explainer**. Pour une séquence qui dépend du placement des personnages, de la caméra et de la lumière, je passe par **Pénombre**. Pour synchroniser un trajet avec des étapes précises, **Remotion** me permet de régler les transitions à l’image près.

Ce dépôt présente les rendus et les méthodes de production. Les sources des moteurs restent privées.

[Retour au profil](https://github.com/noan-hbt)
