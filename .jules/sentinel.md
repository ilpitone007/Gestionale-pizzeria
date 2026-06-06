## 2024-05-24 - [Insecure Direct Object Reference / Client-Side Price Manipulation]
**Vulnerability:** The backend endpoint `POST /api/ordini` trusts the user-provided prices (`prezzoBase`, `prezzo` of additions, `sovrapprezzo` of doughs) coming from the frontend request to calculate `totaleOrdine` without validating them against the database.
**Learning:** This is a classic client-side price manipulation vulnerability. An attacker can send a modified request with negative or arbitrary prices to pay less or nothing for an order. Never trust client-provided prices.
**Prevention:** Always calculate prices on the server side using the identifiers (e.g., `pizzaId`, `aggiuntaId`, `impastoId`) to fetch the correct, authoritative prices from the database.
## 2025-02-27 - Application-Layer DoS via Unbounded Arrays
**Vulnerability:** The API endpoints for creating and updating orders (`POST /ordini` and `PUT /ordini/:id`) accepted arrays (`voci` and `aggiunte`) without length limits. These arrays were iterated over sequentially, triggering database queries on each loop.
**Learning:** This unbounded iteration allows attackers to submit massive payloads that consume database connections and block the Node.js event loop, resulting in a Denial of Service.
**Prevention:** Always enforce maximum array lengths for user inputs (e.g., maximum 50 `voci` per order and 20 `aggiunte` per voce) immediately after extracting them from `req.body` and before processing loops.
