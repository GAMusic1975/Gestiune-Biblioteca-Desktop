# Arhitectura Modulară — JoJo Library (Arhiva Speedwagon)

Aplicația desktop este structurată pe 3 straturi logice independente (3-Tier Layered Architecture):

1. **Stratul de Prezentare (UI Layer):**
   - Ecranul principal (`Catalogul Cărților`) pentru afișarea volumelor, căutare după titlu/autor/ISBN și filtrare după disponibilitate.
   - Ferestre modale dedicate pentru înregistrarea unei cărți noi și gestionarea împrumuturilor/retururilor.
2. **Stratul de Logică a Aplicației (Business Logic Layer):**
   - Validarea formatului ISBN și a datelor introduse în formulare.
   - Verificarea stocului disponibil înainte de aprobarea unui împrumut și actualizarea automată a stării (`Disponibilă` / `Împrumutată`).
3. **Stratul de Date (Data Access Layer):**
   - Gestionarea operațiilor CRUD (Create, Read, Update, Delete) asupra entităților `Carte`, `Cititor` și `Imprumut`.
