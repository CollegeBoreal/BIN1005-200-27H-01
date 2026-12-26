# 🖥️ Implémentation d'un processeur RISC-V RV32I sur le Tang Nano 20K

## 📋 Introduction

Le **Sipeed Tang Nano 20K** est une carte de développement FPGA permettant d'implémenter un processeur **RISC-V 32 bits (RV32I)** à l'aide de **Gowin EDA**.

Contrairement à un microcontrôleur possédant un processeur physique intégré, le Tang Nano 20K permet de construire un processeur à partir de la logique programmable du FPGA.

Ce type de processeur est appelé **Soft Core**.

L'implémentation comporte deux étapes principales :

1. **Configurer le FPGA** avec une microarchitecture RISC-V développée en Verilog.
2. **Charger un programme RISC-V** dans la mémoire d'instructions du processeur.

---

## 🎯 Objectifs pédagogiques

À la fin de ce laboratoire, les étudiants seront capables de :

- Comprendre la différence entre une ISA et une microarchitecture.
- Identifier les composants principaux d'un processeur RISC-V.
- Utiliser Gowin EDA pour synthétiser une architecture matérielle.
- Implémenter un processeur RISC-V sur un FPGA.
- Compiler un programme assembleur RV32I.
- Charger un programme dans la mémoire du processeur.
- Exécuter du code RISC-V sur du matériel physique.
- Comprendre les interactions entre logiciel et matériel.

---

# 1. 🧩 Choisir une microarchitecture RISC-V

Pour commencer, nous utiliserons **PicoRV32**, une implémentation compacte d'un processeur RISC-V.

PicoRV32 est particulièrement adapté aux FPGA disposant de ressources limitées.

### Caractéristiques

- Architecture RISC-V 32 bits.
- Support de l'ISA RV32I selon la configuration.
- Microarchitecture multicycle.
- Implémentation en Verilog.
- Faible consommation de ressources FPGA.
- Possibilité d'ajouter des périphériques.
- Support des accès mémoire.

> **Remarque :** PicoRV32 n'est pas un processeur classique à pipeline de cinq étages. Il utilise une microarchitecture compacte, adaptée aux systèmes embarqués.

## Projet recommandé

Un projet PicoRV32 existe spécifiquement pour le Tang Nano 20K :

**GitHub :**

https://github.com/grughuhler/picorv32_tang_nano_20k

Ce projet comprend :

- Un processeur PicoRV32.
- Une mémoire SRAM.
- Une interface UART.
- Un contrôleur de LED.
- Un temporisateur.
- Un contrôleur de réinitialisation.
- Un projet Gowin EDA.

---

# 2. 🛠️ Installer les outils nécessaires

| Logiciel | Fonction |
|---|---|
| Gowin EDA Education | Synthèse et implémentation du FPGA |
| RISC-V GNU Toolchain | Compilation des programmes RISC-V |
| Gowin Programmer | Programmation du FPGA |
| Git | Téléchargement du projet |
| Terminal série | Communication avec le processeur |
| RARS | Simulation des programmes assembleur |

## 2.1 Installer Gowin EDA

Télécharger Gowin EDA depuis le site officiel :

https://www.gowinsemi.com/en/support/download_eda

La version **Education Edition** prend en charge le FPGA du Tang Nano 20K.

Le FPGA utilisé est :

```text
GW2AR-LV18QN88C8/I7
```

Gowin EDA est disponible pour :

- Windows
- Linux
- macOS

## 2.2 Installer la chaîne de compilation RISC-V

Une chaîne de compilation GNU RISC-V est nécessaire pour transformer le code assembleur en instructions machine.

Les principaux outils sont :

```bash
riscv64-unknown-elf-as
riscv64-unknown-elf-ld
riscv64-unknown-elf-objcopy
riscv64-unknown-elf-objdump
```

Vérifier leur disponibilité :

```bash
riscv64-unknown-elf-as --version
```

> Le préfixe `riscv64` n'empêche pas la génération de programmes RV32I. L'architecture cible est sélectionnée à l'aide des options de compilation.

---

# 3. 📥 Télécharger PicoRV32

Ouvrir un terminal :

```bash
git clone https://github.com/grughuhler/picorv32_tang_nano_20k.git
```

Accéder au projet :

```bash
cd picorv32_tang_nano_20k
```

Examiner les fichiers :

```bash
ls
```

Le projet contient notamment :

| Élément | Description |
|---|---|
| `picorv32.gprj` | Projet Gowin EDA |
| `src/` | Sources Verilog |
| `c_code/` | Programmes et outils de compilation |
| `README` | Documentation du projet |

---

# 4. ⚙️ Ouvrir le projet dans Gowin EDA

## Étapes

1. Lancer **Gowin EDA**.
2. Sélectionner **File → Open Project**.
3. Ouvrir le fichier `picorv32.gprj`.
4. Vérifier le modèle du FPGA.
5. Examiner les fichiers Verilog.
6. Vérifier les contraintes matérielles.

Le modèle doit correspondre au FPGA :

```text
GW2AR-LV18QN88C8/I7
```

## Architecture matérielle

Le système comprend plusieurs composants.

| Composant | Fonction |
|---|---|
| PicoRV32 | Exécution des instructions RISC-V |
| SRAM | Stockage des instructions et des données |
| UART | Communication série |
| GPIO | Contrôle des entrées et sorties |
| Timer | Gestion du temps |
| Reset Controller | Initialisation du processeur |
| Clock | Synchronisation du système |

---

# 5. 💻 Écrire un programme RISC-V RV32I

Créer un fichier :

```text
addition.s
```

Ajouter le programme suivant :

```assembly
.section .text
.globl addition

addition:
    li t0, 10
    li t1, 20

    add a0, t0, t1

    ret
```

## Explication

| Instruction | Description |
|---|---|
| `li t0, 10` | Charger 10 dans `t0` |
| `li t1, 20` | Charger 20 dans `t1` |
| `add a0, t0, t1` | Additionner les deux valeurs |
| `ret` | Retourner à la fonction appelante |

Le résultat est :

```text
a0 = 30
```

### Correspondance des registres

| Registre ABI | Registre matériel |
|---|---|
| `t0` | `x5` |
| `t1` | `x6` |
| `a0` | `x10` |
| `ra` | `x1` |

> Ce programme est une fonction assembleur. Pour l'exécuter sur le FPGA, il doit être intégré à un programme disposant d'un point d'entrée, d'une initialisation et d'une configuration mémoire appropriés.

---

# 6. 🔧 Assembler le programme

Utiliser GNU Assembler :

```bash
riscv64-unknown-elf-as \
    -march=rv32i \
    -mabi=ilp32 \
    -o addition.o addition.s
```

Cette commande produit :

```text
addition.o
```

Le fichier contient du code objet RISC-V.

## Examiner les instructions machine

```bash
riscv64-unknown-elf-objdump \
    -d addition.o
```

Cette commande permet d'observer :

- Les adresses des instructions.
- Leur encodage machine.
- Les instructions assembleur correspondantes.

C'est particulièrement intéressant pour étudier l'ISA RV32I.

---

# 7. 🔗 Édition des liens

Le code objet doit être intégré à un programme exécutable.

Un script de liaison définit notamment :

- L'adresse de départ du programme.
- L'emplacement de la mémoire d'instructions.
- L'emplacement des données.
- Les sections du programme.

Exemple de commande :

```bash
riscv64-unknown-elf-ld \
    -m elf32lriscv \
    -T linker.ld \
    -o program.elf \
    startup.o addition.o
```

Cette commande suppose que :

- `linker.ld` correspond à la carte mémoire du processeur.
- `startup.o` fournit le code de démarrage.
- Le programme appelle correctement la fonction `addition`.

> **Important :** Il faut utiliser la configuration mémoire et les fichiers de démarrage adaptés au projet PicoRV32. Un script de liaison générique ne garantit pas le fonctionnement sur le FPGA.

---

# 8. 📦 Préparer la mémoire du processeur

Le processeur doit pouvoir accéder aux instructions machine.

Dans le projet PicoRV32 recommandé, les programmes sont intégrés à des fichiers d'initialisation de la mémoire FPGA.

Le processus général est :

1. Compiler le programme.
2. Produire les données d'initialisation mémoire.
3. Intégrer ces données au projet FPGA.
4. Synthétiser le matériel.
5. Générer le bitstream.

Consulter le fichier :

```text
c_code/README
```

Il contient les instructions spécifiques pour construire le logiciel du projet.

> Les fichiers d'initialisation mémoire dépendent de l'organisation matérielle de la SRAM. Une simple conversion ELF vers BIN ne suffit pas nécessairement.

---

# 9. 🏗️ Générer le bitstream FPGA

Une fois le logiciel compilé et la mémoire initialisée, retourner dans Gowin EDA.

## Étapes

1. Ouvrir le projet PicoRV32.
2. Vérifier les fichiers sources.
3. Exécuter **Synthesize**.
4. Exécuter **Place & Route**.
5. Vérifier les rapports de ressources.
6. Vérifier les contraintes temporelles.
7. Générer le bitstream.

Le fichier généré possède généralement l'extension :

```text
.fs
```

## Comprendre le processus

| Étape | Description |
|---|---|
| Synthesis | Conversion du Verilog en logique FPGA |
| Place | Placement des composants logiques |
| Route | Connexion des composants |
| Timing Analysis | Vérification des contraintes temporelles |
| Bitstream | Génération de la configuration FPGA |

---

# 10. 🔌 Programmer le Tang Nano 20K

Connecter le Tang Nano 20K à l'ordinateur avec un câble USB-C.

## Étapes

1. Ouvrir **Gowin Programmer**.
2. Détecter le FPGA.
3. Sélectionner le fichier `.fs`.
4. Choisir la programmation SRAM.
5. Lancer la programmation.
6. Vérifier le résultat.

Après programmation, le FPGA contient une implémentation matérielle du processeur RISC-V.

### Programmation SRAM ou Flash

| Méthode | Description |
|---|---|
| SRAM | Configuration temporaire |
| Flash | Configuration persistante |

Une configuration chargée uniquement dans la SRAM est perdue lorsque l'alimentation est coupée.

---

# 11. 📡 Communiquer avec le processeur

Le projet PicoRV32 dispose d'une interface UART.

La configuration série documentée utilise :

```text
115200 bauds
8 bits de données
Aucune parité
1 bit d'arrêt
```

## Sous macOS

Lister les interfaces série :

```bash
ls /dev/cu.*
```

Ouvrir une connexion :

```bash
screen /dev/cu.usbserial-XXXX 115200
```

Remplacer `XXXX` par le nom réel de l'interface.

Le programme chargé sur le FPGA doit implémenter les fonctions de communication souhaitées.

---

# 12. 🔄 Modifier et recharger un programme

Dans cette implémentation, le logiciel est généralement intégré à la mémoire FPGA pendant la construction du bitstream.

Pour modifier le programme :

1. Modifier le code assembleur.
2. Recompiler le programme.
3. Régénérer les fichiers d'initialisation mémoire.
4. Relancer la génération du bitstream.
5. Reprogrammer le FPGA.

Cette méthode fonctionne, mais elle est moins pratique que RARS pour les exercices fréquents.

## Amélioration possible

Pour faciliter les laboratoires, il serait intéressant d'utiliser un processeur disposant d'un **bootloader UART**.

Un tel système permettrait de :

1. Configurer le FPGA une seule fois.
2. Compiler les programmes assembleur.
3. Transférer les programmes par UART.
4. Les exécuter sans reconstruire le bitstream.

Cette fonctionnalité nécessite un bootloader et une organisation mémoire adaptés.

---

# 13. 🎓 Application pédagogique : BIN 1005

## Progression recommandée

| Laboratoire | Sujet | Outil |
|---|---|---|
| 1 | Introduction à RISC-V | RARS |
| 2 | Registres et instructions | RARS |
| 3 | Instructions machine RV32I | RARS |
| 4 | Cycle d'exécution | Ripes |
| 5 | Introduction aux FPGA | Gowin EDA |
| 6 | Implémentation de PicoRV32 | Tang Nano 20K |
| 7 | Exécution d'un programme RV32I | Tang Nano 20K |
| 8 | Entrées/sorties mémoire | Tang Nano 20K |
| 9 | Interruptions et temporisateurs | Tang Nano 20K |
| 10 | Modification de la microarchitecture | Gowin EDA |

---

# 14. ⚠️ Limites de PicoRV32

PicoRV32 est un processeur compact conçu pour les systèmes embarqués.

Il ne représente pas directement une microarchitecture moderne à pipeline de cinq étages.

Pour enseigner :

- Le pipeline.
- Les conflits de données.
- Le forwarding.
- Les conflits de contrôle.
- La prédiction de branchement.

Il peut être préférable d'utiliser une autre implémentation RISC-V.

Cependant, PicoRV32 constitue un excellent point de départ pour comprendre :

- L'ISA RV32I.
- Le décodage des instructions.
- L'ALU.
- Les registres.
- Les accès mémoire.
- Les interfaces matérielles.

---

# ✅ Conclusion

Le Tang Nano 20K permet d'implémenter un véritable processeur RISC-V RV32I dans un FPGA.

La combinaison suivante constitue un environnement pédagogique intéressant :

| Outil | Objectif |
|---|---|
| RARS | Programmer en assembleur |
| Ripes | Visualiser la microarchitecture |
| Gowin EDA | Implémenter le processeur |
| PicoRV32 | Fournir le cœur RISC-V |
| Tang Nano 20K | Exécuter les instructions sur du matériel |

Pour commencer, il est recommandé d'utiliser le projet PicoRV32 existant, puis de modifier progressivement son architecture.

---

# 📚 Références

## Documentation officielle

- [Sipeed Tang Nano 20K](https://wiki.sipeed.com/hardware/en/tang/tang-nano-20k/nano-20k.html)
- [Gowin EDA](https://www.gowinsemi.com/en/support/download_eda)
- [RISC-V International](https://riscv.org/)

## Projets GitHub

- [PicoRV32 pour Tang Nano 20K](https://github.com/grughuhler/picorv32_tang_nano_20k)
- https://github.com/YosysHQ/picorv32
- [Exemples officiels Tang Nano 20K](https://github.com/sipeed/TangNano-20K-example)

## Simulateurs

- https://github.com/TheThirdOne/rars
- https://github.com/mortbopet/Ripes
