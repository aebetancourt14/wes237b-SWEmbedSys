# WES237B — Software for Embedded Systems

Coursework, labs, and write-ups for WES237B, running on a Qualcomm RB3 Gen 2
Vision Development Kit (QCS6490).

Code and write-ups are kept separate: starter code +  implementations live
under `code/`, and the corresponding report for each assignment (results,
screenshots, troubleshooting) lives under `docs/`.

## Index

| # | Assignment | Topics | Code | Report | Status |
|---|------------|--------|------|--------|--------|
| 1 | Assignment 1 | RB3 setup · OpenCL device query · Raytracer (sequential vs. parallel) · Huffman encoding · Vector addition | [code/assignment-1/](code/assignment-1/) | [docs/assignment-1/REPORT.md](docs/assignment-1/REPORT.md) | 🚧 In progress |
| 2 | Assignment 2 | — | — | — | ⬜ Not started |


## Repo Structure
```
wes237b-SWEmbedSys/
├── README.md                      <- over view course-level index
├── docs/
│   ├── _template/
│   │   └── REPORT.md              <- this is lab report write-up template
│   ├── assignment-1/
│   │   ├── REPORT.md              <- write-up: setup, results, troubleshooting
│   │   └── report-images/         <- your screenshots/photos for REPORT.md
│   └── assignment-2/
│       └── ...
└── code/
    ├── assignment-1/               <- code implementation for assignments 
    │   ├── lab/
    │   └── homework/
    └── assignment-2/
        └── ...
```
## Environment

- **board:** Qualcomm RB3 Gen 2 (QCS6490), Ubuntu-based image
- **access:** SSH via PuTTY (`192.168.0.32`, key-based authorization) and serial/UART over USB micro as fallback
- **machine:** Windows 10, VS Code, Git Bash integrated terminal
- **GitHub:** [aebetancourt14](https://github.com/aebetancourt14)

## How I Maintain This Repo

1. Unzip/copy new assignment starter code into `code/assignment-x/`.
2. Copy `docs/_template/REPORT.md` into a new `docs/assignment-x/REPORT.md`,
   and create a matching `docs/assignment-N/report-images/` folder.
3. Drop screenshots into `report-images/` as I go — named descriptively
   (e.g. `device-query-output.png`, `ssh-passphrase-fix.png`).
4. Fill in each section of `REPORT.md` right after finishing that part of the
   lab/homework, while the troubleshooting is still fresh.
5. Update the Index table above with the new row and mark status.
