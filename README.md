# 8086 Parking Lot Ticketing & Fee Calculator

## 👥 Members

| Name | Role / Contribution |
| :--- | :--- |
| Antolin, Anicah Kim | *(e.g., Lead Developer / Checkout & Fee Logic)* |
|Bon, Armon Andrei  | *(e.g., Vehicle Entry & Slot Map Subroutines)* |
| Montales, Mitch  | *(e.g., Search, Reporting & Documentation)* |

---

A console-based Parking Lot Ticketing & Fee Calculator written in **Intel 8086 Assembly Language** for the **emu8086 Microprocessor Emulator**. This system manages vehicle entries, slot occupancy, vehicle classification rates, elapsed parking duration calculations, overnight surcharges, and daily revenue reporting entirely in memory using low-level x86 instructions and DOS/BIOS interrupts.

## Table of Contents

- [Members](#-members)
- [Features](#-features)
- [Rate & Fee Structure](#-rate--fee-structure)
- [Data Structures (Memory Layout)](#-data-structures-memory-layout)
- [How to Run](#-how-to-run)
- [Sample Console Outputs](#-sample-console-outputs)
- [Submission Requirements](#-submission-requirements)

## Features

The program runs a continuous main menu supporting the following operations:

1. **Log Vehicle Entry (Issue Parking Ticket)**
   - Verifies available capacity (maximum of 10 slots) and rejects entry if the lot is full.
   - Uses a **First-Empty Search** algorithm (`TICKET_IDS[DI] == 0`) to immediately reuse vacated slots.
   - Captures Ticket ID (4-digit integer `1001-9999`), Plate Number/Owner (up to 11–12 characters), Vehicle Type, and Entry Hour (`0-23`).
   - Validates against duplicate active Ticket IDs and invalid hour inputs.

2. **Process Vehicle Exit & Fee Calculation (Checkout)**
   - Looks up an active parked vehicle by Ticket ID and prompts for the Exit Hour (`0-23`).
   - Calculates elapsed hours for both same-day and overnight stays.
   - Generates a detailed parking receipt, frees the slot, decrements occupancy, and adds the fee to daily revenue.

3. **View Live Parking Lot Slot Map & Occupancy**
   - Displays all 10 slots (`Slot 01` to `Slot 10`), showing `[VACANT]` or `[OCCUPIED]` status along with Ticket ID, Plate Number, Vehicle Type, and Entry Hour.

4. **Search Parked Vehicle**
   - Searches by Ticket ID and displays the assigned slot, vehicle type, entry time, and current status without checking the vehicle out.

5. **View Daily Parking Summary Report**
   - Shows current lot occupancy (`X/10`), total vehicles served today, breakdown by vehicle category (Motorcycles, Sedans, SUVs), and Total Daily Revenue.

6. **Exit Program**
   - Cleanly terminates execution and returns control to DOS (`INT 21h, AH=4Ch`).

## Rate & Fee Structure

| Vehicle Type | Selection Code | Hourly Rate |
| :--- | :--- | :--- |
| **Motorcycle** | `1` | 30 / hr |
| **Sedan / Car** | `2` | 50 / hr |
| **SUV / Van** | `3` | 80 / hr |

### Duration & Surcharge Rules

- **Same-Day Stay** ($\text{Exit Hour} \ge \text{Entry Hour}$):
  $$\text{Elapsed Hours} = \text{Exit Hour} - \text{Entry Hour}$$
  *(Minimum charge of 1 hour if elapsed time is 0)*

- **Overnight Stay** ($\text{Exit Hour} < \text{Entry Hour}$):
  $$\text{Elapsed Hours} = (24 - \text{Entry Hour}) + \text{Exit Hour}$$

- **Overnight / Extended Stay Surcharge**:
  A flat surcharge of **150** is added if $\text{Elapsed Hours} > 8$ OR if the vehicle stayed overnight.

- **Total Fee**:
  $$\text{Total Fee} = (\text{Elapsed Hours} \times \text{Hourly Rate}) + \text{Surcharge}$$

## Data Structures 

All records are stored in the `.DATA` segment using parallel arrays indexed `0–9` (corresponding to Slots `1–10`):

| Array / Variable | Definition | Purpose |
| :--- | :--- | :--- |
| `TICKET_IDS` | `DW 10 DUP(0)` | Stores active 16-bit Ticket IDs (`0` = vacant slot) |
| `PLATE_STRS` | `DB 120 DUP('$')` | 10 slots $\times$ 12 bytes each (`Index * 12` offset) |
| `VEH_TYPE` | `DB 10 DUP(0)` | Vehicle category (`1` = Moto, `2` = Sedan, `3` = SUV) |
| `ENTRY_HOUR` | `DB 10 DUP(0)` | 24-hour entry timestamp (`0–23`) |
| `HOURLY_RATES` | `DW 30, 50, 80` | Lookup table for Motorcycle, Sedan, and SUV rates |
| `SLOT_MASK` | `DW 0` | Optional 16-bit bitmask (Bits `0–9`) tracking occupancy |
| `TOTAL_REVENUE` | `DW 0` | Accumulator for total daily parking fees (`0–65535`) |

## How to Run

1. Open **emu8086 Microprocessor Emulator**.
2. Load the `.asm` source file into the editor.
3. Click **Emulate** (or press `F5`) to assemble and open the emulator window.
4. Click **Run** to launch the console interface.
5. Follow the on-screen menu prompts (`1`–`6`).

## Sample Console Outputs

### 1. Vehicle Entry

```text
==================================================
      8086 PARKING TICKETING & FEE SYSTEM
==================================================
[1] Log Vehicle Entry (Issue Ticket)
[2] Process Vehicle Exit & Fee Checkout
[3] View Live Parking Slot Map
[4] Search Parked Vehicle by Ticket ID
[5] View Daily Parking Summary
[6] Exit Program
--------------------------------------------------
Enter Choice: 1

Enter Ticket ID (1001-9999): 4001
Enter Plate Number (Max 11 chars): ABC-1234
Select Vehicle Type [1-Moto, 2-Sedan, 3-SUV]: 2
Enter Entry Hour (0-23): 9
[OK] Ticket 4001 issued. Assigned to Slot 1.
```

### 2. Checkout (Overnight Stay Example)

```text
Enter Choice: 2
Enter Ticket ID (1001-9999): 4002
Slot: 2 Plate: XYZ-9876 | Type: SUV | Entry: 22:00
Enter Exit Hour (0-23): 4

                 PARKING RECEIPT
Ticket ID       : 4002
Plate Number    : XYZ-9876
Vehicle Type    : SUV (80/hr)
Duration        : 6 hrs (Overnight)
Base Parking Fee: 480 (6 hrs x 80)
Overnight Fee   : 150
TOTAL FEE DUE   : 630
==================================================
[OK] Checkout complete. Slot 2 is now VACANT.
```

### 3. Live Parking Lot Slot Map

```text
===========================================================
                 LIVE PARKING LOT SLOT MAP
===========================================================
SLOT  STATUS      TICKET   PLATE      TYPE    ENTRY
01    [OCCUPIED]  4003     MTO-551    Moto    11:00
02    [VACANT]
03    [OCCUPIED]  4004     DEF-7788   Sedan   13:00
...
10    [VACANT]
===========================================================
```

## 📦 Submission Requirements

Package the following into `Lastname_Firstname_Parking8086.zip`:

- **Source Code (`.asm`)**: Cleanly formatted, modular, and thoroughly commented.
- **Technical Documentation (`.pdf`)**:
  - System Flowchart (main menu and subroutines).
  - Sample Test Cases (emu8086 screenshots for entry, same-day & overnight checkout, full-lot rejection, and live slot map).
