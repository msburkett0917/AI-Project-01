# AI-Project-01
Test Repos

## The ACNU Triangle

`diagrams/acnu-triangle.html` is a self-contained, interactive illustration of
Opella's ACNU program (Project Horseshoe-Mustang) built around one triangle:
SelfCheck (the medical device) at the top, the ACNU platform and the retailer
at the base, the consumer and the purchase code in the middle. The web around
the triangle shows who builds, regulates and certifies each corner, and eight
numbered hotspots mark where the program's complexity lives.

It is written for a mixed room: Opella leadership, the project sponsor and
retail partners. A lens control re-weights the page for each audience, and a
four-step build-up (triangle, flows, web, complexity) supports presenting it
live.

Two copies of the same page:

- `diagrams/acnu-triangle.html` is the source, written as an artifact page
  fragment (title, style, markup, script; the hosting wrapper supplies the
  document skeleton).
- `diagrams/acnu-triangle.standalone.html` is the same page wrapped as a full
  HTML document, generated from the source, for opening directly in a browser
  or attaching to an email.

No build step, no external code; fonts load from Google Fonts and the page
works without them.

The page was reviewed before publication from three angles: an Opella
leadership and sponsor reading, a retailer POS and eCommerce integration
reading, and a QA and regulatory accuracy audit against the source documents.

Sources: Master Test Strategy v2.22, Retailer Integration Specification v4,
PDP Purchase Code Exchange specification v1.0, Retail Operational Playbook v5,
Certification Environment Topology paper v0.14, and the program status of
25 September 2026. Open items are shown as open; targets after September 2026
remain subject to Opella confirmation.
