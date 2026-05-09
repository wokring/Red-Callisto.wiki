The system uses 2 wireless communication protocols:
1. BLE communication between all embedded nodes via NUS.
2. Zigbee communication between base node and GUI.

## Message Protocol Diagram
```mermaid
sequenceDiagram
    participant pitch as Pitch Modulation Node
    participant base as Base Node
    participant tempo as Tempo Modulation Node
    participant speaker as Speaker
    participant gui as GUI

    base->>gui: Pitch and tempo modulation, and main frequency
    pitch->>base: Rotation information
    tempo->>base: RSSI information
    tempo->>speaker: PWM
```
