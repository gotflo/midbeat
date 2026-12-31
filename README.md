# Midbeat

[![version](https://img.shields.io/github/v/release/gotflo/midbeat?label=version&color=blue)](https://github.com/gotflo/midbeat/releases/latest)

Une application Android qui lit une ceinture Polar H10, un brassard Polar Verity Sense, ou les deux : fréquence cardiaque, variabilité de la fréquence cardiaque (HRV), électrocardiogramme (ECG), signal optique et mouvement. Sans compte, sans montre et sans connexion Internet. Le nom dit ce qu'elle mesure : ce qui se passe d'un battement à l'autre.

[English](README.en.md)

![Quatre écrans de l'application : accueil, séance, qualité du signal, acquisition pour la recherche](docs/images/affiches/affiche_fr.webp)

- [Voir la page de Midbeat](https://gotflo.github.io/midbeat/), avec le tutoriel et une vidéo
- [Télécharger la dernière version](https://github.com/gotflo/midbeat/releases/latest)

Ce dépôt contient la page Web et les versions à télécharger. Le code de l'application n'y est pas.

## Sommaire
1. Installer
2. Ce que fait l'application
3. Vérifier le fichier
4. Limites connues
5. Signaler un problème
6. Droits et marques

## 1. Installer

Il faut un téléphone Android 8 ou plus récent, 64 bits (presque tous depuis 2017). Une ceinture ou un brassard ajoute la fréquence cardiaque.

1. Sur le téléphone, ouvrir la [dernière version](https://github.com/gotflo/midbeat/releases/latest) et télécharger le fichier `.apk`.
2. L'ouvrir. Android demande d'autoriser le navigateur à installer une application : c'est normal hors de Google Play.
3. Mettre la ceinture, électrodes mouillées, ou allumer le brassard, puis toucher « Ajouter un capteur » dans l'onglet Capteurs.

Une nouvelle version s'installe par-dessus l'ancienne, sans perdre les données. L'application n'a pas accès à Internet : elle ne peut pas prévenir d'une mise à jour. Pour l'apprendre, choisir Watch, Custom, puis Releases sur la page du dépôt.

La version iPhone n'est pas offerte : elle n'a jamais été essayée sur un téléphone.

## 2. Ce que fait l'application

![Phases d'un fractionné, temps par zone et analyse d'une séance](docs/images/affiches/entrainement_fr.webp)

| Partie | Contenu |
|---|---|
| Séance | Fréquence cardiaque de chaque capteur relié, zones, objectif, tours, distance, voix, vibrations |
| Analyse | Courbe de chaque capteur, zones, parcours, allure, qualité du signal, comparaison avec une séance précédente |
| Tableau de bord | Intensité de chaque minute, HRV toutes les 2 minutes, charge accumulée |
| Laboratoire | Mesure HRV de repos, respiration contrôlée, concordance des deux capteurs, acquisition de signaux |
| Widget | HRV du jour, dernière séance, total de la semaine, prochaine séance |
| Tes données | Tout reste sur le téléphone. Import TCX, GPX et CSV, export TCX et CSV, sauvegarde, effacement complet |

## 3. Vérifier le fichier

L'empreinte SHA-256 de `midbeat-1.0.2.apk` :

```
115bdbd77f9bfc8037aa103b9a1d9fafd2dcc58f1c1cb3849e23469d686d8613
```

Sur Windows, `Get-FileHash midbeat-1.0.2.apk` doit donner la même suite, en majuscules. Sur Linux, `sha256sum midbeat-1.0.2.apk`.

## 4. Limites connues
- Ce n'est pas un appareil médical.
- Essayée sur un seul téléphone (Pixel 4 XL, Android 13).
- Pas de fond de carte : le parcours est un tracé, sans rue ni relief.
- Le dénivelé vient du GPS. C'est un ordre de grandeur.
- Concordance : le retard du brassard est mesuré une fois par séance et supposé constant, 7 à 11 s sur nos essais. Les seuils qui l'acceptent ou le refusent sont notre choix. En direct et dans le rejeu, les courbes restent telles que reçues.
- Acquisition de signaux : l'écart exact entre les horloges des deux capteurs n'a pas été mesuré. Leur dérive, 0,5 à 2,2 ms par minute sur nos essais, n'est pas corrigée. La fréquence cardiaque et les intervalles RR sont datés à leur réception : sur deux essais réels, 2,2 et 2,6 s après le battement lu sur l'ECG (médianes). Pour l'heure la plus juste d'un battement, prendre `battements_ecg.csv`.
- Les ceintures H7 et H9 et le brassard OH1 sont reconnus, mais n'ont jamais été essayés. Selon le fabricant, la H9 n'envoie ni ECG ni accélération : l'application ne les propose pas avec elle, ni avec la H7.
- La fréquence respiratoire estimée n'a pas été validée avec la H10. Sur une collecte réelle, couché, elle s'écarte de 0,4 par minute en moyenne du mouvement du torse, sur 5 fenêtres seulement et une seule personne.
- L'application ne conclut ni sur le stress, ni sur l'émotion, ni sur la somnolence. Nous avons essayé : une règle fixée d'avance sur trois jeux publics, puis jugée sur un quatrième (Stress-Predict, 34 personnes), distingue l'épreuve du repos à 0,61, quand le hasard donne 0,50. Nous demandions 0,70.
- Les hausses de FC sans mouvement ont été éprouvées sur un jeu public et par des essais automatiques. Sur une vraie séance avec nos capteurs, le calme et le repos sont reconnus, mais aucune hausse n'a encore atteint 10 bpm.
- L'application ne prévoit ni marathon, ni maladie, ni récupération : les méthodes publiées ne tiennent pas avec ces capteurs, ou n'ont pas été reproduites.
- Import CSV : il faut la date, l'heure et la FC. Une date à deux sens, comme 03/04/2026, est refusée. Essayé sur nos exports et sur des fichiers fabriqués, pas sur l'export réel d'une autre application.
- Les acquisitions ne font pas partie de la sauvegarde : il faut les exporter.
- Mode autonome : récupérer et effacer une séance gardée dans la ceinture a été vérifié sur le vrai capteur. Avec une pile à 10 %, la ceinture a refusé d'en démarrer une autre ; la cause reste à confirmer avec une pile neuve.
- La version iPhone n'a jamais tourné sur un téléphone. Les boutons de notification, les rappels et le widget sont propres à Android.

## 5. Signaler un problème

Ouvre un [ticket](https://github.com/gotflo/midbeat/issues/new), sans y mettre tes mesures : un ticket se voit en public. Pour une faille, lis d'abord la page [Sécurité](SECURITY.md).

## 6. Droits et marques

Projet personnel de gotflo, sous licence [PolyForm Noncommercial 1.0.0](LICENSE.md). Tu peux utiliser et partager l'application sans but commercial : pour toi, pour la recherche, pour l'enseignement. Pour un usage commercial, demande d'abord en ouvrant un [ticket](https://github.com/gotflo/midbeat/issues/new).

Les éléments qui suivent gardent leur propre licence.

La police Poppins est sous licence OFL (`docs/polices/OFL.txt`). Le tri des intervalles RR et un des deux détecteurs de battements sont adaptés de NeuroKit2, sous licence MIT (`licences/NeuroKit2.txt`). Le lien avec les capteurs passe par le Polar BLE SDK, sous sa propre licence (`licences/PolarBleSdk.txt`).

Sans lien avec Polar Electro. Polar, H10 et Verity Sense sont des marques de Polar Electro Oy, nommées ici pour dire avec quoi l'application fonctionne.
