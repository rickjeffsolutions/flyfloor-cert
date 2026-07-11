# FlyFloor Cert
> Inspection and certification tracking for theatrical flying rigs and overhead rigging

FlyFloor Cert is an early-stage platform concept for managing rigging safety documentation in Broadway houses, touring productions, and arena concert setups. It is built around the workflows a head rigger actually uses — load calculations, inspection schedules, chain hoist certifications, and OSHA recordkeeping — rather than around a generic asset-management template. This is a working prototype, not a production system.

## Features
- Track inspection records and certification status for individual rigging components
- Log load calculations and attach them to specific venue configurations
- Schedule recurring inspections and flag overdue items
- Maintain chain hoist service histories and certification expiration dates
- Store and organize OSHA documentation per production or venue

## Integrations
None yet.

## Architecture
The project is structured as a single application with a straightforward data model organized around venues, rigs, components, and inspection events. There is no external database or cloud infrastructure wired up at this stage — data lives locally within the prototype. The codebase is intended to be extended as real venue and production requirements become clearer.

## Status
> 🧪 Early prototype / concept. Not production-ready.

## License
MIT