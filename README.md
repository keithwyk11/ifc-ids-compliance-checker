# IFC-IDS Compliance Checker

![IFC-IDS Compliance Checker](social-preview.png)

A standalone, browser-based tool for checking an IFC model against an IDS (Information Delivery Specification) file: upload both, pick the specifications to test, and get a per-specification compliance summary with an XLSX report.

![Screenshot](screenshot.png)

## Important — please read first

**This tool provides a highly simplified demonstration of compliance checking. It performs basic text pattern matching and does not fully parse or validate IFC or IDS files according to their complex schemas.** That disclaimer is shown in the app's own interface, and it applies in full here: treat the results as a quick first-pass indication, and use dedicated, schema-aware validation tools for robust or submission-grade checking.

## The problem

A full IFC/IDS validation stack is heavy to install and run for a quick sanity check. When you just want an early indication of whether a model carries the entities, property sets, and values an IDS asks for, a lightweight browser tool that runs anywhere — with nothing to install — is useful, provided its limits are understood (see above).

## How it works

- Upload an `.ids` XML file and an `.ifc` text file. The IDS specifications are parsed and listed in a sidebar, grouped by entity, with search and group selection.
- Toggle the checks to run: Entity Type, Property Set, Property Name, Value Constraint, and an "Allow Lax Sub-Property Values" option.
- "Validate Compliance" extracts simplified entity/property records from the IFC text and compares the selected specifications against them, then renders a summary with per-specification and per-instance results.
- Optionally, "Generate Explanation" asks Google Gemini to explain failing, skipped, or unspecified specifications. This requires your own Google Gemini API key: the `apiKey` constant in the file ships as the placeholder `[REDACTED-SECRET]` — replace it with your key. The explanation is generated from a simplified prompt, not a full model analysis.
- Export the results as an XLSX report (`IFC_IDS_Compliance_Report.xlsx`).

## How to use

Open `IFC-IDS Compliance v36_ExplanationButton.html` in a browser — no installation or server is needed. Everything except the optional AI explanation works without a key.

## Version

This is v36, the current version, after more than thirty versions of iteration. The full "how it works" record and per-version history are in [CHANGELOG.md](CHANGELOG.md).

---

© Keith Wong. All rights reserved. Published for viewing only — for use or licensing, contact The BIM Catalyst.
