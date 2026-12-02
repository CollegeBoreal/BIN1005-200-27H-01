# 🛠️ Simulateurs recommandés pour BIN 1005 – Architecture des systèmes informatiques

Ce cours couvre l’architecture des ordinateurs, les jeux d’instructions (ISA), la mémoire, les processeurs multicœurs et la programmation en langage d’assemblage. Les outils suivants permettent d’illustrer concrètement ces concepts.

## 1. RARS (RISC-V Assembler and Runtime Simulator) ⭐⭐⭐⭐⭐

**Usage principal :** Programmation en assembleur RISC-V.

### Avantages

- Conçu pour l'enseignement.
- Interface graphique simple.
- Exécution pas à pas.
- Visualisation des registres et de la mémoire.
- Gestion des points d'arrêt.
- Compatible Windows, Linux et macOS.

### Concepts enseignés

- Architecture RISC-V
- Registres
- Instructions arithmétiques
- Instructions de branchement
- Boucles
- Fonctions
- Gestion de la pile (stack)
- Appels système

### Exemple

```assembly
addi x5, x0, 10
addi x6, x0, 20
add  x7, x5, x6
```

**Recommandation :** Outil principal pour les laboratoires de programmation assembleur.

---

## 2. Ripes ⭐⭐⭐⭐⭐

**Usage principal :** Visualisation de l'architecture interne d'un processeur RISC-V.

### Avantages

- Interface moderne.
- Visualisation complète du chemin de données.
- Support des processeurs :
  - Single-Cycle
  - Multi-Cycle
  - Pipeline
- Visualisation des risques (hazards).
- Visualisation du forwarding.
- Visualisation des caches.

### Concepts enseignés

- Cycle Fetch-Decode-Execute
- Datapath
- Pipeline
- Conflits de données
- Conflits de contrôle
- Mémoire cache
- Performance des processeurs

### Exemple

```text
IF → ID → EX → MEM → WB
```

Les étudiants peuvent suivre le déplacement d'une instruction à travers chaque étape du pipeline.

**Recommandation :** Outil idéal pour les concepts d'architecture moderne.

---

## 3. Venus ⭐⭐⭐⭐

**Site Web :**

https://venus.cs61c.org

### Avantages

- Aucun logiciel à installer.
- Fonctionne dans un navigateur web.
- Très simple à utiliser.
- Basé sur l'architecture RISC-V.

### Concepts enseignés

- Assembleur RISC-V
- Débogage
- Registres
- Gestion de la mémoire

### Recommandation

Excellent pour les démonstrations rapides en classe ou les laboratoires à distance.

---

## 4. Logisim Evolution ⭐⭐⭐⭐

**Usage principal :** Conception de circuits numériques.

### Avantages

- Création de circuits à partir de portes logiques.
- Construction d'un processeur simplifié.
- Visualisation des signaux.

### Concepts enseignés

- Portes logiques
- Additionneurs
- Multiplexeurs
- Registres
- ALU
- Mémoire
- Datapath

### Exemple de projet

```text
CPU
├── ALU
├── Registres
├── Contrôle
└── Mémoire
```

**Recommandation :** Excellent complément pour comprendre le matériel sous-jacent.

---

## 5. Digital ⭐⭐⭐⭐

**Usage principal :** Alternative moderne à Logisim.

### Avantages

- Plus rapide que Logisim.
- Interface plus moderne.
- Support des projets de plus grande taille.

### Concepts enseignés

- Architecture matérielle
- Machines à états finis (FSM)
- Contrôle de processeur
- Conception de circuits complexes

---

## 6. CPUlator ⭐⭐⭐⭐

**Site Web :**

https://cpulator.01xz.net

### Avantages

- Fonctionne dans un navigateur.
- Supporte plusieurs architectures :
  - RISC-V
  - ARM
  - MIPS
  - Nios II

### Concepts enseignés

- Comparaison des ISA
- Assembleur
- Débogage

### Utilisation pédagogique

Comparer :

```text
RISC-V
vs
ARM
vs
MIPS
```

---

## 7. QEMU ⭐⭐⭐

**Usage principal :** Émulation de systèmes RISC-V réels.

### Avantages

- Utilisé dans l'industrie.
- Permet d'exécuter Linux sur RISC-V.
- Émule des systèmes complets.

### Concepts enseignés

- Systèmes d'exploitation
- Bootloaders
- Virtualisation
- Matériel réel

### Recommandation

Réservé aux étudiants avancés.

---

# 📅 Progression suggérée pour le cours

| Semaines | Sujet | Outil |
|-----------|---------|---------|
| 1-2 | Introduction à l’ISA RISC-V | RARS |
| 3-4 | Programmation assembleur | RARS |
| 5 | Fonctions et pile | RARS |
| 6 | Datapath | Logisim Evolution |
| 7 | Contrôle et microarchitecture | Logisim Evolution |
| 8 | Projet matériel | Digital |
| 9 | Pipeline | Ripes |
| 10 | Hazards et forwarding | Ripes |
| 11 | Mémoire cache | Ripes |
| 12 | Comparaison des ISA | CPUlator |
| 13 | Systèmes RISC-V complets | QEMU |

# ✅ Recommandation finale

Si seulement trois outils doivent être utilisés dans BIN 1005 :

1. **RARS** → Programmation assembleur RISC-V.
2. **Ripes** → Architecture, pipeline et cache.
3. **Logisim Evolution** → Conception matérielle et datapath.

Cette combinaison couvre pratiquement tous les objectifs d'un premier cours universitaire en architecture des systèmes informatiques.
