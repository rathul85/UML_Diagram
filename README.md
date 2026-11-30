<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ICT 3107 — UML Diagrams | Rathul Hasan Saion</title>
<meta name="description" content="Class, use case, package, sequence and component diagrams for a Library Management System. Prepared by Rathul Hasan Saion, ID-IT-24037.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@500&family=Playfair+Display:wght@700;800&display=swap" rel="stylesheet">
<style>
:root{--bg:#070b14;--bg2:#0d1424;--card:#101a2e;--line:#22304d;--text:#e6ecf8;--mute:#93a3c2;--a:#22d3ee;--b:#a78bfa;--gold:#f5c26b}
@media(prefers-color-scheme:light){:root{--bg:#f4f7fc;--bg2:#e8eef8;--card:#fff;--line:#d3dcec;--text:#142038;--mute:#53648a;--a:#0e7fa0;--b:#6d4fd6;--gold:#a8700f}}
*{box-sizing:border-box;margin:0}
html{scroll-behavior:smooth}
body{font-family:Inter,system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.65}
.mono{font-family:'JetBrains Mono',monospace}
header{background:radial-gradient(900px 400px at 85% -10%,rgba(167,139,250,.25),transparent),radial-gradient(700px 400px at 0% 0%,rgba(34,211,238,.18),transparent),var(--bg2);border-bottom:1px solid var(--line)}
.top{display:flex;justify-content:space-between;gap:12px;flex-wrap:wrap;max-width:1100px;margin:auto;padding:16px 24px;font-size:12px;letter-spacing:.12em;color:var(--mute)}
.hero{max-width:1100px;margin:auto;padding:28px 24px 44px;display:flex;justify-content:space-between;gap:28px;flex-wrap:wrap;align-items:flex-end}
.badge{display:inline-flex;align-items:center;gap:12px;font-size:12px;letter-spacing:.14em;color:var(--gold)}
.logo{width:52px;height:52px;border-radius:50%;display:grid;place-items:center;font-weight:800;color:#06101c;background:linear-gradient(135deg,var(--a),var(--b));font-family:'Playfair Display',serif}
h1{font-family:'Playfair Display',Georgia,serif;font-size:clamp(38px,7vw,72px);line-height:1.05;margin:16px 0 12px;background:linear-gradient(90deg,var(--text),var(--a) 60%,var(--b));-webkit-background-clip:text;background-clip:text;color:transparent}
.by{color:var(--mute);font-size:18px}.by b{color:var(--text)}
.by .id{font-family:'JetBrains Mono',monospace;color:var(--a);font-weight:500}
.teacher{border:1px solid var(--line);background:rgba(127,140,180,.08);border-radius:16px;padding:18px 22px;min-width:250px}
.teacher small{font-size:11px;letter-spacing:.16em;color:var(--gold)}
.teacher h3{font-family:'Playfair Display',serif;font-size:21px;margin:4px 0}
.teacher span{color:var(--mute);font-size:14px}
nav{position:sticky;top:0;z-index:5;background:color-mix(in srgb,var(--bg2) 92%,transparent);backdrop-filter:blur(10px);border-bottom:1px solid var(--line)}
nav div{max-width:1100px;margin:auto;padding:0 12px;display:flex;overflow-x:auto}
nav a{padding:16px 18px;color:var(--mute);text-decoration:none;font-weight:500;white-space:nowrap;border-bottom:3px solid transparent;transition:.2s}
nav a:hover{color:var(--text)}
nav a.on{color:var(--a);border-color:var(--a)}
main{max-width:1100px;margin:36px auto;padding:0 24px}
.panel{display:none;background:var(--card);border:1px solid var(--line);border-top:3px solid var(--a);border-radius:20px;padding:34px;box-shadow:0 20px 60px rgba(0,0,0,.18)}
.panel.on{display:block;animation:in .35s ease}
@keyframes in{from{opacity:0;transform:translateY(8px)}to{opacity:1}}
h2{font-family:'Playfair Display',serif;font-size:36px}
.sub{color:var(--mute);margin:6px 0 18px}
.chips{display:flex;flex-wrap:wrap;gap:10px;margin-bottom:26px}
.chips span{font-family:'JetBrains Mono',monospace;font-size:12px;border:1px solid var(--line);border-radius:99px;padding:6px 14px;color:var(--gold)}
.tabs{display:flex;gap:6px;border-bottom:1px solid var(--line);margin-bottom:22px}
.tabs button{background:none;border:0;border-bottom:3px solid transparent;color:var(--mute);font:600 15px Inter,sans-serif;padding:12px 18px;cursor:pointer}
.tabs button.on{color:var(--text);border-color:var(--b)}
.pane{display:none}.pane.on{display:block}
.box{border:1px solid var(--line);border-radius:14px;padding:20px 24px;background:rgba(127,140,180,.06)}
.box h4{font-family:'Playfair Display',serif;font-size:20px;color:var(--gold);margin-bottom:8px}
.box ul{padding-left:20px;color:var(--mute)}.box li{margin:4px 0}
.box p{color:var(--mute)}.box b{color:var(--text)}
.dia{overflow-x:auto;border:1px solid var(--line);border-radius:14px;padding:18px;background:var(--bg2);text-align:center}
.dia svg{max-width:100%;height:auto}
footer{max-width:1100px;margin:30px auto 40px;padding:0 24px;color:var(--mute);font-size:13px;text-align:center}
footer b{color:var(--text)}
</style>
</head>
<body>
<header>
  <div class="top mono"><span>ICT 3107 · SOFTWARE ENGINEERING AND PROJECT MANAGEMENT</span><span>CASE STUDY: LIBRARY MANAGEMENT SYSTEM</span></div>
  <div class="hero">
    <div>
      <div class="badge mono"><div class="logo">RS</div>DEPT. OF ICT, MBSTU</div>
      <h1>UML Diagram Studio</h1>
      <p class="by">Prepared by <b>Rathul Hasan Saion</b> · ID <span class="id">IT-24037</span></p>
    </div>
    <div class="teacher"><small class="mono">COURSE TEACHER</small><h3>Prof. Dr. Ziaur Rahman</h3><span>Dept. of ICT, MBSTU</span></div>
  </div>
</header>
<nav><div id="nav"></div></nav>
<main id="main"></main>
<footer>ICT 3107 · Software Engineering and Project Management · Dept. of ICT, MBSTU<br>Prepared by <b>Rathul Hasan Saion</b> (ID-IT-24037)</footer>

<script src="https://cdn.jsdelivr.net/npm/mermaid@10.9.1/dist/mermaid.min.js"></script>
<script>
const D=[
{id:'class',t:'Class Diagram',sub:'Shows the classes of a system, their members and how they relate.',chips:['Type: Structural','Used in: Design and Coding','Maps to: Classes and objects'],
def:'A <b>class diagram</b> is a UML structural diagram that shows the <b>classes</b> of a system, their <b>attributes</b> and <b>operations</b>, and the <b>relationships</b> between them. It is the core of object-oriented design.',
pts:['Class box: name, attributes, operations','Relationships: association, aggregation, composition, inheritance','Multiplicity such as 1 and 0..* shows how many objects take part'],
ex:'A <b>Member</b> borrows a <b>Book</b>, which creates a <b>Loan</b>. A late return makes the Loan generate a <b>Fine</b>. A <b>Librarian</b> manages books and registers members. Member and Librarian both inherit from <b>User</b>.',
m:`classDiagram
class User{
<<abstract>>
-int userId
-String name
+login() boolean
}
class Member{
-Date joinDate
+borrowBook(book) Loan
+returnBook(loan) void
}
class Librarian{
-int staffId
+addBook(book) void
+registerMember(m) void
}
class Book{
-String isbn
-String title
-boolean available
}
class Loan{
-Date issueDate
-Date dueDate
+calculateFine() double
}
class Fine{
-double amount
-boolean paid
+pay() void
}
User <|-- Member
User <|-- Librarian
Member "1" --> "0..*" Loan : makes
Book "1" --> "0..*" Loan : issued in
Loan "1" --> "0..1" Fine : may generate
Librarian "1" --> "0..*" Book : manages`},
{id:'usecase',t:'Use Case Diagram',sub:'Shows what the system does from the point of view of its users.',chips:['Type: Behavioural','Used in: Requirements','Maps to: Functional requirements'],
def:'A <b>use case diagram</b> shows the <b>actors</b> (people or external systems) and the <b>use cases</b> (goals) they achieve with the system. It captures functional requirements in a simple visual form.',
pts:['Actor: someone or something outside the system','Use case: one goal the actor wants to achieve','Include: always needed. Extend: optional extra behaviour'],
ex:'A <b>Member</b> logs in, searches for a book and borrows it. When a returned book is late, <b>Pay Fine</b> extends <b>Return Book</b>. The <b>Librarian</b> adds or removes books and registers new members.',
m:`flowchart LR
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
U4 -.->|extend| U3`},
{id:'package',t:'Package Diagram',sub:'Groups related elements into packages and shows their dependencies.',chips:['Type: Structural','Used in: Architecture','Maps to: Layers and namespaces'],
def:'A <b>package diagram</b> organises a large system into <b>packages</b> and shows the <b>dependencies</b> between them. It gives a high-level map of the system structure.',
pts:['Package: a container for related classes or components','Dependency arrow: the source package uses the target','Layered design keeps dependencies pointing one way'],
ex:'The <b>Presentation</b> package depends on <b>Business Logic</b>, which depends on <b>Data Access</b>, which depends on the <b>Database</b>. No lower layer depends on a higher one.',
m:`flowchart TB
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
P3 --> P4`},
{id:'sequence',t:'Sequence Diagram',sub:'Shows how objects talk to each other over time.',chips:['Type: Behavioural','Used in: Detailed Design','Maps to: Method calls and scenarios'],
def:'A <b>sequence diagram</b> shows the <b>messages</b> that objects exchange, in <b>time order</b>, to complete one scenario. Lifelines run down the page and time flows from top to bottom.',
pts:['Lifeline: the life of one object or actor','Solid arrow: a call. Dashed arrow: a return','Read from top to bottom to follow the flow'],
ex:'Scenario: <b>borrow a book</b>. The member picks a book, the system checks availability, creates a loan, updates the book status and confirms the due date.',
m:`sequenceDiagram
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
UI-->>M: Show confirmation`},
{id:'component',t:'Component Diagram',sub:'Shows the replaceable parts of a system and how they connect through interfaces.',chips:['Type: Structural','Used in: Architecture and Design','Maps to: Modules and services'],
def:'A <b>component diagram</b> is a UML structural diagram that shows the <b>components</b> of a system, the <b>interfaces</b> they provide and require, and the <b>dependencies</b> between them. It gives a high-level, static view of the software architecture.',
pts:['Component: a modular, replaceable part of the system','Interface: what a component offers or needs','Dependency: one component uses another'],
ex:'The <b>Web App</b> calls the <b>REST API</b>. The API delegates to the <b>Authentication</b>, <b>Book</b> and <b>Loan</b> components. The Loan component uses <b>Fine</b> and <b>Notification</b>, and all data lives in one <b>Library Database</b>.',
m:`flowchart LR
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
AUTH --> DB`}
];
const nav=document.getElementById('nav'),main=document.getElementById('main');
D.forEach(d=>{
nav.insertAdjacentHTML('beforeend',`<a href="#${d.id}" data-id="${d.id}">${d.t}</a>`);
main.insertAdjacentHTML('beforeend',`<section class="panel" id="p-${d.id}"><h2>${d.t}</h2><p class="sub">${d.sub}</p>
<div class="chips">${d.chips.map(c=>`<span>${c}</span>`).join('')}</div>
<div class="tabs"><button class="on" data-t="th">📘 Theory</button><button data-t="di">📐 Diagram</button><button data-t="ex">✏️ Example</button></div>
<div class="pane on" data-p="th"><div class="box"><h4>▾ Definition</h4><p>${d.def}</p><br><h4>▾ Key points</h4><ul>${d.pts.map(p=>`<li>${p}</li>`).join('')}</ul></div></div>
<div class="pane" data-p="di"><div class="dia"><pre class="mermaid" id="m-${d.id}" data-src="${encodeURIComponent(d.m)}"></pre></div></div>
<div class="pane" data-p="ex"><div class="box"><h4>▾ Library Management System</h4><p>${d.ex}</p></div></div></section>`);
});
mermaid.initialize({startOnLoad:false,theme:matchMedia('(prefers-color-scheme: light)').matches?'default':'dark',securityLevel:'loose'});
const done={};
async function draw(id){
const el=document.getElementById('m-'+id);
if(done[id])return;done[id]=1;
try{const {svg}=await mermaid.render('g-'+id,decodeURIComponent(el.dataset.src));el.outerHTML=svg;}
catch(e){el.textContent='Diagram could not be drawn.';}
}
function show(id){
if(!D.some(d=>d.id===id))id='class';
document.querySelectorAll('nav a').forEach(a=>a.classList.toggle('on',a.dataset.id===id));
document.querySelectorAll('.panel').forEach(p=>p.classList.toggle('on',p.id==='p-'+id));
}
document.querySelectorAll('.panel').forEach(p=>{
const id=p.id.slice(2);
p.querySelectorAll('.tabs button').forEach(b=>b.onclick=()=>{
p.querySelectorAll('.tabs button').forEach(x=>x.classList.toggle('on',x===b));
p.querySelectorAll('.pane').forEach(x=>x.classList.toggle('on',x.dataset.p===b.dataset.t));
if(b.dataset.t==='di')draw(id);
});
});
addEventListener('hashchange',()=>show(location.hash.slice(1)));
show(location.hash.slice(1));
</script>
</body>
</html>
