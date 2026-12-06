# Safe Driving Computer Vision Radar

Radar intelligent de sécurité routière : détection des véhicules, lecture des plaques tunisiennes (chiffres + « تونس ») avec un CNN entraîné from scratch, et détection du port de la ceinture du conducteur. Sortie : vidéo annotée + journal CSV.

Mini-projet Data Science, Polytech INTL, 3e année ingénieur (2026-2027).
Binôme : [Nom 1], [Nom 2] | Encadrant : [Nom]

## Architecture

Vidéo → Frames (OpenCV) → Détection véhicule / plaque (YOLOv8) → Suivi (ByteTrack) → Recadrage + prétraitement → CNN from scratch (lecture) → Module infraction (ceinture) → Vidéo annotée + CSV

## Contenu du notebook

| Partie | Rôle |
|---|---|
| 1 | Audit et nettoyage du dataset (labels OBB, doublons, split sans fuite) |
| 2 | Détection des plaques (YOLOv8 fine-tuné) |
| 3 | Catégorie de plaque (CNN from scratch, 4 classes) |
| 4 | Lecture des plaques : segmentation + CNN caractères from scratch, CNN-CTC |
| 5 | Détection des véhicules (YOLOv8 fine-tuné) |
| 6 | Ceinture : seatbelt / no_seatbelt / Unknown (YOLOv8 + règle asymétrique) |
| 7 | Évaluation globale |
| 8 | Intégration vidéo : suivi, lecture, ceinture, vidéo annotée + CSV |

## Résultats (test, exécution Kaggle GPU T4)

| Composant | Résultat | Cible |
|---|---|---|
| Détection plaques | mAP@0.5 = 0,983 | ≥ 0,85 ✅ |
| Détection véhicules | mAP@0.5 = 0,979 | – |
| Catégorie de plaque (CNN from scratch) | accuracy 93,9 % | – |
| CNN caractères (from scratch) | accuracy 96,3 % | ≥ 95 % ✅ |
| Plaque entièrement correcte | Standard 60,9 %, Temporary 73,2 % | ≥ 80 % ❌ |
| Ceinture | mAP@0.5 = 0,908 | à justifier |
| Système global (vidéo) | 7,6 images/s | ≥ 10 ❌ |

## Données

- Plaques : dataset Kaggle `datapfe` (YOLO OBB, 4 catégories) [lien]
- Transcriptions OCR : `plate_transcriptions.csv` + `plate_transcriptions_temporary_ministerial.csv` [lien]
- Véhicules : Kaggle `vehicle-dataset-for-yolo` [lien]
- Ceinture : Roboflow « Seat Belt 2 » v5 (CC BY 4.0) [lien]

Les datasets et la vidéo brute ne sont pas publiés ici (taille et vie privée). Les plaques et les visages sont floutés dans les images diffusées.

## Lancer le projet (Kaggle)

1. Importer le notebook sur Kaggle.
2. Ajouter les datasets ci-dessus en Input, ainsi que la vidéo de test.
3. Activer GPU T4 et Internet.
4. Run All. Les sorties sont écrites dans `/kaggle/working/` (`video_output/annotated_video.mp4`, `video_output/vehicles.csv`).

## Fichiers

- `00_Safe_Driving_Radar.ipynb` : notebook complet (parties 1 à 8)
- `rapport.pdf` : rapport du projet
- `vehicles.csv` : exemple de journal produit sur la vidéo de test
- `requirements.txt` : dépendances

## Limites

- Lecture des plaques encore sous la cible de 80 % : il faudrait plus de transcriptions.
- Pas de test de nuit, et une seule vidéo de test.
- La ceinture est difficile à voir de l'extérieur : beaucoup de cas « Unknown », par prudence.

Usage pédagogique uniquement.
