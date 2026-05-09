This project is inspired from the `Data Mulling` (B) topic. It uses 1 speaker and 3 XIAO BLE nRF52840 to create a system that is able to play basic music with pitch and tempo modulation.

Each XIAO board serves a different purpose:
- Mobile node that modulate pitch via rotation. This information is sent to the base node for processing.
- Mobile node that outputs specific musical note that base node sent. It also modulates tempo depending on its closeness to the base node. This information sent to the base node for processing.
- Base node takes information from both mobile nodes and processes them using a Kalman filter. Metadata of each modulation and current musical note is sent to the GUI via Zigbee.

All the nodes will use Zephyr RTOS and communicate with BLE NUS with each other.
