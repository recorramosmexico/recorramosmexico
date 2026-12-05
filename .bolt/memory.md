# Project memory

## Product intent & audience

- Travel/tourism site for a Mexican agency ("Recorramos México"), built with Vite + React (Node.js starter).
- Includes an "About/About us" page with a partners section ("Partners and Commercial Allies").
- Audience: Spanish-speaking consumers booking tours in Mexico; site content is in Spanish.

## Brand personality & voice

- Spanish-language copy; partner-focused, agency-network oriented (links out to agency platforms like ToursRed).

## Visual design & UX direction

- Uses JSX + Tailwind CSS, React hooks, lucide-react icons per global instructions.
- Partners shown as clickable cards in an ordered list; external links open in new tabs.

## Decisions, constraints & rationale

- ToursRed card in the Partners section links to `https://www.toursred.com.mx/agencies/recorramosmexico` (new tab) and is ordered first, ahead of MegaTravel.
- MegaTravel retains its existing link, placed second.

## Open questions & assumptions

- Exact set of partners besides ToursRed and MegaTravel not yet enumerated.
- Whether other partner cards should also become clickable is unknown.