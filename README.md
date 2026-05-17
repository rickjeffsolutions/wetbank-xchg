# WetBank Exchange
> The Bloomberg Terminal for swamp credits, except it actually works and I built it in a weekend

WetBank Exchange is a real-time marketplace for Section 404 wetland mitigation banking credits. Developers destroying wetlands get matched instantly with certified mitigation banks, generate USACE-compliant documentation, and close credit transactions without touching a single spreadsheet. The Army Corps of Engineers was supposed to build this in 2003 and never did, so here we are.

## Features
- Real-time credit matching engine with sub-second HUC-8 watershed resolution
- Automated USACE permit documentation generation across all 38 district office formats
- Native eMDM ledger sync with full audit trail and chain-of-custody tracing
- Stripe-based escrow for credit holds, because wire transfers are a war crime
- Permit clock suspension triggers on transaction confirmation. No more billable hours lost to bureaucratic lag.

## Supported Integrations
Army Corps ePermitting Portal, eMDM Credit Registry, Stripe, Salesforce, DocuSign, EPA WATERS API, RegTrack Pro, Esri ArcGIS Online, WetlandView, NWI GeoServices, VaultBase, PermitFlow

## Architecture

WetBank Exchange runs as a set of loosely coupled microservices deployed on Railway, with each service owning its own MongoDB instance because the credit ledger schema changes constantly and I'm not fighting a migration at 2am. The matching engine is a Node.js worker that polls a Redis queue for incoming credit requests and resolves watershed boundaries against a cached NWI tile set. All document generation happens in an isolated Puppeteer service that stamps PDFs against USACE district templates stored in S3. It is not pretty. It is fast and it works.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.