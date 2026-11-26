# SGE — Academic Management System

![Java](https://img.shields.io/badge/Java-21%2B-ED8B00?logo=openjdk&logoColor=white)
![GUI](https://img.shields.io/badge/GUI-Swing%20%2F%20AWT-1769AA)
![Focus](https://img.shields.io/badge/Focus-Data%20Structures-3776AB)
![Project](https://img.shields.io/badge/Project-Collaborative%20Academic-64748B)

A Java desktop application for managing students, academic subjects and enrolments. Known within the application as **Sistema de Gestão Académica (SGA)**, SGE brings together object-oriented programming, custom data structures and a graphical user interface in a practical academic management scenario.

The project demonstrates how hash tables and balanced search trees can support real application workflows without relying on a database or external frameworks.

---

## Interface Previews

The following design previews are included in the original repository. The application interface is in Portuguese.

![Academic management interface design preview](Academic%20Management%20System%20UI%20Collage.png)

![Academic queries dashboard mockup](SGA%20Consultas%20Dashboard%20Mockup.png)

---

## Features

| Module | Capabilities |
| --- | --- |
| Dashboard | Academic indicators and quick navigation to the main modules. |
| Students | Register, edit, search, list and remove student records. |
| Subjects | Register, edit, search, list and remove academic subjects. |
| Enrolments | Enrol students in subjects, cancel or reactivate enrolments, and filter by status. |
| Academic Queries | View subjects associated with a student, students associated with a subject, and search by code. |
| Validation | Reject duplicate identifiers and duplicate active enrolments, require existing students and subjects, and prevent removal when active enrolments exist. |

---

## Technical Architecture

The application separates domain models, data structures and graphical components.

The `Main` class launches the welcome window on the Swing event dispatch thread. The main window shares the same data structure instances across the different panels and uses `CardLayout` for navigation.

```mermaid
flowchart TD
    A[Main] --> B[Welcome window]
    B --> C[Main window / CardLayout]
    C --> D[Dashboard and management panels]
    D --> E[Student hash table]
    D --> F[Subject AVL tree]
    D --> G[Enrolment management]
    G --> E
    G --> F
    E --> H[Estudante]
    F --> I[Disciplina]
    G --> J[Inscricao]
```

---

## Data Structures and Algorithms

### Hash Table

The `TabelaHash.java` class manages student records using a custom hash table with separate chaining for collision resolution.

Main operations:

- Student insertion.
- Student lookup.
- Student removal.
- Duplicate identifier prevention.
- Collision handling.

The implementation uses `Math.floorMod` to calculate bucket indices and has a default capacity of 101 buckets.

### AVL Tree

The `ArvoreAVL.java` class manages academic subjects through a self-balancing binary search tree.

Main operations:

- Subject insertion.
- Subject lookup.
- Subject removal.
- Sorted traversal.
- Single and double rotations.
- Automatic tree balancing.

### Enrolment Management

The `GestaoInscricoes.java` class uses Java's `ArrayList` to manage relationships between students and academic subjects.

Each enrolment contains student and subject identifiers, registration date and status.

### Algorithmic Complexity

| Data Structure | Operation | Time Complexity |
| --- | --- | --- |
| Hash Table | Search, insertion and removal | O(1) expected under good distribution and bounded load |
| Hash Table | Worst-case operations | O(n) |
| AVL Tree | Search | O(log n) |
| AVL Tree | Insertion | O(log n) |
| AVL Tree | Removal | O(log n) |
| AVL Tree | Sorted traversal | O(n) |
| ArrayList | Enrolment search and status updates | O(n) |

Enrolment creation also validates student and subject identifiers.

---

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java | Core application logic |
| Java Swing | Graphical user interface |
| Java AWT | Layouts and graphical components |
| Object-Oriented Programming | Application organisation |
| Hash Tables | Student management |
| AVL Trees | Subject management |
| ArrayList | Enrolment management |
| Java Time API | Date management |
| IntelliJ IDEA | Development environment |
| Git and GitHub | Collaborative version control |

No external runtime libraries, database server or build framework are required by the supplied source code.

---

## Getting Started

### Prerequisites

- JDK 21 or later.
- A graphical desktop environment.
- IntelliJ IDEA or another compatible Java IDE.
- Git (optional if downloading the ZIP archive).

The original IntelliJ project is configured for JDK 25. The supplied Java sources also compile with JDK 21.

### Clone the Repository

```bash
git clone https://github.com/Euclides-Gune/SGE.git
cd SGE
```

### Option 1 — Run with IntelliJ IDEA

1. Open IntelliJ IDEA.
2. Open the cloned SGE project.
3. Configure an installed Java SDK under Project Structure.
4. Adjust the language level if using JDK 21 instead of JDK 25.
5. Ensure that the `src` directory is marked as a sources root.
6. Open `src/Main.java`.
7. Run the `Main.main()` method.
8. Select **Entrar no Sistema** on the welcome screen.

### Option 2 — Run from the Terminal

On Linux or macOS, execute the following commands from the repository root:

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
cp -R src/assets out/
java -cp out Main
```

The application requires a graphical desktop session. Copying the assets ensures that the welcome and dashboard images are available on the classpath.

---

## Project Structure

```text
SGE/
│
├── src/
│   ├── Main.java
│   │
│   ├── assets/
│   │   ├── campus_ilustracao.png
│   │   └── tela_boas_vindas.jpg
│   │
│   ├── estruturas/
│   │   ├── ArvoreAVL.java
│   │   ├── GestaoInscricoes.java
│   │   └── TabelaHash.java
│   │
│   ├── interfaces/
│   │   ├── Estilo.java
│   │   ├── JanelaPrincipal.java
│   │   ├── PainelConsultas.java
│   │   ├── PainelDisciplinas.java
│   │   ├── PainelEstudantes.java
│   │   ├── PainelInicio.java
│   │   ├── PainelInscricoes.java
│   │   └── TelaBoasVindas.java
│   │
│   └── model/
│       ├── Disciplina.java
│       ├── Estudante.java
│       └── Inscricao.java
│
├── .idea/
├── .gitignore
├── SGE.iml
├── Academic Management System UI Collage.png
├── SGA Consultas Dashboard Mockup.png
└── README.md
```

---

## Example Workflow

1. Open the Students module (`Estudantes`).
2. Register a student with a unique identification code.
3. Open the Subjects module (`Disciplinas`).
4. Register an academic subject.
5. Navigate to the Enrolments module (`Inscrições`).
6. Select a student and an academic subject.
7. Create the enrolment.
8. Open the Academic Queries module (`Consultas`) to explore the registered information.

The system also supports enrolment cancellation and reactivation.

---

## Academic Objectives

The project demonstrates the practical application of:

- Object-oriented programming.
- Data structures and algorithms.
- Hash functions and collision resolution.
- Balanced binary search trees.
- Algorithmic complexity analysis.
- Graphical user interface development.
- Event-driven programming.
- Data validation.
- Collaborative software development.
- Version control with Git and GitHub.

---

## Current Limitations

SGE is a collaborative academic project focused on data structures and desktop application development.

The current implementation stores records in memory. Consequently, registered information is lost when the application closes or exits to the welcome screen.

The system does not currently include persistent storage, user authentication or a multi-user server.

## Potential Future Improvements

- [ ] Persistent data storage.
- [ ] Database integration.
- [ ] Automated regression tests.
- [ ] Dynamic hash-table resizing.
- [ ] Additional integrity rules for historical enrolment records.

These are potential improvements rather than implemented features.

---

## Contributors

This project was developed collaboratively.

All credit belongs to the original development team. Individual contributions can be explored through the repository's commit history and contributors page.

<a href="https://github.com/Euclides-Gune/SGE/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Euclides-Gune/SGE" alt="Project contributors" />
</a>

[View all contributors](https://github.com/Euclides-Gune/SGE/graphs/contributors)

---

## Licence

No licence file was present in the supplied source snapshot. Please contact the original project team before redistributing or licensing the source code.

---

<div align="center">

**SGE — Academic Management System**

An academic project connecting software engineering, data structures and practical application development.

[Repository](https://github.com/Euclides-Gune/SGE) · [Contributors](https://github.com/Euclides-Gune/SGE/graphs/contributors)

</div>
