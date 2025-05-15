```mermaid
graph TD
    subgraph API Client
        MirApi["MirApi.kt"]
        Routes["Routes.kt"]
    end

    subgraph UI
        App["App.kt"]
        Sample["ItemSample.kt"]
        Prefs["AppPreferences.kt"]
    end

    subgraph Platform Layer
        PlatformShared["Platform.kt"]
        PlatformAndroid["Platform.android.kt"]
        LogShared["Log.kt"]
        LogAndroid["Log.android.kt"]
    end

    subgraph 3D Model Viewer
        Model["MiR100.obj"]
        Utils["3D model utils"]
    end

    App --> MirApi
    App --> Prefs
    App --> Model
    MirApi --> Routes
    PlatformAndroid --> PlatformShared
    LogAndroid --> LogShared

```

