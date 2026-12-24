# Bharat Number Intelligence (BNI)

Privacy-first static website for Indian phone-number validation and official reporting resources.

## Deploy on Cloudflare Pages
- Framework preset: None
- Build command: leave blank
- Build output directory: /

## Features
- India-focused number parsing and numbering-plan validation using libphonenumber-js.
- Client-side processing; entered numbers are not submitted to a BNI server.
- JSON report export and links to official Indian reporting resources.

## Limits
This project does not identify private subscribers, reveal hidden social profiles, infer addresses, query private telecom/KYC databases, or access leaked datasets. A valid pattern does not prove a number is assigned, active, reachable, or controlled by a particular person. Carrier and circle guesses are omitted because number portability makes prefix assumptions unreliable.

## Run locally
Open index.html in a modern browser. The validation library loads from unpkg, so internet access is needed.

## License
MIT. See LICENSE.
