# FastAPI mutation benchmark

Stefan Somin's controlled test of a security regression suite.

The same ten tests ran on a baseline application and a version with five deliberately inserted faults. The baseline passed all ten tests. The suite detected all five faults in the modified version.

```mermaid
flowchart LR
    T["Same ten regression tests"]
    T --> B["Baseline"] --> P["Ten tests passed"]
    T --> M["Five deliberate faults"] --> F["All five detected"]
```

The result measures how the suite handled those five faults in the test app.

[MatrixBound Demo](https://github.com/Keedz1Off/MatrixBound-demo)
