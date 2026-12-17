# Librăria JoJo făcută din memorie — Arhiva Speedwagon (`Gestiune-Biblioteca-Desktop`)

Aplicație desktop destinată evidenței fondului de carte, căutării și filtrării rapide a volumelor, precum și gestionării operațiunilor de împrumut și retur într-o bibliotecă securizată de cărți bizare.

## Structura Proiectului

* `docs/` — Descrierea arhitecturii modulare a aplicației ([`docs/arhitectura.md`](docs/arhitectura.md)).
* `diagrams/` — Diagrama UML a cazurilor de utilizare (Use Case).
* * `prototype/` — Exportul PDF al prototipului interactiv realizat în Figma.

## Arhitectura Modulară (3-Tier)

Aplicația utilizează o arhitectură stratificată pe 3 niveluri, separând interfața grafică de logica de procesare și de accesul la date:

```text
+------------------------------------------------------------------+
|                1. Stratul de Prezentare (UI)                     |
|  (Catalog Cărți, Căutare/Filtrare, Împrumut & Înregistrare Carte)|
+------------------------------------------------------------------+
                                |
                                v
+------------------------------------------------------------------+
|            2. Stratul de Logică (Business Logic)                 |
|  (Validare ISBN, Verificare Stoc, Reguli Împrumut și Retur)      |
+------------------------------------------------------------------+
                                |
                                v
+------------------------------------------------------------------+
|              3. Stratul de Date (Data Access)                    |
|      (Operații CRUD pentru Cărți, Cititori și Împrumuturi)       |
+------------------------------------------------------------------+
```

## Diagrama UML a Cazurilor de Utilizare (Use Case)

![Diagrama Use Case](diagrams/use-case-biblioteca.png)

## Prototip Interactiv (Figma — JoJo Library)

* **Prototip interactiv online:** [Deschide Librăria JoJo în Figma făcută din memorie](https://www.figma.com/design/v9ZPDkCduhZQs28rCcmic4/JoJo-Library-din-memorie?node-id=0-1&t=NLjiKtbS8cg99bnd-1)
* **Export static PDF:** [`prototype/prototip-arhiva-speedwagon.pdf`](prototype/prototip-arhiva-speedwagon.pdf)
