<div align="center">

<img src="https://img.shields.io/badge/ICT%203107-Software%20Engineering%20%26%20Project%20Management-a78bfa?style=for-the-badge" alt="ICT 3107">

# 📐 UML Diagram Studio

### Case Study: Library Management System

<img src="https://img.shields.io/badge/Prepared%20by-Rathul%20Hasan%20Saion-22d3ee?style=for-the-badge" alt="Name">
<img src="https://img.shields.io/badge/ID-IT--24037-f5c26b?style=for-the-badge" alt="ID">
<img src="https://img.shields.io/badge/Dept.%20of%20ICT-MBSTU-a78bfa?style=for-the-badge" alt="MBSTU">

**Course Teacher: Prof. Dr. Ziaur Rahman** · Dept. of ICT, MBSTU

[Class Diagram](#-class-diagram) · [Use Case Diagram](#-use-case-diagram) · [Package Diagram](#-package-diagram) · [Sequence Diagram](#-sequence-diagram) · [Component Diagram](#-component-diagram)

</div>

---

## 🧩 Class Diagram

> Shows the classes of a system, their members and how they relate.

![Type](https://img.shields.io/badge/Type-Structural-22d3ee?style=flat-square) ![Used in](https://img.shields.io/badge/Used%20in-Design%20and%20Coding-a78bfa?style=flat-square) ![Maps to](https://img.shields.io/badge/Maps%20to-Classes%20and%20objects-f5c26b?style=flat-square)

<details open>
<summary><b>📘 Theory</b></summary>

A **class diagram** is a UML structural diagram that shows the **classes** of a system, their **attributes** and **operations**, and the **relationships** between them. It is the core of object-oriented design.

- Class box: name, attributes, operations
- Relationships: association, aggregation, composition, inheritance
- Multiplicity such as `1` and `0..*` shows how many objects take part

</details>

<details open>
<summary><b>📐 Diagram</b></summary>

```mermaid
classDiagram
    class User {
        <<abstract>>
        -int userId
        -String name
        +login() boolean
    }
    class Member {
        -Date joinDate
        +borrowBook(book) Loan
        +returnBook(loan) void
    }
    class Librarian {
        -int staffId
        +addBook(book) void
        +registerMember(m) void
    }
    class Book {
        -String isbn
        -String title
        -boolean available
    }
    class Loan {
        -Date issueDate
        -Date dueDate
        +calculateFine() double
    }
    class Fine {
        -double amount
        -boolean paid
        +pay() void
    }
    User <|-- Member
    User <|-- Librarian
    Member "1" --> "0..*" Loan : makes
    Book "1" --> "0..*" Loan : issued in
    Loan "1" --> "0..1" Fine : may generate
    Librarian "1" --> "0..*" Book : manages
```

</details>

<details open>
<summary><b>✏️ Example</b></summary>

A **Member** borrows a **Book**, which creates a **Loan**. A late return makes the Loan generate a **Fine**. A **Librarian** manages books and registers members. Member and Librarian both inherit from **User**.

</details>

---

## 🎭 Use Case Diagram

> Shows what the system does from the point of view of its users.

![Type](https://img.shields.io/badge/Type-Behavioural-22d3ee?style=flat-square) ![Used in](https://img.shields.io/badge/Used%20in-Requirements-a78bfa?style=flat-square) ![Maps to](https://img.shields.io/badge/Maps%20to-Functional%20requirements-f5c26b?style=flat-square)

<details open>
<summary><b>📘 Theory</b></summary>

A **use case diagram** shows the **actors** (people or external systems) and the **use cases** (goals) they achieve with the system. It captures functional requirements in a simple visual form.

- Actor: someone or something outside the system
- Use case: one goal the actor wants to achieve
- Include: always needed. Extend: optional extra behaviour

</details>

<details open>
<summary><b>📐 Diagram</b></summary>

```mermaid
flowchart LR
    M([Member])
    L([Librarian])
    subgraph S[Library Management System]
        U1((Search Book))
        U2((Borrow Book))
        U3((Return Book))
        U4((Pay Fine))
        U5((Add or Remove Book))
        U6((Register Member))
        U7((Login))
    end
    M --- U1
    M --- U2
    M --- U3
    L --- U5
    L --- U6
    U2 -.->|include| U7
    U3 -.->|include| U7
    U5 -.->|include| U7
    U4 -.->|extend| U3
```

</details>

<details open>
<summary><b>✏️ Example</b></summary>

A **Member** logs in, searches for a book and borrows it. When a returned book is late, **Pay Fine** extends **Return Book**. The **Librarian** adds or removes books and registers new members.

</details>

---

## 📦 Package Diagram

> Groups related elements into packages and shows their dependencies.

![Type](https://img.shields.io/badge/Type-Structural-22d3ee?style=flat-square) ![Used in](https://img.shields.io/badge/Used%20in-Architecture-a78bfa?style=flat-square) ![Maps to](https://img.shields.io/badge/Maps%20to-Layers%20and%20namespaces-f5c26b?style=flat-square)

<details open>
<summary><b>📘 Theory</b></summary>

A **package diagram** organises a large system into **packages** and shows the **dependencies** between them. It gives a high-level map of the system structure.

- Package: a container for related classes or components
- Dependency arrow: the source package uses the target
- Layered design keeps dependencies pointing one way

</details>

<details open>
<summary><b>📐 Diagram</b></summary>

```mermaid
flowchart TB
    subgraph P1[Presentation Package]
        A[MemberView]
        B[LibrarianView]
    end
    subgraph P2[Business Logic Package]
        C[BookService]
        D[LoanService]
        E[FineService]
    end
    subgraph P3[Data Access Package]
        F[BookRepository]
        G[MemberRepository]
        H[LoanRepository]
    end
    subgraph P4[Database Package]
        I[(LibraryDB)]
    end
    P1 --> P2
    P2 --> P3
    P3 --> P4
```

</details>

<details open>
<summary><b>✏️ Example</b></summary>

The **Presentation** package depends on **Business Logic**, which depends on **Data Access**, which depends on the **Database**. No lower layer depends on a higher one.

</details>

---

## 🔁 Sequence Diagram

> Shows how objects talk to each other over time.

![Type](https://img.shields.io/badge/Type-Behavioural-22d3ee?style=flat-square) ![Used in](https://img.shields.io/badge/Used%20in-Detailed%20Design-a78bfa?style=flat-square) ![Maps to](https://img.shields.io/badge/Maps%20to-Method%20calls-f5c26b?style=flat-square)

<details open>
<summary><b>📘 Theory</b></summary>

A **sequence diagram** shows the **messages** that objects exchange, in **time order**, to complete one scenario. Lifelines run down the page and time flows from top to bottom.

- Lifeline: the life of one object or actor
- Solid arrow: a call. Dashed arrow: a return
- Read from top to bottom to follow the flow

</details>

<details open>
<summary><b>📐 Diagram</b></summary>

```mermaid
sequenceDiagram
    actor M as Member
    participant UI as LibraryUI
    participant BS as BookService
    participant LS as LoanService
    participant DB as Database
    M->>UI: Select book, click Borrow
    UI->>BS: checkAvailability(isbn)
    BS->>DB: query book status
    DB-->>BS: available = true
    BS-->>UI: book available
    UI->>LS: createLoan(memberId, isbn)
    LS->>DB: save loan, mark book unavailable
    DB-->>LS: success
    LS-->>UI: loan with due date
    UI-->>M: Show confirmation
```

</details>

<details open>
<summary><b>✏️ Example</b></summary>

Scenario: **borrow a book**. The member picks a book, the system checks availability, creates a loan, updates the book status and confirms the due date.

</details>

---

## 🧱 Component Diagram

> Shows the replaceable parts of a system and how they connect through interfaces.

![Type](https://img.shields.io/badge/Type-Structural-22d3ee?style=flat-square) ![Used in](https://img.shields.io/badge/Used%20in-Architecture%20and%20Design-a78bfa?style=flat-square) ![Maps to](https://img.shields.io/badge/Maps%20to-Modules%20and%20services-f5c26b?style=flat-square)

<details open>
<summary><b>📘 Theory</b></summary>

A **component diagram** is a UML structural diagram that shows the **components** of a system, the **interfaces** they provide and require, and the **dependencies** between them. It gives a high-level, static view of the software architecture.

- Component: a modular, replaceable part of the system
- Interface: what a component offers or needs
- Dependency: one component uses another

</details>

<details open>
<summary><b>📐 Diagram</b></summary>

```mermaid
flowchart LR
    subgraph C[Client]
        WEB[Web Application]
    end
    subgraph S[Server]
        API[REST API]
        AUTH[Authentication]
        BOOK[Book Management]
        LOAN[Loan Management]
        FINE[Fine Calculation]
        NOTIF[Notification]
    end
    subgraph St[Storage]
        DB[(Library Database)]
    end
    WEB -->|HTTP / JSON| API
    API --> AUTH
    API --> BOOK
    API --> LOAN
    LOAN --> FINE
    LOAN --> NOTIF
    BOOK --> DB
    LOAN --> DB
    FINE --> DB
    AUTH --> DB
```

</details>

<details open>
<summary><b>✏️ Example</b></summary>

The **Web App** calls the **REST API**. The API delegates to the **Authentication**, **Book** and **Loan** components. The Loan component uses **Fine** and **Notification**, and all data lives in one **Library Database**.

</details>

---

<div align="center">

ICT 3107 · Software Engineering and Project Management · Dept. of ICT, MBSTU

Prepared by **Rathul Hasan Saion** (ID-IT-24037)

</div>
