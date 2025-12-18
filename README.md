![WhatsApp Image 2025-12-08 at 10 17 25](https://github.com/user-attachments/assets/cf28c1aa-d265-4fc5-be48-70a85f419e9f)


# 🎓 Student Behavior Detection System (YOLOv8)

[![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)](https://www.python.org/)
[![YOLOv8](https://img.shields.io/badge/Model-YOLOv8-success.svg)](https://github.com/ultralytics/ultralytics)
[![Gradio](https://img.shields.io/badge/UI-Gradio-orange.svg)](https://gradio.app/)

Ce projet présente un système complet de vision par ordinateur conçu pour détecter et classifier les comportements des étudiants en salle de classe. L'objectif est de fournir des outils d'analyse de l'engagement pédagogique en utilisant l'état de l'art de la détection d'objets.

---

## 🌟 Points Forts

* **Pipeline de Données Intelligent** : Gestion automatique du format YOLO, nettoyage des labels et structuration des dossiers.
* **Équilibrage de Dataset (Data Augmentation)** : Utilisation d'**Albumentations** pour compenser le manque de données sur certaines classes (ex: téléphone, sommeil) via des transformations géométriques et photométriques.
* **Multi-Mode Inférence** : Support des images fixes, des fichiers vidéo et du streaming webcam en direct.
* **Statistiques Live** : Dashboard intégré à l'interface pour suivre le décompte des comportements en temps réel.

## 📊 Classes Détectées

Le modèle est entraîné pour reconnaître les comportements suivants :
1.  **Concentrating** : Étudiant attentif au cours.
2.  **Distracted** : Inattention, discussion ou regard fuyant.
3.  **Hand Raised** : Participation active (levée de main).
4.  **Phone** : Usage du téléphone portable.
5.  **Sleeping** : Étudiant endormi.



## 🖥️ Interface Utilisateur (Gradio)

Le projet intègre une interface graphique web développée avec **Gradio**, rendant le modèle accessible sans aucune compétence en programmation.

### Modules d'Inférence
* **📷 Détection sur Image** : Analyse instantanée avec affichage des cadres de détection colorés.
* **🎥 Analyse Vidéo** : Traitement de séquences complètes pour observer l'évolution du comportement.
* **🌐 Mode Webcam Live** : Streaming continu avec analyse frame par frame et affichage des statistiques.



## 🛠️ Installation

### 1. Cloner le projet
```bash
git clone [https://github.com/cherif808/student-behavior-yolo.git](https://github.com/cherif808/student-behavior-yolo.git)
cd student-behavior-yolo
