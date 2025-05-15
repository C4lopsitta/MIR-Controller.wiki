
```mermaid
graph TD
    subgraph MIR Compose App
        UI["UI Layer - Jetpack Compose"]
        Preferences["Preferences Manager"]
        APIClient["API Client - MirApi.kt"]
        Viewer["3D Model Viewer"]
        Platform["Platform Layer"]
    end

    ExternalAPI["External API"] --> APIClient
    UI --> Preferences
    UI --> APIClient
    UI --> Viewer
    Platform --> UI

```
