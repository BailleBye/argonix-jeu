# Argonix

**Serious game de sensibilisation à la cybersécurité**, développé avec Unity 6 et C#.

Le joueur incarne un analyste qui traite des situations tirées de la vie réelle : un e-mail douteux, une base de mots de passe qui a fuité, une alerte de sécurité à trier. Chaque mission se déroule en trois temps (**briefing**, **analyse**, **débriefing**) et chaque erreur est expliquée : le jeu cherche à faire comprendre, pas seulement à noter.

> Projet *v1* né d'un cours du Bachelor en systèmes d'information (Université de Genève, 2026), poursuivi depuis comme projet personnel. Et amélioré *v2* lors d'un cours de GSEM (Université de Genève, 2026).
> **Statut :** en développement. Une version jouable dans le navigateur (WebGL, itch.io) est en préparation.

---

## Aperçu

| Phishing : analyser un message | Phishing : le débriefing |
|---|---|
| ![Analyse d'un e-mail de phishing](docs/images/phishing_email.png) | ![Débriefing Phishing](docs/images/phishing_debrief.png) |
| **Mots de passe : classer par palier** | **Mots de passe : QCM** |
| ![Classement de mots de passe](docs/images/mdp_classement.png) | ![Question à choix multiple](docs/images/mdp_qcm.png) |
| **Mots de passe : rainbow table (niveau 6)** | **Débriefing compte par compte** |
| ![Rainbow table](docs/images/mdp_rainbow.png) | ![Débriefing de la rainbow table](docs/images/mdp_rainbow_debrief.png) |

![Armoire à trophées](docs/images/trophees.png)

---

## Les thèmes

### Phishing (terminé)
6 niveaux, 3 scénarios par niveau. Le joueur lit un message (e-mail, SMS, message Instagram ou notification), clique sur les éléments suspects, puis décide : **Légitime**, **Phishing** ou **Signaler**.
- Progression par compétence : signaux évidents, expéditeur et lien, le doute (messages légitimes), typosquatting, liens cachés (survoler un lien révèle sa vraie destination), puis des cas où ni « légitime » ni « phishing » n'est la bonne réponse.
- La troisième étoile demande de décider vite : le chrono simule la pression d'une vraie situation.

### Mots de passe (terminé, en test)
6 niveaux, 3 scénarios par niveau.
- **Niveaux 1-2, classement** : ranger 8 mots de passe du moins sûr au plus recommandé selon une échelle à 5 paliers (connu ou personnel, court, long mais prévisible, long et aléatoire, phrase de passe aléatoire). Deux mots de passe du même palier sont interchangeables.
- **Niveaux 3-5, QCM** : stockage des mots de passe (hachage, sel, Argon2id), réaction après une fuite, attaques (rainbow tables, credential stuffing, password spraying).
- **Niveau 6, rainbow table** : retrouver les mots de passe d'une base volée à l'aide d'une table précalculée. Le niveau est **généré à chaque partie** à partir d'une banque de **vrais hashes MD5** : comptes salés, hashes en double, leurres qui commencent comme le bon hash.

### Gestion d'incident (refonte en cours)
5 niveaux : triage d'alertes, ordre des actions de réponse à incident, analyse d'un message, double QCM, association vulnérabilité / mesure corrective.

---

## Mécaniques communes
- **Débriefing personnalisé** (Phishing et Mots de passe ; Gestion d'incident en cours) : chaque élément (indice, option, mot de passe, compte) est commenté selon ce que le joueur a fait, puis une leçon générale conclut la mission.
- **Étoiles et trophées** : jusqu'à 3 étoiles par niveau ; trophées Bois, Argent, Or et Platine par thème, plus un trophée « Run Parfaite ».
- **Difficulté adaptative** : le chrono s'ajuste aux résultats du joueur, et des indices sont proposés après des échecs répétés (les utiliser coûte une étoile).
- **Hub** : un bureau en 3D qui sert de menu (un ordinateur par thème, armoire à trophées) et une boutique d'objets décoratifs achetés avec les gains des missions.
- **Variété** (Phishing et Mots de passe) : 3 scénarios par niveau, tirés au hasard sans répéter deux fois de suite le même.

---

## Aspects techniques
- **Unity 6** (6000.4.5f1), C#, **URP**, **New Input System**, TextMesh Pro.
- **Interfaces des missions générées par code** : des builders Editor (`Assets/Editor/*Builder.cs`) construisent l'UI de chaque scène, ce qui garde les écrans cohérents et reproductibles.
- **Contenu en données** : chaque thème a son pool de scénarios (`PhishingPool`, `MdpPool`, `GiPool`) ; les règles communes (nombre de niveaux, paliers de trophées, barème) sont centralisées dans `GameRules`.
- **Tests automatisés** : une quarantaine de tests EditMode (Unity Test Framework) vérifient la cohérence de tout le contenu avant chaque publication : éléments cliquables présents dans le texte, répartition des bonnes réponses, paliers de trophées, caractères affichables par la police, objets requis dans chaque scène. Pour la rainbow table, chaque hash est recalculé et 900 tirages du générateur sont contrôlés.
- **Git LFS** pour les modèles 3D (`*.fbx`).

### Structure
```
Assets/
  Scripts/           logique de jeu (Phishing/, MotDePasse/, GestionIncident/, Hub, sauvegarde...)
  Editor/            builders d'interface des scènes
  Tests/Editor/      tests EditMode
  Scenes/            MainMenu, Hub, Mission_*, Shop, Trophees
Tools/               scripts hors Unity (génération de la banque de hashes MD5)
docs/images/         captures d'écran du README
```

---

## Lancer le projet
1. Installer [Git LFS](https://git-lfs.com), puis cloner le dépôt (`git lfs install` avant le clone).
2. Ouvrir le dossier avec **Unity 6000.4.5f1** (via Unity Hub).
3. Ouvrir la scène `Assets/Scenes/MainMenu.unity` et lancer le mode Play.

**Tests** : `Window > General > Test Runner`, onglet **EditMode**, puis **Run All**.

---

## Feuille de route
- **Version 1 : l'introduction**
  - [x] Phishing : 6 niveaux × 3 scénarios
  - [x] Mots de passe : 6 niveaux × 3 scénarios, rainbow table générée
  - [ ] Gestion d'incident : refonte (3 scénarios par niveau, niveau 6, débriefing personnalisé)
  - [ ] Passe d'éclairage du Hub, allègement des modèles 3D
  - [ ] Build WebGL et publication sur itch.io
- **Version 2 : le mode scénario**
  - [ ] Le joueur compose sa propre situation (profil, lieu) et affronte un scénario qui mélange les thèmes débloqués, avec une difficulté fondée sur ses trophées
  - [ ] Exploration en point-and-click (maison, bureau) : chercher, fouiller, repérer les failles

---

## Auteur
- **Sébastien**
