# TP – Injection de dépendances avec Spring

## 🎯 Objectif du TP
Ce travail pratique a pour objectif de comprendre et de mettre en œuvre le principe **d’injection de dépendances** (Inversion of Control – IoC) en Java.  
L’idée est d’apprendre à construire une application **souple**, **modulaire** et **facile à maintenir** en séparant les différentes couches logiques : **DAO**, **Métier** et **Présentation**.

Au cours du TP, on explore plusieurs approches :
- Le **couplage fort** et le **couplage faible**
- L’**instanciation statique**
- L’**instanciation dynamique** avec `Class.forName()`
- L’utilisation du **framework Spring**, d’abord avec la configuration **XML**, puis avec les **annotations**

---

## Structure du projet
dependency-injection-spring/
│
├── src/
│ ├── main/
│ │ ├── java/
│ │ │ ├── org/example/dao/
│ │ │ │ └── IDao.java, DaoImpl.java
│ │ │ ├── org/example/metier/
│ │ │ │ └── IMetier.java, MetierImpl.java
│ │ │ └── org/example/presentation/
│ │ │ ├── PresentationStatic.java
│ │ │ ├── PresentationDynamic.java
│ │ │ ├── PresentationSpringXML.java
│ │ │ └── PresentationSpringAnnotation.java
│ │ └── resources/
│ │ └── applicationContext.xml
│ └── test/
│
└── pom.xml

Chaque dossier correspond à une **couche bien définie** de l’application :
- **DAO (Data Access Object)** : responsable de la récupération ou de la simulation des données.  
- **Métier (Service)** : contient la logique de traitement.  
- **Présentation** : assure l’exécution et l’affichage des résultats selon le type d’injection utilisé.

---

## Étapes du TP

### 1. Injection par instanciation statique
Dans cette première version, les objets sont créés directement dans le code.  
C’est la méthode la plus simple, mais aussi la plus rigide car elle crée un **fort couplage** entre les classes.

**Classe concernée :** `PresentationStatic.java`

*(ici va la capture d’écran de cette exécution)*

---

### 2. Injection par instanciation dynamique
Ici, les instances sont créées à partir des noms de classes lus depuis un fichier de configuration.  
Cette approche permet d’éviter de modifier le code en cas de changement d’implémentation : il suffit de mettre à jour le fichier de configuration.

**Classe concernée :** `PresentationDynamic.java`

*(ici va la capture d’écran de cette exécution)*

---

### 3. Injection avec Spring (fichier XML)
Dans cette partie, on confie entièrement la création et la gestion des objets au **conteneur Spring**, grâce au fichier `applicationContext.xml`.  
C’est ici qu’on découvre la **vraie inversion de contrôle (IoC)**.

**Classe concernée :** `PresentationSpringXML.java`

*(ici va la capture d’écran de cette exécution)*

---

### 4. Injection avec Spring (Annotations)
Enfin, l’injection est réalisée à l’aide des **annotations Spring** (`@Component`, `@Autowired`, etc.).  
C’est la méthode la plus moderne, la plus claire et la plus utilisée dans les projets professionnels actuels.

**Classe concernée :** `PresentationSpringAnnotation.java`

*(ici va la capture d’écran de cette exécution)*

---

##  Ce qu’on apprend grâce à ce TP
- Comment découpler proprement les différentes couches d’une application Java.  
- Comment appliquer le principe d’**Inversion de Contrôle (IoC)** pour déléguer la création des objets.  
- L’importance du framework **Spring** dans la gestion des dépendances.  
- Comment rendre un code plus modulaire, testable et évolutif.

---

##  Résultats attendus
À chaque étape, le programme affiche le **résultat du calcul métier** en fonction de la valeur retournée par la couche DAO.  
Ce résultat varie selon le type d’injection implémenté.

*(ici va la capture d’écran des résultats finaux)*

---

##  Conclusion
Ce TP illustre parfaitement la transition entre un code **fortement couplé** et une architecture **souple et maintenable** grâce à Spring.  
L’injection de dépendances facilite la réutilisation du code, la maintenance, et rend le développement plus professionnel.

---
<img width="425" height="285" alt="image" src="https://github.com/user-attachments/assets/68582179-212b-4849-b334-b29040daa7a6" />
<img width="496" height="345" alt="image" src="https://github.com/user-attachments/assets/c3e74ddb-cb5f-4c7c-9b3e-f574e8af5be9" />
<img width="511" height="331" alt="image" src="https://github.com/user-attachments/assets/c50c4982-ec6c-4fdb-be4c-e21ebbcb078f" />






