# IFC-IDS Compliance Checker — How It Works and Version History

A standalone single-file web application for checking IFC models against IDS (Information Delivery Specification) XML files. It is aimed at BIM/Revit practitioners who need a lightweight, browser-based way to compare selected IDS specifications against an uploaded IFC file. The tool solves the problem of getting a quick, simplified compliance indication without requiring a dedicated IFC/IDS parsing library, though it explicitly discloses that its checks are basic text-pattern matching rather than full schema-aware validation.

## How it works

- **Purpose and problem:** Provide a simplified IFC/IDS compliance checker that runs in a browser, allowing validation of selected IDS specifications against an IFC model and optional AI-generated explanations.
- **Inputs:** An `.ids` XML file and an `.ifc` text file selected via HTML file inputs. User selections include active specifications from the sidebar and validation toggles.
- **Key operations:**
  - Browser APIs: `FileReader.readAsText`, `DOMParser.parseFromString`, DOM methods such as `querySelector`, `querySelectorAll`, `getAttribute`, `textContent`, `localName`, `addEventListener`, `confirm`, and `setTimeout`.
  - Tailwind CSS CDN and custom CSS variables/classes.
  - SheetJS XLSX library: `XLSX.utils.json_to_sheet`, `XLSX.utils.book_new`, `XLSX.utils.book_append_sheet`, `XLSX.writeFile`.
  - Google Gemini API via `fetch` to `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.0-flash:generateContent`.
  - JavaScript functions such as `getXmlTextContent`, `escapeXml`, `parseIdsXml`, `parseIfcContent`, `validateCompliance`, `generateAiExplanation`, `performGeminiValidation`, `updateSummary`, `displayValidationResults`, and `highlightText`.
  - Regular expressions for simplified IFC entity/property matching.
- **Workflow:**
  1. User uploads `.ids` and `.ifc` files.
  2. `parseIdsXml` parses IDS specifications, applicability, property sets, property names, data types, measures, units, classifications, and value constraints into `idsParsedData`.
  3. `populateSidebar` renders selectable specifications grouped by entity with search and group checkboxes.
  4. User enables/disables validation toggles: Check Entity Type, Check Property Set, Check Property Name, Check Value Constraint, and Allow Lax Sub-Property Values.
  5. User clicks "Validate Compliance".
  6. `validateCompliance` calls `parseIfcContent` to extract simplified IFC entity records, then compares selected IDS specifications against those records using rule-based checks.
  7. Summary counts and per-specification results are rendered in the results area.
  8. User may click "Generate Explanation", which calls `generateAiExplanation` and then `performGeminiValidation` for failing/skipped/unspecified specs.
  9. User may export the results to `.xlsx` using SheetJS.
- **Outputs:** In-page compliance summary, per-specification and per-instance validation tables, optional Gemini explanation panels, and an exportable `IFC_IDS_Compliance_Report.xlsx`.

## Version history

### v1

- **Development focus:** Initial release of a basic IFC/IDS compliance checker.
- **Improvements:** Baseline file-upload UI and simplified string-based validation against hardcoded mock requirements.
- **Bugs fixed:** None shown in the evidence.

### v2

- **Development focus:** Expand mock validation from one hardcoded requirement to multiple requirements.
- **Improvements:** Replaced the single IfcWall check with an array of requirements covering IfcWall, IfcDoor, and IfcWindow properties; added loops for entity, property set, property name, and basic property value checks.
- **Bugs fixed:** None shown.

### v3

- **Development focus:** Begin real IDS XML parsing.
- **Improvements:** Added `parseIdsContent` using `DOMParser` to extract `specification`, `applicability entity name`, `requirements property`, `name`, `propertySet`, and `value simpleValue`, with fallback to mock data on parse failure.
- **Bugs fixed:** None shown.

### v4

- **Development focus:** Add user control over entity/property matching.
- **Improvements:** Introduced the "Match Properties Only" toggle and a properties-only validation branch that ignores entities and checks deduplicated property requirements.
- **Bugs fixed:** None shown.

### v5

- **Development focus:** Add lax sub-property value matching.
- **Improvements:** Added the "Match Sub-Properties (Lax Value Check)" toggle; value matching can now use simple inclusion instead of strict property-value format matching.
- **Bugs fixed:** None shown.

### v6

- **Development focus:** Expand IDS parsing and validation detail.
- **Improvements:** Added predefined type, classification, data type, and restriction checks; expanded mock data with enumeration, regex pattern, and max-exclusive restriction examples.
- **Bugs fixed:** Fixed a missing closing parenthesis in a non-compliant result message.

### v7

- **Development focus:** Add Excel export and compliance scoring.
- **Improvements:** Added SheetJS XLSX export, structured `validationResultsData`, compliance percentage display, and grouped display of parsed IDS specifications.
- **Bugs fixed:** None shown.

### v8

- **Development focus:** Add side-panel specification selection and progress feedback.
- **Improvements:** Added collapsible side panel/tree view, checkboxes for IDS elements/properties, Select All/Clear Selection, progress bar, and async validation over selected specs.
- **Bugs fixed:** None shown.

### v9

- **Development focus:** Refine side-panel and progress-bar behaviour.
- **Improvements:** Moved the progress bar inside the main validation controls; adjusted total requirement calculation for "Match Properties Only"; added predefined-type child selection handling.
- **Bugs fixed:** None shown.

### v10

- **Development focus:** Improve sidebar display defaults and parsed-spec messaging.
- **Improvements:** Sidebar entities/properties start expanded; improved property labels; added a note that the parsed specification listing includes all specifications regardless of selection.
- **Bugs fixed:** None shown.

### v11

- **Development focus:** Terminology cleanup.
- **Improvements:** Changed sidebar and message wording from "elements" to "entities".
- **Bugs fixed:** None shown.

### v12

- **Development focus:** Improve sidebar entity/property labels.
- **Improvements:** Updated the sidebar heading to "IDS Entities" and improved property checkbox labels for PSet and property name combinations.
- **Bugs fixed:** None shown.

### v13

- **Development focus:** Correct entity-name parsing.
- **Improvements:** Changed entity name extraction to read the `value` attribute rather than `textContent`.
- **Bugs fixed:** Potential parsing issue where entity names were not being extracted correctly from certain IDS XML structures.

### v14

- **Development focus:** Improve fallback sidebar labels.
- **Improvements:** Added fallback label `Entity (Specification X)` when an entity name is missing.
- **Bugs fixed:** None shown.

### v15

- **Development focus:** Add finer-grained property selection.
- **Improvements:** Increased main layout width; added nested checkboxes for property value, data type, enumeration, and pattern; updated validation counting to account for those sub-properties; added nested property UI in the sidebar.
- **Bugs fixed:** None shown.

### v16

- **Development focus:** Preserve sidebar collapse state and selected checkbox state.
- **Improvements:** Added `collapseStates` for entity/property expanded-state persistence and restored checkbox checked state on re-render.
- **Bugs fixed:** None shown.

### v17_from_v7

- **Development focus:** Roll back from the complex side-panel/tree version to the simpler v7-era architecture.
- **Improvements:** Removed the side panel, tree selection, progress bar, selection sets, and related functions; restored the simpler single-container validation path and v7-era `parseIdsContent`.
- **Bugs fixed:** None shown.

### v18_RevResults

- **Development focus:** Overhaul validation results presentation.
- **Improvements:** Introduced IfcTester-like summary styling, status badges, validation sections, expandable details, result tables, and a summary percentage bar. Added richer mock specs and updated IDS parsing for `id`, `name`, `description`, entity object, and restriction bounds.
- **Bugs fixed:** None shown.

### v19_Sidebar

- **Development focus:** Reintroduce the sidebar as a simple specification selector.
- **Improvements:** Added sidebar checkboxes filtered by specification; IDS parsing now occurs on IDS upload; moved mock fallback handling and validation selected-spec filtering.
- **Bugs fixed:** None shown.

### v20_extendedschema

- **Development focus:** Extend IDS schema parsing and sidebar metadata display.
- **Improvements:** Passed more IDS fields into UI/tooltips: spec-level `ifcVersion`, `author`, `date`; property-level `dataType`, `uri`, `cardinality`, `minOccurs`, `maxOccurs`, `measure`, `unit`, `requiredValue`, and classifications; added tooltip styling and property detail elements.
- **Bugs fixed:** None shown.

### v21_ReviseSidebar

- **Development focus:** Improve sidebar usability with search and resize.
- **Improvements:** Added draggable sidebar splitter, sidebar search, results search, highlighting, tooltip improvements, and resizing constraints.
- **Bugs fixed:** None shown.

### v22_GroupedEntity

- **Development focus:** Group sidebar specifications by IFC entity.
- **Improvements:** Added `formatValueConstraint` and entity-based grouping; added `baseName` fallback; parsed further restriction types including `xs:string`, `xs:integer`, `xs:double`, min/max length.
- **Bugs fixed:** None shown.

### v23_GroupedEntitycheckbox

- **Development focus:** Add entity-group checkbox selection.
- **Improvements:** Added entity group checkboxes that cascade to child spec checkboxes; updated global Select All behaviour.
- **Bugs fixed:** None shown.

### v24_ImprovedValueConstraint

- **Development focus:** Improve IDS value-constraint parsing for namespaced XML.
- **Improvements:** Added namespaced selectors such as `ids\:specification`, `ids\:value`, `ids\:property`; parsed `xs:string`, `xs:decimal`, `xs:boolean`, and `xs:restriction`; improved bounded/enumeration/regex representation.
- **Bugs fixed:** None shown.

### v24_ImprovedValueConstraint2

- **Development focus:** No functional change.
- **Improvements:** None — the file is byte-identical to `v24_ImprovedValueConstraint.html`.
- **Bugs fixed:** None — byte-identical duplicate.

### v25_ImprovedValueConstraint3

- **Development focus:** Major internal validation-engine rewrite.
- **Improvements:** Introduced structured `idsParsedData`, global `validationResults`, separate IDS/IFC parse functions, a new overall compliance summary with pass/fail/skipped/unspecified counts, and replaced older result-logic sections with a more systematic validation renderer.
- **Bugs fixed:** None explicitly identified.

### v25_simplifiedparsing

- **Development focus:** Simplify IFC parsing to avoid performance/accuracy issues.
- **Improvements:** Removed inefficient direct `IFCPROPERTYSINGLEVALUE` regex loops and clarified that the parser handles direct attributes only, not full PSet relationships.
- **Bugs fixed:** Addressed a prior unresponsive/incorrect IFC property parsing path.

### v26_showpassed

- **Development focus:** Improve sidebar grouping and show passed/entity details.
- **Improvements:** Added group checkboxes with indeterminate state; collapsed entity groups by default unless searching; extracted IFC GUID and name; changed the results table to show Element GUID.
- **Bugs fixed:** None shown.

### v27_elementcounter

- **Development focus:** Add per-specification element counting and richer instance results.
- **Improvements:** Expanded recognised IFC entity types to include furniture, space, and light fixture; added basic Tag extraction; added per-specification passed/failed/total element counts; searchable collapsible instance tables; Excel export with counts and instance details.
- **Bugs fixed:** None shown.

### v28_footer

- **Development focus:** Layout cleanup and footer addition.
- **Improvements:** Introduced `main-wrapper` and column layout, added a page footer with employer copyright placeholder and author name.
- **Bugs fixed:** None shown.

### v29_AI Validation

- **Development focus:** Add Gemini-based AI validation.
- **Improvements:** Added `performGeminiValidation` using the Gemini API; added a Gemini loading indicator; called AI validation for failing/unspecified instances and displayed an AI Insight column.
- **Bugs fixed:** None shown.

### v30_AI ValidationSummary

- **Development focus:** Move Gemini insight from per-instance to per-specification overall analysis.
- **Improvements:** Replaced per-instance AI calls with `geminiOverallInsight`; passed aggregated results and failure examples to Gemini; displayed a summary AI insight section rather than an instance-level column; updated Excel export accordingly.
- **Bugs fixed:** None shown.

### v31_BlankSubsUndefined

- **Development focus:** Handle undefined or blank IDS property definitions.
- **Improvements:** Added explicit skip paths for cases where the IDS property name/property set are blank or incomplete.
- **Bugs fixed:** None explicitly identified.

### v32_BugFix

- **Development focus:** Bug fixes around blank/entity-presence-only specifications.
- **Improvements:** Refined entity-presence-only validation: pass when the entity exists, fail when absent; skipped only when one of property name/property set is missing; adjusted default status and Gemini prompt handling for skipped/unspecified results.
- **Bugs fixed:** Apparent fixes for blank IDS property/spec handling and AI prompt context.

### v33_FinerControl

- **Development focus:** Add fine-grained validation toggles.
- **Improvements:** Replaced the earlier two toggles with separate toggles: Check Entity Type, Check Property Set, Check Property Name, Check Value Constraint, and Allow Lax Sub-Property Values; integrated their states into validation logic and Gemini prompt context.
- **Bugs fixed:** None shown.

### v34_AiExplanation

- **Development focus:** Clarify AI summary labelling.
- **Improvements:** Changed the AI summary heading from "AI Overall Insight" to "Explanation".
- **Bugs fixed:** None shown.

### v35_ExportXLSX

- **Development focus:** Improve Excel export detail.
- **Improvements:** Restructured export into flat instance-level rows, added `IFC Property Value Found`, `Compliance Status (Instance)`, `Reason for Status`, and Gemini insight columns; renamed the sheet to "Compliance Report".
- **Bugs fixed:** None shown.

### v36_ExplanationButton

- **Development focus:** Separate AI explanation from validation and make it on-demand.
- **Improvements:** Added a dedicated "Generate Explanation" button; `generateAiExplanation` is now triggered manually with a confirmation prompt; the AI button is disabled until validation completes; fixed a disclaimer typo from "explanantion" to "explanation".
- **Bugs fixed:** Corrected disclaimer spelling.
