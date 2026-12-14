



# Plant Disease Information System

A collaborative multi-module web and CLI system for identifying crop diseases, browsing symptoms and treatments, and documenting test cases. Built using a 4-branch Git workflow with independent feature development and integration into `main`.

---

## Repository Structure

```text
plant-disease-information-system/
├── README.md
├── 01-frontend-ui/
│   ├── README.md
│   ├── index.html          # Interactive disease search interface
│   └── style.css           # Responsive card layout and styling
├── 02-disease-database/
│   ├── README.md
│   └── diseases.json       # Structured crop disease dataset (Tomato, Potato, Rice)
├── 03-detection-logic/
│   ├── README.md
│   └── diagnose.py         # Python symptom-to-disease matching script
└── 04-docs-and-testing/
    ├── README.md
    └── TEST_CASES.md       # System documentation and verification test cases
