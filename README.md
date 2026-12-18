# FastAPI Regression Benchmark — Case Study Demo

A public benchmark of how well a FastAPI security regression suite detects deliberate faults.

## What I checked

I ran the same ten regression tests on a baseline application and a version with five faults added deliberately.

```mermaid
flowchart LR
    Checks(["Same ten regression tests"]) --- Baseline["Baseline app"]
    Checks --- Seeded["App with five seeded faults"]
    Baseline --> Pass["Ten tests pass"]
    Seeded --> Detected["All five faults detected"]
    class Checks boundary
    class Baseline normal
    class Seeded denied
    classDef boundary fill:#e0e7ff,stroke:#4f46e5,color:#111827,stroke-width:2px
    classDef normal fill:#dcfce7,stroke:#15803d,color:#14532d,stroke-width:2px
    classDef denied fill:#fce7f3,stroke:#be185d,color:#831843,stroke-width:2px
```

## Result

Ten tests passed on the baseline. The same suite detected all five seeded faults in the modified app. The result covers those five faults in the test application.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
