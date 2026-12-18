# FastAPI Regression Benchmark — Case Study Demo

A public benchmark of how well a FastAPI security regression suite detects deliberate faults.

## What I checked

I ran the same ten regression tests on a baseline application and a version with five faults added deliberately.

```mermaid
flowchart LR
    Tests["Same ten regression tests"] --> Baseline["Baseline"]
    Tests --> Seeded["Five seeded faults"]
    Baseline --> Pass["Ten tests pass"]
    Seeded --> Detected["All five faults detected"]
```

## Result

Ten tests passed on the baseline. The same suite detected all five seeded faults in the modified app. The result covers those five faults in the test application.

[MatrixBound Case Study Demos](https://github.com/Keedz1Off/MatrixBound-demo)
