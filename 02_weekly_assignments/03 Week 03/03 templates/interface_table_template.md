# Interface Table Template

Create `docs/interface_table.md`.

Use this table to show how the controller and the device communicate.

# Week 03 Interface Table

| Interface | Device | Direction | Signals Used | Notes |
|---|---|---|---|---|
| I2C |  | Bidirectional | SDA, SCL |  |
| UART |  |  | TX, RX | Use this row if UART appears in diagnostics or comparison notes |
| GPIO | Status LED | Output | One digital pin | Ready or error indication |

Add or remove rows to match the actual project.