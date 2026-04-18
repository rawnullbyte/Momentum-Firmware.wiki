# STM32WB55 Factory Provisioning Guide

Complete guide for setting up brand new STM32WB55 chips with Momentum Firmware.

## Table of Contents
1. [Quick Start](#quick-start)
2. [What You Need](#what-you-need)
3. [Complete Step-by-Step](#complete-step-by-step)
4. [Compile Firmware](#compile-firmware)
5. [Generate OTP](#generate-otp)
6. [Generate Factory Keys](#generate-factory-keys)
7. [Factory Flasher Tool](#factory-flasher-tool)
8. [Production Workflow](#production-workflow)

## Quick Start

### **Complete Setup Command:**
```bash
# 1. Program option bytes
python3 scripts/ob.py set --interface interface/cmsis-dap.cfg

# 2. Program OTP
python3 scripts/otp.py flash_all \
  --version 10 --firmware 0 --body 0 --connect 0 \
  --display erc --color black --region eu_ru \
  --name FLIP0001 --interface interface/cmsis-dap.cfg

# 3. Build firmware
./fbt firmware_package

# 4. Flash firmware
dfu-util -a 0 -s 0x08000000:leave -D build/f7/firmware.dfu
```

## What You Need

### **Hardware:**
- STM32WB55 chip (typically STM32WB55RG)
- Debug probe (ST-Link, CMSIS-DAP, or J-Link)
- 3.3V power supply
- Serial cable (for DFU flashing)

### **Software:**
- Linux/macOS/Windows with Python 3.7+
- OpenOCD (for debugger programming)
- dfu-util (for DFU flashing)
- ARM GCC toolchain (for building firmware)

### **Connections:**
```
STM32WB55 <-> Debug Probe
-----------------------------
SWDIO     -> SWDIO
SWCLK     -> SWCLK  
GND       -> GND
3.3V      -> VDD
NRST      -> NRST (optional)
```

## Complete Step-by-Step

### **Step 1: Install Tools**

```bash
# Ubuntu/Debian
sudo apt update
sudo apt install -y git python3 python3-pip openocd gcc-arm-none-eabi dfu-util

# Clone repository
git clone https://github.com/Next-Flip/Momentum-Firmware.git
cd Momentum-Firmware
git submodule update --init --recursive

# Install Python packages
pip install colorlog pyserial
```

### **Step 2: Program Option Bytes**

Option bytes control security and boot behavior. **This is critical.**

```bash
python3 scripts/ob.py set \
  --interface interface/cmsis-dap.cfg \
  --port-base 3333 \
  --ob-path scripts/ob.data
```

**Critical options set:**
- `RDP:0xAA` - Read protection level 1 (debug allowed)
- `BOR_LEV:0x4` - Brown-out reset at 2.7V
- `nBOOT0:0x1` - Boot from main flash
- `C2OPT:0x1` - Enable CPU2 (wireless coprocessor)
- `SFSA:0xD7` - Secure flash area for CPU2

### **Step 3: Program OTP (One-Time Programmable)**

OTP stores hardware identification. **Most fields can only be written once.**

```bash
python3 scripts/otp.py flash_all \
  --version 10 \           # Board version (0-10)
  --firmware 0 \           # Target firmware
  --body 0 \               # Body type
  --connect 0 \            # Interconnect type
  --display erc \          # Display type: erc or mgg
  --color black \          # Color: black, white, or transparent
  --region eu_ru \         # Region: eu_ru, us_ca_au, jp, or world
  --name FLIP0001 \        # 8 char max, alphanumeric only
  --interface interface/cmsis-dap.cfg \
  --port-base 3333
```

**OTP Structure:**
```
Address       Content
0x1FFF7000    Header (magic 0xBABE, version 0x02, timestamp)
0x1FFF7008    Board info (version, target, body, connect, display)
0x1FFF7010    Device info (color, region)
0x1FFF7018    Device name (8 chars)
```

### **Step 4: Install Wireless Coprocessor Firmware**

The STM32WB55 has two cores:
- **CPU1**: Main application (your code)
- **CPU2**: Wireless stack (BLE/Thread)

```bash
# Program FUS (Firmware Upgrade Service)
openocd -f interface/cmsis-dap.cfg -f target/stm32wbx.cfg \
  -c "program stm32wb5x_FUS_fw.bin 0x080EC000 verify reset exit"

# Program BLE stack
openocd -f interface/cmsis-dap.cfg -f target/stm32wbx.cfg \
  -c "program stm32wb5x_BLE_Stack_full_fw.bin 0x080C7000 verify reset exit"
```

**Files needed:**
- `stm32wb5x_FUS_fw.bin` - Firmware Upgrade Service
- `stm32wb5x_BLE_Stack_full_fw.bin` - BLE stack (or `_light_fw.bin`)

### **Step 5: Program Factory Keys**

The system expects 10 factory AES-256 keys in slots 1-10.

**Generate keys:**
```python
#!/usr/bin/env python3
# generate_keys.py

import secrets
import json
import base64

# Generate 10 random AES-256 keys
keys = []
for i in range(10):
    key = secrets.token_bytes(32)
    keys.append({
        'slot': i + 1,
        'key': base64.b64encode(key).decode()
    })

# Save to file
with open('factory_keys.json', 'w') as f:
    json.dump(keys, f, indent=2)

print("Generated 10 factory keys in factory_keys.json")
```

**Program keys** (requires custom tool using FUS StoreUsrKey command).

### **Step 6: Build and Flash Main Firmware**

```bash
# Build firmware
./fbt firmware_package

# Flash via DFU (recommended)
# Put device in DFU mode: Hold LEFT, press RESET, release RESET, then LEFT
dfu-util -a 0 -s 0x08000000:leave -D build/f7/firmware.dfu

# Or flash via debugger
openocd -f interface/stlink.cfg -f target/stm32wbx.cfg \
  -c "program build/f7/firmware.bin 0x08000000 verify reset exit"
```

### **Step 7: First Boot**

On first boot:
1. System verifies factory keys (slots 1-10)
2. Generates unique keys for slots 11+
3. Ready for use

## Compile Firmware

### **Quick Setup:**
```bash
# Clone repository
git clone https://github.com/Next-Flip/Momentum-Firmware.git
cd Momentum-Firmware
git submodule update --init --recursive

# Install FBT (Flipper Build Tool)
pip install ufbt

# Build firmware
./fbt firmware_package
```

### **Output Files:**
- `build/f7/firmware.bin` - Raw binary for debugger flashing
- `build/f7/firmware.dfu` - DFU file for USB flashing
- `build/f7/firmware.elf` - Debug symbols

### **Flash Methods:**

**Method 1: USB DFU (Recommended)**
```bash
# Put device in DFU mode:
# 1. Hold LEFT button
# 2. Press RESET
# 3. Release RESET, then LEFT

# Flash
dfu-util -a 0 -s 0x08000000:leave -D build/f7/firmware.dfu
```

**Method 2: Debugger (ST-Link/CMSIS-DAP)**
```bash
openocd -f interface/stlink.cfg -f target/stm32wbx.cfg \
  -c "program build/f7/firmware.bin 0x08000000 verify reset exit"
```

**Method 3: Using provided script**
```bash
python3 scripts/fwflash.py /dev/ttyACM0 build/f7/firmware.dfu
```

### **Build Options:**
```bash
# Clean build
./fbt distclean

# Build with debug symbols
./fbt firmware_debug

# Build specific application
./fbt fap_<app_name>

# Update resources
./fbt resources
```

## Generate OTP

### **What is OTP?**
One-Time Programmable memory stores hardware identification. Most fields can only be written once.

### **Quick Command:**
```bash
python3 scripts/otp.py flash_all \
  --version 10 \
  --firmware 0 \
  --body 0 \
  --connect 0 \
  --display erc \
  --color black \
  --region eu_ru \
  --name FLIP0001 \
  --interface interface/cmsis-dap.cfg
```

### **Parameters:**
- `--version 10` - Board version (0-10)
- `--firmware 0` - Target firmware
- `--body 0` - Body type
- `--connect 0` - Interconnect
- `--display erc` - Display: `erc` or `mgg`
- `--color black` - Color: `black`, `white`, or `transparent`
- `--region eu_ru` - Region: `eu_ru`, `us_ca_au`, `jp`, or `world`
- `--name FLIP0001` - 8 characters max, alphanumeric only

### **Programming Stages:**

**Stage 1 (Post-Baking):**
```bash
python3 scripts/otp.py flash_first \
  --version 10 \
  --firmware 0 \
  --body 0 \
  --connect 0 \
  --display erc \
  --interface interface/cmsis-dap.cfg
```

**Stage 2 (Final Assembly):**
```bash
python3 scripts/otp.py flash_second \
  --color black \
  --region eu_ru \
  --name FLIP0001 \
  --interface interface/cmsis-dap.cfg
```

### **Verify OTP:**
```bash
# Read OTP memory
openocd -f interface/stlink.cfg -f target/stm32wbx.cfg \
  -c "init; mdw 0x1FFF7000 8; exit"
```

## Generate Factory Keys

### **What are Factory Keys?**
10 AES-256 keys stored in CPU2 secure enclave. Required for cryptographic operations.

### **Key Requirements:**
Each key needs:
1. 256-bit AES key (32 bytes)
2. Specific IV (from `furi_hal_crypto.c`)
3. Input data for verification
4. Expected output signature

### **Generate Keys:**
```python
#!/usr/bin/env python3
# generate_keys.py

import secrets
import json
import base64

# IVs from furi_hal_crypto.c lines 44-53
ivs = [
    "99aa3e68ed8173a0eed06684998add2b",
    "96950dda77ea9f5a70ffac22e70d4a40",
    # ... 8 more IVs
]

# Input data from lines 57-66
inputs = [
    "0b258d4c7dea32023a159cba3ffe8e3d",
    "1d177314a55f67f575b816bb002633a0",
    # ... 8 more inputs
]

# Expected outputs from lines 70-79
expected = [
    "4e2f625f603f175276575c5072229904",
    "87883894601630065b55ab226d8e946c",
    # ... 8 more expected outputs
]

keys = []
for i in range(10):
    # Generate random key
    key = secrets.token_bytes(32)
    
    keys.append({
        'slot': i + 1,
        'key': base64.b64encode(key).decode(),
        'iv': ivs[i],
        'input': inputs[i],
        'expected': expected[i]
    })

# Save to file
with open('factory_keys.json', 'w') as f:
    json.dump(keys, f, indent=2)

print("Generated 10 factory keys in factory_keys.json")
```

### **Key Slots:**
- **Slots 1-10**: Factory keys (must be programmed)
- **Slots 11+**: Unique per-device keys (generated at runtime)

### **Verify Keys:**
System verifies on boot:
```c
// Check in firmware
furi_hal_crypto_enclave_verify(&keys_nb, &valid_keys_nb);
// Should return: keys_nb=10, valid_keys_nb=10
```

## Factory Flasher Tool

Professional TUI tool in `factory_flasher/` directory.

### **Installation:**
```bash
cd factory_flasher
pip install -r requirements.txt
```

### **Usage:**

**Interactive Mode:**
```bash
python3 stm32_provisioner.py
```

**With Preset:**
```bash
# Load preset and ask for modifications
python3 stm32_provisioner.py --preset presets/example.json

# Load preset and start immediately
python3 stm32_provisioner.py --preset presets/example.json --yes
```

**List serial ports:**
```bash
python3 stm32_provisioner.py --list-ports
```

### **Preset File Format:**
```json
{
  "name": "FLIP0001",
  "version": 10,
  "firmware_target": 0,
  "body": 0,
  "connect": 0,
  "display": "erc",
  "color": "black",
  "region": "eu_ru",
  "interface": "interface/cmsis-dap.cfg",
  "port_base": 3333,
  "serial_port": "/dev/ttyACM0",
  "debug_probe_serial": null,
  "wireless_stack_path": "../stm32wb5x_BLE_Stack_full_fw.bin",
  "firmware_path": "../build/f7/firmware.dfu",
  "factory_keys_path": null
}
```

### **Features:**
- Interactive TUI with dropdowns and validation
- Serial port auto-detection
- Progress tracking with live updates
- Log viewer with colored levels
- Cross-platform (Windows, Linux, macOS)
- Preset system for batch programming

## Production Workflow

### **Complete Script:**
```bash
#!/bin/bash
# setup_new_stm32.sh

SERIAL="FLIP$1"

echo "Setting up device $SERIAL"

# 1. Option bytes
python3 scripts/ob.py set --interface interface/cmsis-dap.cfg

# 2. OTP
python3 scripts/otp.py flash_all \
  --version 10 --firmware 0 --body 0 --connect 0 \
  --display erc --color black --region eu_ru \
  --name "$SERIAL" --interface interface/cmsis-dap.cfg

# 3. Wireless stack
openocd -f interface/cmsis-dap.cfg -f target/stm32wbx.cfg \
  -c "program stm32wb5x_BLE_Stack_full_fw.bin 0x080C7000 verify reset exit"

# 4. Factory keys
# python3 program_keys.py --keys factory_keys.json

# 5. Firmware
./fbt firmware_package
openocd -f interface/cmsis-dap.cfg -f target/stm32wbx.cfg \
  -c "program build/f7/firmware.bin 0x08000000 verify reset exit"

echo "Device $SERIAL ready"
```

### **Batch Programming:**
```bash
#!/bin/bash
# batch_program.sh

START_SERIAL=1001
COUNT=10

for i in $(seq 1 $COUNT); do
    SERIAL=$(printf "FLIP%04d" $((START_SERIAL + i - 1)))
    
    echo "=== Processing $SERIAL ==="
    
    # Update preset with new serial
    sed -i "s/\"name\": \".*\"/\"name\": \"$SERIAL\"/" presets/production.json
    
    # Run provisioning
    python3 factory_flasher/stm32_provisioner.py \
      --preset presets/production.json --yes
    
    if [ $? -eq 0 ]; then
        echo "✓ $SERIAL programmed successfully"
        echo "$SERIAL,OK,$(date)" >> production_log.csv
    else
        echo "✗ $SERIAL failed"
        echo "$SERIAL,FAIL,$(date)" >> production_log.csv
    fi
    
    echo "=== $SERIAL complete ==="
done

echo "Batch processing complete"
```

### **Manufacturing Stages:**

**Stage 1 (Post-Baking):**
1. Program option bytes
2. Program first OTP block (board info)
3. Install wireless stack
4. Program factory keys

**Stage 2 (FATP - Final Assembly):**
1. Program second OTP block (color/region/name)
2. Flash main firmware
3. Functional testing

## Important Notes

### **Critical:**
- **OTP is one-time programmable** - plan values carefully
- **Factory keys are required** for cryptographic operations
- **Wireless stack must be installed** for BLE functionality
- **Always verify** after programming

### **Troubleshooting:**
- **Debug probe not found**: Check USB connection, install drivers
- **Permission issues (Linux)**: `sudo usermod -aG dialout $USER`
- **OpenOCD errors**: Verify interface file and target connection
- **DFU not working**: Check device is in DFU mode (LEFT + RESET)

### **Verification Commands:**
```bash
# Check option bytes
python3 scripts/ob.py check --interface interface/cmsis-dap.cfg

# Read OTP
openocd -f interface/stlink.cfg -f target/stm32wbx.cfg \
  -c "init; mdw 0x1FFF7000 8; exit"

# Check if device boots
screen /dev/ttyACM0 115200
```

## Platform-Specific Notes

### **Windows:**
- Serial ports: `COM1`, `COM2`, etc.
- Use `interface/stlink.cfg` for ST-Link
- Install ST-Link drivers from ST website

### **Linux:**
- Serial ports: `/dev/ttyACM0`, `/dev/ttyUSB0`, etc.
- May need: `sudo usermod -aG dialout $USER`
- Use `interface/cmsis-dap.cfg` for CMSIS-DAP

### **macOS:**
- Serial ports: `/dev/tty.usbmodem*`
- Install: `brew install openocd dfu-util`

## Support

For issues:
1. Check serial output at 115200 baud
2. Verify all connections (SWD, power, ground)
3. Ensure tools are installed and in PATH
4. Check GitHub Issues or Discord

---

*This guide covers everything needed to take a brand new STM32WB55 chip and get Momentum Firmware fully running.*