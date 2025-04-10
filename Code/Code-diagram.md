
All our code is in MIR-Controller/composeApp/src/commonMain/kotlin

```mermaid

flowchart TD
subgraph "Shared Module"
	S["Shared Module\n(business logic, API, UI components)"]:::shared
end

subgraph "Android Module"
	A1["Android UI\n(MainActivity.kt)"]:::android
	A2["Android Platform\n(Platform.android.kt)"]:::android
end

subgraph "iOS Module"
	I1["iOS Kotlin Code\n(App.ios.kt, MainViewController.kt, Platform.ios.kt)"]:::ios
	subgraph "Native iOS (Swift)"
		I2["Native Swift App\n(iosApp)"]:::ios
		I3["iOS Config\n(iosApp/Configuration/Config.xcconfig)"]:::ios
	end
end

subgraph "Desktop Module"
	D["Desktop Module\n(App.desktop.kt, main.kt, Platform.jvm.kt)"]:::desktop
end

subgraph "Build & Configuration"
	B["Gradle Build Scripts\n(build.gradle.kts, settings.gradle.kts, gradle config files)"]:::build
end

%% Relationships
A1 -->|"uses"| S
A2 -->|"integrates"| S

I1 -->|"consumes"| S
I2 -->|"bridges"| I1
I3 -->|"configures"| I2

D -->|"invokes"| S

B -->|"builds"| S
B -->|"builds"| A1
B -->|"builds"| I1
B -->|"builds"| D
B -->|"configures"| I3

%% Click Events
click S "https://github.com/c4lopsitta/mir-controller/tree/main/composeApp/src/commonMain"
click A1 "https://github.com/c4lopsitta/mir-controller/blob/main/dev/robaldo/mir/MainActivity.kt"
click A2 "https://github.com/c4lopsitta/mir-controller/blob/main/dev/robaldo/mir/Platform.android.kt"
click I1 "https://github.com/c4lopsitta/mir-controller/tree/main/composeApp/src/iosMain"
click I2 "https://github.com/c4lopsitta/mir-controller/tree/main/iosApp"
click I3 "https://github.com/c4lopsitta/mir-controller/blob/main/iosApp/Configuration/Config.xcconfig"
click D "https://github.com/c4lopsitta/mir-controller/tree/main/composeApp/src/desktopMain"
click B "https://github.com/c4lopsitta/mir-controller/blob/main/build.gradle.kts"

%% Styles
classDef shared fill:#bbf,stroke:#333,stroke-width:2px;
classDef android fill:#afa,stroke:#333,stroke-width:2px;
classDef ios fill:#faa,stroke:#333,stroke-width:2px;
classDef desktop fill:#ffa,stroke:#333,stroke-width:2px;
classDef build fill:#ddd,stroke:#333,stroke-width:2px;


```

## File used:
- [[MirApi|api/MirApi]]
- [[Routes|definitions/Routes]]
- [[BatteryStatus|enums/BatteryStatus]]
- [[BotBadgeStatus|enums/BotBadgeStatus]]
