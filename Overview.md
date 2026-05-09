# System Overview
1. Pitch Modulation Node
2. Base Node
3. Speaker/Tempo Modulation Node
4. GUI

# Hardware Architecture
```mermaid
%%{ init: { "theme": "default",
            "themeVariables": { "wrap": "false" },
            "flowchart": { "markdownAutoWrap":"false",
                          "wrappingWidth": "600" }}}%%
flowchart LR
    pitch[XIAO BLE nRF52840
    Rotation via accelerometer]
    base[Base Node
    Kalman Filter on Rotation and RSSI]
    tempo[XIAO BLE nRF52840
    Tempo via RSSI to Base]
    speaker[Speaker]
    gui[Dashboard]

    pitch -->|BLE NUS| base
    tempo <-->|BLE NUS| base
    tempo -->|PWM| speaker
    base -->|Zigbee| gui
```

# Software Architecture
## Pitch Modulation Node
```mermaid
%%{ init: { "theme": "default",
            "themeVariables": { "wrap": "false" },
            "flowchart": { "markdownAutoWrap":"false",
                           "wrappingWidth": "600" }}}%%
graph TD
    A@{ shape: stadium, label: "Start" }
    B[Enable BLE]
    C[Enable BLE NUS]
    D[Broadcast connectable BLE]
    E{Did someone connect}
    F[Notify rotational information]
    G[Record current rotation]

    A --> B --> C --> D --> E
    E -->|Yes| G --> F --> G
    E -->|No| D
```

## Speaker/Tempo Modulation Node
```mermaid
%%{ init: { "theme": "default",
            "themeVariables": { "wrap": "false" },
            "flowchart": { "markdownAutoWrap":"false",
                           "wrappingWidth": "600" }}}%%
graph TD
    A@{ shape: stadium, label: "Start" }
    B[Enable BLE]
    C[Enable BLE NUS]

    D[Broadcast connectable BLE]
    E{Did someone connect}
    F[Notify RSSI]
    G[Record current RSSI]

    H[Observe connectable BLE]
    I{Able to connect}
    J[Get pitch and tempo modulations, and main frequency]
    K[Change PWM]

    A --> B --> C --> D
    C --> H

    subgraph Thread1 [Broadcaster]
    D --> E
    E -->|Yes| G --> F --> G
    E -->|No| D
    end

    subgraph Thread2 [Observer]
    H --> I
    I -->|Yes| J --> K --> J
    I -->|No| H
    end
```

## Base Node
```mermaid
%%{ init: { "theme": "default",
            "themeVariables": { "wrap": "false" },
            "flowchart": { "defaultRenderer": "elk",
                           "markdownAutoWrap":"false",
                           "wrappingWidth": "600" }}}%%
graph TD
    A@{ shape: stadium, label: "Start" }
    B[Enable BLE]
    C[Enable BLE NUS]
    L[Enable Zigbee]

    D[Broadcast connectable BLE]
    E{Did someone connect}
    F[Notify pitch and tempo modulations, and main frequency]
    G[Send pitch and tempo modulations, and main frequency over Zigbee]

    H[Observe connectable BLE]
    I{Able to connect}
    J[Get pitch and tempo modulations]
    K[Kalman filter]
    M{New data recorded}
    N[Record pitch and tempo modulations]
    P[Get pitch and tempo modulations]

    A --> L --> B --> C --> D
    C --> H

    subgraph Thread1 [Broadcaster]
    D --> E
    E -->|Yes| P --> M
    E -->|No| D
    M -->|Yes| F --> G --> P
    M -->|No| P
    end

    subgraph Thread2 [Observer]
    H --> I
    I -->|Yes| J --> K --> N
    I -->|No| H
    end
```
