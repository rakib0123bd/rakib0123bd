# Molla Al Rakib Hasan

Logistics and supply chain professional. I am building an **Open-Source Logistics Intelligence and Supply
Chain Resilience Framework for U.S. Manufacturers**: five small, inspectable tools that a logistics team at a
small or mid-sized manufacturer can run without buying an enterprise visibility platform.

Publications, teaching and background: **[rakib0123bd.github.io](https://rakib0123bd.github.io/)** &middot;
[Google Scholar](https://scholar.google.com/citations?user=t8j2gHkAAAAJ&hl=en) (127 citations, h-index 6, as of 12 December 2026) &middot;
[ORCID](https://orcid.org/0009-0009-9676-1026) &middot;
[LinkedIn](https://www.linkedin.com/in/molla-al-rakib-hasan-48413b32)

## The framework

| Project | What it does | Where it stands (v0.1.0, December 2026) |
|---|---|---|
| [PortWatch](https://github.com/rakib0123bd/portwatch-early-warning) | Early warning of port congestion and freight delay risk from public U.S. port statistics | Retrospective validation on public BTS data (2019-2023) is complete. The model did **not** meet its predefined acceptance criteria; results are published in full. |
| [FreightCostGuard](https://github.com/rakib0123bd/freightcost-guard) | Flags containers about to incur detention and demurrage charges; checks invoices against the FMC billing requirements (46 CFR Part 541) | Tested on synthetic data. 6 of 7 predefined criteria passed; the failed one is reported. |
| [ERP-TMS Bridge](https://github.com/rakib0123bd/erp-tms-bridge) | Vendor-neutral matching and reconciliation between ERP and transportation systems, with Business Central style mapping examples | Tested on synthetic data. Not yet tested against a live ERP or TMS. |
| [InventoryShield](https://github.com/rakib0123bd/inventory-shield) | Estimates how inbound shipment delays affect inventory and production continuity | Tested on synthetic data. Results show internal consistency, not real-world performance. |
| [SupplyChain360](https://github.com/rakib0123bd/supplychain360-open) | Control tower that combines the four tools above into one exception queue with recommended actions | Tested on synthetic data. No user testing yet. |

The projects exchange plain JSON files, so each can be used alone or replaced by another system.

## Status, plainly

These are early prototypes. Each repository has an "Honest status" section, a validation protocol written
before the results, and a generated validation report that includes the criteria that failed. None has been
deployed at a company, independently reviewed, or tested with users yet. Those are the next steps.

All five are released under the MIT License. Issues, critiques and test data are welcome.
