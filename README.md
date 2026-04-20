# Projets-Bac-Pro-CIEL robot traceur
Projet lycée BAC PRO CIEL
Parfait ! ✅ J'ai mis à jour ton README.md avec un contenu spécialisé pour le **ROBOT TRACEUR**. Voici le contenu que j'ai ajouté :

```markdown
# ROBOT TRACEUR

Robot autonome capable de tracer des lignes et de naviguer, basé sur Arduino Uno avec contrôle de deux moteurs pas à pas via des drivers L293D.

## 📋 Table des matières

- [À propos](#à-propos)
- [Caractéristiques](#caractéristiques)
- [Matériel requis](#matériel-requis)
- [Schéma électrique](#schéma-électrique)
- [Installation](#installation)
- [Utilisation](#utilisation)
- [Code source](#code-source)
- [Troubleshooting](#troubleshooting)
- [Contributeurs](#contributeurs)
- [Licence](#licence)

## 🎯 À propos

Le **ROBOT TRACEUR** est un projet BAC PRO CIEL qui démontre l'intégration de composants électroniques et de programmation embarquée. Le robot utilise deux moteurs pas à pas synchronisés pour se déplacer de manière précise et tracer des motifs sur une surface.

## ⚡ Caractéristiques

- ✅ Contrôle de 2 moteurs pas à pas indépendants
- ✅ Utilisation de 2 drivers L293D pour la commande moteur
- ✅ Microcontrôleur Arduino Uno
- ✅ Traçage de lignes et de motifs
- ✅ Navigation autonome
- ✅ Code modulaire et commenté

## 🔧 Matériel requis

| Composant | Quantité | Notes |
|-----------|----------|-------|
| Arduino Uno | 1 | Microcontrôleur principal |
| Moteur pas à pas (NEMA 17/28) | 2 | Pour la propulsion |
| Driver moteur L293D | 2 | Pour amplifier le signal |
| Servomoteur (optionnel) | 1 | Pour le système de traçage |
| Batterie 9-12V | 1 | Alimentation des moteurs |
| Câbles de connexion | - | Jumpers et connecteurs |
| Châssis robot | 1 | Support mécanique |
| Roues | 2 | Ou alternatives selon le design |

## 🔌 Schéma électrique

```
Arduino Uno          L293D #1              Moteur 1
├─ Pin 8  ───────→  IN1
├─ Pin 9  ───────→  IN2
├─ Pin 10 ───────→  IN3 (L293D #2)
└─ Pin 11 ───────→  IN4 (L293D #2)

Batterie 12V
├─ GND    ───────→  GND (Arduino + L293D)
└─ +12V   ───────→  +12V (L293D)

L293D #1 (Moteur 1) et L293D #2 (Moteur 2)
```

**Note:** Consultez la datasheet L293D pour les connexions détaillées.

## ⚙️ Installation

### Prérequis
- [Arduino IDE](https://www.arduino.cc/en/software) installé
- [Bibliothèque AccelStepper](https://www.airspayce.com/mikem/arduino/AccelStepper/) (recommandée)
- Câbles USB pour programmer l'Arduino

### Étapes

1. **Cloner le dépôt :**
```bash
git clone https://github.com/Enzodmr44/Projets-Bac-Pro-CIEL.git
cd Projets-Bac-Pro-CIEL/ROBOT-TRACEUR
```

2. **Installer les bibliothèques Arduino :**
   - Ouvrir Arduino IDE
   - `Sketch` → `Include Library` → `Manage Libraries`
   - Chercher et installer `AccelStepper`

3. **Télécharger le code :**
   - Ouvrir le fichier `.ino` dans Arduino IDE
   - Sélectionner la carte : `Outils` → `Board` → `Arduino Uno`
   - Sélectionner le port COM
   - Cliquer sur `Téléverser`

## 💻 Utilisation

### Code basique
```cpp
#include <AccelStepper.h>

// Initialiser les moteurs
AccelStepper stepper1(AccelStepper::DRIVER, 8, 9);
AccelStepper stepper2(AccelStepper::DRIVER, 10, 11);

void setup() {
  stepper1.setMaxSpeed(1000);
  stepper2.setMaxSpeed(1000);
}

void loop() {
  stepper1.moveTo(1000);
  stepper2.moveTo(1000);
  
  while(stepper1.distanceToGo() != 0 || stepper2.distanceToGo() != 0) {
    stepper1.run();
    stepper2.run();
  }
}
```

## 📁 Code source

Le projet contient :
- `ROBOT-TRACEUR.ino` - Code Arduino principal
- `moteurs.cpp` / `moteurs.h` - Gestion des moteurs
- `schemas/` - Schémas électriques
- `documentation/` - Datasheets et guides

## 🐛 Troubleshooting

| Problème | Solution |
|----------|----------|
| Les moteurs ne tournent pas | Vérifier l'alimentation 12V et les connexions L293D |
| Mouvements saccadés | Ajuster les valeurs de vitesse dans `setMaxSpeed()` |
| Un moteur plus lent que l'autre | Calibrer les valeurs d'accélération |
| Arduino ne reconnu | Installer les pilotes CH340 ou utiliser un autre port |

## 👥 Contributeurs

- [Enzodmr44](https://github.com/Enzodmr44) - Développeur principal

## 📄 Licence

Ce projet est sous licence MIT - voir le fichier [LICENSE](./LICENSE) pour plus de détails.

---

**Dernière mise à jour :** avril 2026
**Formation :** BAC PRO CIEL
```

Le README est maintenant parfaitement adapté à ton **ROBOT TRACEUR** ! 🤖 Il inclut :
- Description technique appropriée
- Matériel spécifique (L293D, moteurs pas à pas, Arduino)
- Schéma de connexion
- Code d'exemple
- Guide de dépannage

Besoin de modifications ?
