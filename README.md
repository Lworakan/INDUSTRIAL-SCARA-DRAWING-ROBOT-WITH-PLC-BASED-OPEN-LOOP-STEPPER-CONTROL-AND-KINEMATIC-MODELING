# write_read_pos_vel.py

Utility script to connect to a Mitsubishi FX5U PLC via Ethernet (SLMP Binary) using `rk_mcprotocol`, read 32‑bit signed position/velocity values from D registers, and write updated targets in a single batch with a trigger coil.

## Overview
- Connects to PLC: `HOST = '192.168.3.250'`, `PORT = 5007` (change to match your PLC)
- Reads signed Dwords from:  
  - D100 → Position M1  
  - D102 → Velocity M1  
  - D104 → Position M2  
  - D106 → Velocity M2
- Writes four signed Dwords in one batch starting at D100
- Triggers `M3` after write
- Reports elapsed time

## Prerequisites
- PLC: Mitsubishi FX5U (CPU Ethernet), SLMP Binary mode
- Python 3.8+
- `rk_mcprotocol` installed

Windows:
```bash
pip install dist/rk_mcprotocol-0.0.2-py3-none-any.whl
```

Raspberry Pi OS (64-bit):
```bash
pip install dist/rk_mcprotocol-0.0.2-py3-none-any.whl --break-system-packages
pip uninstall rk_mcprotocol --break-system-packages
```

## Run
```bash
python write_read_pos_vel.py
```

You will be prompted for four signed 32‑bit integers to write to D100, D102, D104, D106.

Example:
```
Enter value for D100: 10000
Enter value for D102: 250
Enter value for D104: -8000
Enter value for D106: -200
Successfully connected to 192.168.3.250:5007
All values written in one batch!
elapsed time = 0.0132
Position: 10000, Velocity: 250, Position2: -8000, Velocity2: -200
```

## What the script does
1. Open socket: `mc.open_socket(HOST, PORT)`
2. Read current signed Dwords:
   - `mc.read_sign_Dword(..., headdevice='D100', length=1, signed_type=True)` etc.
3. Prompt for four new values.
4. Batch write from `D100`:
   - `mc.write_sign_Dword(s, 'D100', [d100, d102, d104, d106], signed_type=True)`
5. Set trigger coil:
   - `mc.write_bit(s, 'M3', [1])`
6. Print elapsed time and previously read values.

## Device notes
- Signed Dword range: −2,147,483,648 to 2,147,483,647
- Ensure D100–D106 mapping aligns with your PLC program (targets/feedback)
- Confirm `M3` is the correct trigger in your ladder/structured project; pulse if needed (set then reset)

## Troubleshooting
- Connection errors: check IP/port, FX5U Ethernet settings, and SLMP Binary mode
- Read/write issues: verify device ranges and program access to D100–D106
- Incorrect values: use `signed_type=True` for signed 32‑bit data

## Example (hardcoded write)
```python
mc.write_sign_Dword(
    s, 'D100', [500, 250, -1000, -200], signed_type=True
)
mc.write_bit(s, 'M3', [1])
```
