# Lab 23 — Anti-Debug JNI Android

> Laboratoire de sécurité mobile — Détection d'environnement suspect via NDK/JNI

---

## Présentation

Ce projet est la suite directe du Lab JNI de base. Il ajoute une **couche défensive native (C++)** capable de détecter certaines situations anormales d'exécution :

- Présence d'un débogueur attaché au processus (`ptrace`)
- Chargement de bibliothèques associées à l'instrumentation dynamique (`/proc/self/maps`)

L'objectif pédagogique est de montrer comment une application Android peut déplacer ses contrôles sensibles dans une bibliothèque native, où ils sont plus difficiles à analyser qu'en bytecode Java.

---

## Objectifs pédagogiques

- Intégrer un contrôle anti-debug dans une bibliothèque native Android
- Comprendre le rôle d'un test basé sur `ptrace`
- Comprendre le principe d'une inspection de `/proc/self/maps`
- Remonter un résultat natif vers Java sous forme de booléen
- Adapter le comportement de l'interface selon l'état de sécurité détecté
- Journaliser les événements natifs dans Logcat
- Structurer proprement un module JNI défensif

---

## Architecture du projet

```
MyApplication/
├── app/
│   └── src/
│       └── main/
│           ├── cpp/
│           │   ├── CMakeLists.txt        # Configuration de build natif
│           │   └── native-lib.cpp        # Code C++ : anti-debug + JNI
│           ├── java/com/example/myapplication/
│           │   └── MainActivity.java     # Interface Java + appels JNI
│           └── res/layout/
│               └── activity_main.xml     # Layout avec 3 TextViews
└── README.md
```

---

## Flux logique

```
MainActivity (Java)
    │
    └──► isDebugDetected()          ← appel JNI
              │
              ├── isBeingTraced()            → ptrace(PTRACE_TRACEME)
              └── containsSuspiciousLibs()   → lecture /proc/self/maps
              │
              └──► boolean → Java
                        │
                        ├── true  → Affichage alerte + blocage fonctions
                        └── false → Affichage OK + fonctions actives
```

---

## Méthodes natives exposées

| Méthode Java | Signature C++ | Description |
|---|---|---|
| `isDebugDetected()` | `jboolean` | Contrôle anti-debug global |
| `helloFromJNI()` | `jstring` | Message depuis le code natif |
| `factorial(int n)` | `jint` | Calcul de factorielle en C++ |

---

## Détail des contrôles natifs

### Contrôle 1 — ptrace

```cpp
long result = ptrace(PTRACE_TRACEME, 0, 0, 0);
if (result == -1) {
    // Un débogueur est déjà attaché → suspect
    return true;
}
```

Si le processus est déjà supervisé par un débogueur, `ptrace` échoue et retourne `-1`.

### Contrôle 2 — /proc/self/maps

```cpp
FILE* maps = fopen("/proc/self/maps", "r");
// Recherche de signatures :
// "frida", "xposed", "libfrida", "gdbserver", "libgdb", "magisk"
```

Lit la carte mémoire du processus pour détecter des bibliothèques d'instrumentation connues.

---

## Comportement de l'interface

### ✅ Environnement sain (Run ▶)

```
Etat securite : OK          ← vert
Hello from C++ via JNI !
Factoriel de 10 = 3628800
```

### 🔴 Environnement suspect (Debug 🐛)

```
Etat securite : environnement suspect detecte   ← rouge
Fonction native sensible desactivee
Calcul natif bloque
```

---

## Journalisation Logcat

Filtrer avec le tag : **`ANTI_DEBUG`**

| Niveau | Message |
|---|---|
| `INFO` | `Aucun trace/debug detecte via ptrace` |
| `INFO` | `Aucune signature suspecte trouvee dans /proc/self/maps` |
| `INFO` | `Etat de securite : OK` |
| `ERROR` | `Etat suspect : trace/debug detecte` |
| `ERROR` | `Signature suspecte trouvee dans maps : ...` |
| `ERROR` | `Etat de securite : DEBUG / INSTRUMENTATION detecte` |

---

## Scénarios de validation

### Scénario 1 — Exécution normale
1. Lancer l'app avec **Run ▶** (sans débogueur)
2. Vérifier l'affichage **"Etat securite : OK"** en vert
3. Vérifier que `helloFromJNI()` et `factorial(10)` s'exécutent

### Scénario 2 — Débogage actif
1. Lancer l'app avec **Debug 🐛** depuis Android Studio
2. Vérifier l'affichage de l'alerte en rouge
3. Vérifier que les fonctions natives sont bloquées

### Scénario 3 — Comparaison Logcat
1. Ouvrir Logcat → filtre `ANTI_DEBUG`
2. Comparer les messages entre les deux scénarios
3. Observer la différence entre `INFO` et `ERROR`

---

## Prérequis

- Android Studio (version récente)
- NDK installé via SDK Manager
- CMake 3.22.1+ installé via SDK Manager
- LLDB installé via SDK Manager
- Émulateur Android API 24+ ou appareil physique

---

## Compilation

```bash
# Compiler l'APK debug
./gradlew assembleDebug

# Compiler et installer sur l'émulateur/appareil connecté
./gradlew installDebug
```

L'APK généré se trouve dans :
```
app/build/outputs/apk/debug/app-debug.apk
```

---

## Configuration CMake

```cmake
cmake_minimum_required(VERSION 3.22.1)
project("myapplication")

add_library(myapplication SHARED native-lib.cpp)

find_library(log-lib log)
target_link_libraries(myapplication ${log-lib})
```

- `add_library(...SHARED...)` → crée `libmyapplication.so`
- `find_library(log-lib log)` → récupère la bibliothèque Android log
- `target_link_libraries` → lie la bibliothèque native à `log` (pour Logcat)

---

## Limites pédagogiques

| Limite | Explication |
|---|---|
| Détection imparfaite | Aucun contrôle simple ne garantit une détection exhaustive |
| Faux positifs | Certains environnements de dev peuvent déclencher des signaux inattendus |
| Contre-mesures possibles | Un attaquant peut tenter de neutraliser ces contrôles |
| Coût de maintenance | Plus les protections sont nombreuses, plus le code devient complexe |

> Ce TP illustre une stratégie de **durcissement progressif**, pas une protection infaillible.

---

## Pistes d'amélioration (variantes)

- **Variante A** — Séparer en 3 méthodes natives distinctes
- **Variante B** — Retourner un code d'état entier (0=OK, 1=ptrace, 2=maps, 3=multiple)
- **Variante C** — Afficher quel signal précis a déclenché l'alerte
- **Variante D** — Créer une classe `NativeSecurityManager` dédiée

---

## Package & bibliothèque

| Élément | Valeur |
|---|---|
| Package Java | `com.example.myapplication` |
| Bibliothèque native | `libmyapplication.so` |
| `System.loadLibrary` | `"myapplication"` |
| Tag Logcat | `ANTI_DEBUG` |

---

*Lab 23 — Sécurité mobile Android — NDK / JNI / Anti-Debug*
