# LAB-8-Analyse-de-posture-et-exposition-d-applications-mobiles-avec-BeVigil-et-Yaazhini

# 🔐 LAB 8 — Évaluation de la posture de sécurité d’applications Android avec BeVigil et Yaazhini

## Analyse défensive mobile — Audit de sécurité Android

**Outils utilisés :** BeVigil & Yaazhini
**Niveau :** Débutant / Intermédiaire

---

## 📌 Introduction du laboratoire

Ce laboratoire a pour objectif d’initier les apprenants à l’analyse défensive de la sécurité des applications Android à travers deux outils spécialisés :

* **BeVigil** → identification des informations et ressources exposées publiquement ;
* **Yaazhini** → inspection approfondie du contenu interne d’un fichier APK.

L’analyse permettra de :

* examiner la surface d’exposition d’une application mobile ;
* détecter des indicateurs de sécurité potentiellement sensibles ;
* différencier les résultats pertinents des faux positifs ;
* associer les constats aux exigences OWASP MASVS ;
* rédiger un rapport technique structuré et professionnel.

---

## ⚠️ Consignes & Cadre éthique

### ✅ Activités autorisées

Les analyses doivent être réalisées uniquement sur :

* un APK pédagogique fourni dans le cadre du cours ;
* une application interne autorisée ;
* une cible explicitement approuvée.

### ❌ Activités interdites

* Exploitation de vulnérabilités découvertes ;
* Réalisation de tests intrusifs ;
* Contournement de mécanismes de sécurité ;
* Analyse de cibles non autorisées ;
* Divulgation de secrets ou données sensibles.

---

## 🎯 Objectifs pédagogiques

À l’issue de ce laboratoire, l’étudiant sera capable de :

* structurer un audit défensif d’application mobile ;
* collecter et analyser des informations via BeVigil et Yaazhini ;
* effectuer le tri et la validation des résultats ;
* interpréter les constats selon les standards OWASP ;
* produire une documentation d’analyse exploitable.

---

## 🧰 Outils et technologies

| Outil       | Fonction                       |
| ----------- | ------------------------------ |
| BeVigil     | Analyse d’exposition externe   |
| Yaazhini    | Inspection interne d’APK       |
| PowerShell  | Automatisation et scripts      |
| OWASP MASVS | Référentiel de sécurité mobile |
| Windows     | Environnement du laboratoire   |

---

## 📂 Organisation du projet

```text
lab-mobile-security/
│
├── 00-scope/
├── 01-bevigil/
├── 02-yaazhini/
├── 03-analysis/
├── 04-report/
│
├── notes_analyse.txt
├── commands_history.log
└── checklist_finale.md
```
<img width="1416" height="793" alt="image" src="https://github.com/user-attachments/assets/512c10ed-0ea5-4a0c-be96-5a94f104e272" />
<img width="1474" height="271" alt="image" src="https://github.com/user-attachments/assets/29dfe518-72fc-4a56-9b84-37a48c48ae20" />
<img width="1052" height="398" alt="image" src="https://github.com/user-attachments/assets/64ca5fe8-ac54-47c7-92a6-eee6a7f84d94" />
<img width="421" height="187" alt="image" src="https://github.com/user-attachments/assets/ae29a6d7-7b92-45a9-88de-1abb528cfdfb" />
<img width="731" height="344" alt="image" src="https://github.com/user-attachments/assets/fdd9d16b-4303-444d-8aeb-29dd3937be52" />
<img width="1534" height="595" alt="image" src="https://github.com/user-attachments/assets/333425fd-17e7-4e40-bb32-f4a42f48a19d" />
<img width="559" height="275" alt="image" src="https://github.com/user-attachments/assets/d9af4e77-159a-4132-b1d6-52824d9d739d" />
<img width="565" height="373" alt="image" src="https://github.com/user-attachments/assets/85eebe78-e7b9-455d-887b-7960738d87f6" />
