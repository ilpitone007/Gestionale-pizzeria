## 2024-05-24 - [Insecure Direct Object Reference / Client-Side Price Manipulation]
**Vulnerability:** The backend endpoint `POST /api/ordini` trusts the user-provided prices (`prezzoBase`, `prezzo` of additions, `sovrapprezzo` of doughs) coming from the frontend request to calculate `totaleOrdine` without validating them against the database.
**Learning:** This is a classic client-side price manipulation vulnerability. An attacker can send a modified request with negative or arbitrary prices to pay less or nothing for an order. Never trust client-provided prices.
**Prevention:** Always calculate prices on the server side using the identifiers (e.g., `pizzaId`, `aggiuntaId`, `impastoId`) to fetch the correct, authoritative prices from the database.
## 2024-06-05 - Prevent Application-Layer DoS via Unbounded Array Iteration
**Vulnerability:** The Orders API (POST / and PUT /:id) was iterating over the `voci` and `aggiunte` arrays directly from the user's request payload without validating their maximum length, allowing an attacker to submit excessively large arrays.
**Learning:** This lack of input validation allowed for an Application-Layer Denial of Service (DoS). The server would attempt to execute an unbounded, sequential number of database queries for each item in the large payload, leading to resource exhaustion and potential service unavailability.
**Prevention:** Always enforce strict maximum length validation on input arrays immediately after extracting them from the request payload and before starting any iterative processing or database interactions.
## 2024-05-24 - DoS Prevention via Input Length Validation
**Vulnerability:** The application was vulnerable to Application-Layer DoS attacks because sequential database queries were performed based on unconstrained array inputs (`voci` and `aggiunte` in order creation/modification).
**Learning:** Arrays from external API inputs should never be trusted and directly looped over for database operations without first imposing a strict limit on their length.
**Prevention:** Always validate and restrict the size of collection inputs (arrays, lists) early in the request lifecycle to limit resource exhaustion.
