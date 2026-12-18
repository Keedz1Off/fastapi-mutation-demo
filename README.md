# FastAPI mutation benchmark

Stefan Somin's controlled test of a security regression suite.

**My work.** I ran the same ten regression tests on a baseline application and a copy with five deliberately seeded faults.

**Recorded result.** Ten tests passed on the baseline. The suite detected all five faults in the modified copy.

```mermaid
flowchart LR
    T["Same ten regression tests"]
    T --> B["Baseline"] --> P["Ten tests passed"]
    T --> M["Five deliberate faults"] --> F["All five detected"]
```

The result measures how the suite handled those five faults in the test app.

[MatrixBound Demo](https://github.com/Keedz1Off/MatrixBound-demo)
