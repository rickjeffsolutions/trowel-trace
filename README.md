# TrowelTrace
> Because 'we found it in a field' is not a valid provenance chain

TrowelTrace manages the full chain of custody for archaeological artifacts from excavation permit through museum acquisition, enforcing UNESCO 1970 compliance and automating repatriation request workflows end-to-end. Every artifact — every shard, every coin, every suspiciously clean pottery fragment — gets a cryptographically-linked provenance record that would make an antiquities lawyer weep with joy. Stop using spreadsheets to track stuff that literally belongs in a museum — I mean that literally.

## Features
- Full chain-of-custody ledger from dig site to display case, immutable and auditable
- Automated UNESCO 1970 compliance checks across 47 distinct artifact classification categories
- Native repatriation workflow engine with bilateral treaty template support
- Cryptographic provenance linking via SHA-3 record chaining — no gaps, no ambiguity
- Built-in export to INTERPOL Works of Art unit reporting format

## Supported Integrations
CollectiveAccess, Arches Heritage Platform, MuseumPlus, ArtifactVault, Salesforce Nonprofit Cloud, INTERPOL iARMS, ArcGIS FieldMaps, ProvenanceChain API, Getty Vocabulary Services, HeritageBase, DocuSign, AWS Textract

## Architecture
TrowelTrace runs as a set of loosely coupled microservices — ingest, compliance, workflow, and ledger — deployed behind a single API gateway and coordinated through an internal event bus. Provenance records are stored in MongoDB for its document model flexibility, with Redis handling the long-term artifact relationship graph for fast traversal across deep custody chains. The cryptographic ledger layer is entirely custom; I didn't trust any existing solution to get the chaining semantics right for legal-grade provenance. Every service exposes a versioned REST API and the whole thing runs on a single `docker-compose up`.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.