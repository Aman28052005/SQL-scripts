# Vehicle Trip Extraction & Preparation Pipeline

This document captures **everything implemented and verified so far** to extract, clean, and prepare vehicle trip data from a **messy, non-tabular Excel report**. You can store this as `vehicle_trip_extraction_pipeline.md`.

---

## Overview

**Input**: A business report saved as an Excel workbook (`.xlsx`) that contains repeated sections with:
- Service No
- Vehicle No
- Travel Date
- Followed by a bookings table

**Problem**: The file is not a clean table. Metadata is embedded as text and repeats multiple times in the same sheet.

**Goal (achieved so far)**:
- Extract **all** trip-level records (Service No, Vehicle No, Travel Date)
- Clean and standardize values
- Sort data exactly like Excel (vehicle-wise, date-wise)

**Current Output**:
- `248 rows × 3 columns`
- Clean, sorted, ready for indexing & pairing logic

---

## Step 1 — Read the Excel file as RAW (no headers)

**Why**: The report contains titles, metadata, and repeated tables. We must read it exactly as-is.

```python
import pandas as pd

file_path = r"C:\Users\amanb\Downloads\Bus Service Collection Report Detailed Data January 2026 22-1769081119.xlsx"

raw = pd.read_excel(file_path, header=None)
raw.head(10)
```

**Result**:
- Visible title rows
- Metadata rows (Service / Vehicle / Date)
- Bookings tables
- Repeated blocks throughout the sheet

---

## Step 2 — Extract ALL trip metadata blocks

**Why**: Each trip is defined by a metadata row, not by booking rows. Metadata repeats multiple times in the same file.

**Approach**:
- Scan row by row
- Inspect every cell as text
- When `Service No`, `Vehicle No`, and `Travel Date` appear together in a row, capture one trip

```python
trips = []

for _, row in raw.iterrows():
    service_no = None
    vehicle_no = None
    travel_date = None

    for cell in row:
        if isinstance(cell, str):
            text = cell.lower()

            if "service no" in text:
                service_no = cell.split(":")[-1].strip()

            elif "vehicle no" in text:
                vehicle_no = cell.split(":")[-1].strip()

            elif "travel date" in text:
                travel_date = pd.to_datetime(
                    cell.split(":")[-1].strip(),
                    dayfirst=True,
                    errors="coerce"
                )

    if service_no and vehicle_no and not pd.isna(travel_date):
        trips.append({
            "service_no": service_no,
            "vehicle_no": vehicle_no,
            "travel_date": travel_date
        })

trips_df = pd.DataFrame(trips)
trips_df
```

**Result**:
- All trips extracted from a single file
- Shape: `248 × 3`

---

## Step 3 — Clean & standardize extracted data

**Why**:
- Vehicle numbers may contain inconsistent spacing
- Dates should be normalized
- Duplicates (if any) must be removed before logic

```python
clean_df = trips_df.copy()

# Clean service_no
clean_df["service_no"] = (
    clean_df["service_no"]
    .astype(str)
    .str.strip()
)

# Clean vehicle_no (normalize spacing)
clean_df["vehicle_no"] = (
    clean_df["vehicle_no"]
    .astype(str)
    .str.replace(r"\s+", " ", regex=True)
    .str.strip()
)

# Normalize date
clean_df["travel_date"] = pd.to_datetime(
    clean_df["travel_date"],
    errors="coerce"
).dt.date

# Remove duplicates
clean_df = clean_df.drop_duplicates(
    subset=["service_no", "vehicle_no", "travel_date"]
).reset_index(drop=True)

clean_df.head(), clean_df.shape
```

**Result**:
- Clean and consistent dataset
- Shape remains `248 × 3`

---

## Step 4 — Sort data exactly like Excel

**Excel logic replicated**:
- Vehicle No → **DESC** (Z → A)
- Travel Date → **ASC** (oldest → newest within vehicle)

```python
sorted_df = clean_df.sort_values(
    by=["vehicle_no", "travel_date"],
    ascending=[False, True]
).reset_index(drop=True)

sorted_df.head(10), sorted_df.tail(10)
```

**Result**:
- Vehicle-wise grouping
- Chronological order within each vehicle
- Matches Excel manual workflow exactly

---

## Current State (Verified)

The dataset is now:

| Column | Description |
|------|------------|
| `service_no` | Route / service name |
| `vehicle_no` | Vehicle identifier |
| `travel_date` | Journey date |

- Rows: **248**
- Clean
- Sorted
- Fully automated



## Next Steps (Not implemented yet)

When continuing, the next logical steps are:
1. Trip indexing per vehicle (Excel `COUNTIFS` equivalent)
2. OUT / RETURN classification
3. Return date derivation
4. SQL / automation integration

---

**Status**: ✅ Stable & verified up to sorting s

## Step 5 — Trip Indexing (Excel COUNTIFS Logic)

**Why**:
To replicate the Excel formula:
```
=COUNTIFS($B$2:B2, B2)
```
We need a running counter **per vehicle**, ordered by travel date.

```python
indexed_df = sorted_df.copy()

indexed_df["trip_index"] = (
    indexed_df
    .groupby("vehicle_no")
    .cumcount() + 1
)

indexed_df.head(10)
```

**Result**:
- Each vehicle starts from `1`
- Trips increment sequentially
- Fully equivalent to Excel COUNTIFS

---

## Step 6 — OUT / RETURN Classification

**Logic**:
- Odd `trip_index` → **OUT**
- Even `trip_index` → **RETURN**

```python
paired_df = indexed_df.copy()

paired_df["trip_type"] = paired_df["trip_index"].apply(
    lambda x: "OUT" if x % 2 == 1 else "RETURN"
)

paired_df.head(10)
```

**Result**:
- Clean alternation: OUT → RETURN → OUT → RETURN
- Vehicle-wise consistency maintained

---

## Step 7 — Return Date Derivation (Final Goal)

**Goal**:
> If a vehicle goes OUT on a given date, find the date when it returned.

**Logic**:
- For each vehicle, the return date of an **OUT** trip is the **next trip’s travel date**
- RETURN rows do not carry a return date

```python
final_df = paired_df.copy()

final_df["return_date"] = (
    final_df
    .groupby("vehicle_no")["travel_date"]
    .shift(-1)
)

# Keep return_date only for OUT trips
final_df.loc[final_df["trip_type"] != "OUT", "return_date"] = None

final_df.head(10)
```

**Important Note**:
- If an OUT trip is the **last available record** for a vehicle, `return_date` will be `NaN`
- This correctly indicates **pending or missing return data**

---

## Final Output Schema

| Column | Description |
|------|------------|
| `service_no` | Service / route name |
| `vehicle_no` | Vehicle identifier |
| `travel_date` | OUT or RETURN travel date |
| `trip_index` | Sequential trip number per vehicle |
| `trip_type` | OUT or RETURN |
| `return_date` | Date of return (only for OUT trips) |

**Rows**: 248 (unchanged)

---
### Now export to Excel 
final_df.to_excel(
    "vehicle_trip_return_pairs.xlsx",
    index=False,
    sheet_name="Trip_Return_Pairs"
)
### check current working directory

import os
os.getcwd()



## Final Status

✅ Fully automated trip pairing logic

- No dependency on from/to locations
- Based purely on **vehicle number + date order**
- Excel logic successfully migrated to Python
- Handles real-world messy report formats

This completes the pipeline end-to-end.

### Step 8 — Build Human-Readable OUT → RETURN Service Pairs (Visualization Layer)
Why this step exists (very important)
Up to Step 7, the logic is technically correct but hard to read:
Too many repeated rows
Same service appearing many times
Pairing is implicit, not obvious
- Business requirement:
For each vehicle, clearly show distinct OUT–RETURN service pairs, like a human would identify by eye in Excel.
- Target:
One row = one logical trip pair
OUT service ≠ RETURN service
Easy to understand for non-technical users
### Step 8.1 — Prepare minimal readable trip view
- We only need:
Vehicle
Date
Trip type
Service name

code:-
trip_view = final_df[
    ["vehicle_no", "travel_date", "trip_type", "service_no"]
].sort_values(
    ["vehicle_no", "travel_date"]
).reset_index(drop=True)

trip_view.head(15)
 
- Result:Clean chronological sequence per vehicle
OUT and RETURN clearly alternating

### Step 8.2 — Convert sequential trips into OUT → RETURN pairs

Core logic:
OUT row starts a pair
Next RETURN row completes the pair
Dates come from consecutive rows
Service names must be preserved exactly

code:- 
pairs = []

for vehicle, g in trip_view.groupby("vehicle_no"):
    g = g.reset_index(drop=True)

    i = 0
    while i < len(g) - 1:
        current = g.loc[i]
        next_row = g.loc[i + 1]

        if current["trip_type"] == "OUT" and next_row["trip_type"] == "RETURN":
            pairs.append({
                "vehicle_no": vehicle,
                "out_service": current["service_no"],
                "return_service": next_row["service_no"],
                "out_date": current["travel_date"],
                "return_date": next_row["travel_date"]
            })
            i += 2
        else:
            i += 1

### Step 8.3 — Create DataFrame of service pairs

pairs_df = pd.DataFrame(pairs)
pairs_df.head()

### Step 9 — Remove duplicate service pairs (key requirement)
Problem found
Same service pair can repeat many times for a vehicle (daily operations).
Business rule
Show distinct service pairs only per vehicle.

### Step 9.1 — Create a symmetric service pair key
This ensures:(A → B) and (B → A) are treated as the same logical pair

code :- 
pairs_df["pair_key"] = pairs_df.apply(
    lambda r: tuple(sorted([r["out_service"], r["return_service"]])),
    axis=1
)

### Step 9.2 — Keep first occurrence of each distinct pair
code:- 
distinct_pairs_df = (
    pairs_df
    .drop_duplicates(subset=["vehicle_no", "pair_key"])
    .reset_index(drop=True)
)

distinct_pairs_df

Final Output (Business-Friendly View)
Schema
Column	                                       Meaning
vehicle_no	                              Vehicle identifier
out_service                        	Service when vehicle went OUT
return_service	                    Service when vehicle RETURNED
out_date	                                 OUT date
return_date	                                RETURN date
pair_key	                         Internal deduplication key

### Step 10 — Export Final Distinct Service Pairs to Excel
distinct_pairs_df.to_excel(
    "vehicle_distinct_service_pairs.xlsx",
    index=False,
    sheet_name="Distinct_Service_Pairs"
)

### Full script 


import pandas as pd
import os

# =========================================================
# CONFIG
# =========================================================
file_path = r"C:\Users\amanb\Downloads\Bus Service Collection Report Detailed Data January 2026 22-1769081119.xlsx"

output_trip_pairs = "vehicle_trip_return_pairs.xlsx"
output_distinct_pairs = "vehicle_distinct_service_pairs.xlsx"

# =========================================================
# STEP 1 — READ EXCEL AS RAW (NO HEADERS)
# =========================================================
raw = pd.read_excel(file_path, header=None)

# =========================================================
# STEP 2 — EXTRACT ALL TRIP METADATA BLOCKS
# =========================================================
trips = []

for _, row in raw.iterrows():
    service_no = None
    vehicle_no = None
    travel_date = None

    for cell in row:
        if isinstance(cell, str):
            text = cell.lower()

            if "service no" in text:
                service_no = cell.split(":")[-1].strip()

            elif "vehicle no" in text:
                vehicle_no = cell.split(":")[-1].strip()

            elif "travel date" in text:
                travel_date = pd.to_datetime(
                    cell.split(":")[-1].strip(),
                    dayfirst=True,
                    errors="coerce"
                )

    if service_no and vehicle_no and not pd.isna(travel_date):
        trips.append({
            "service_no": service_no,
            "vehicle_no": vehicle_no,
            "travel_date": travel_date
        })

trips_df = pd.DataFrame(trips)

# =========================================================
# STEP 3 — CLEAN & STANDARDIZE DATA
# =========================================================
clean_df = trips_df.copy()

clean_df["service_no"] = clean_df["service_no"].astype(str).str.strip()

clean_df["vehicle_no"] = (
    clean_df["vehicle_no"]
    .astype(str)
    .str.replace(r"\s+", " ", regex=True)
    .str.strip()
)

clean_df["travel_date"] = pd.to_datetime(
    clean_df["travel_date"],
    errors="coerce"
).dt.date

clean_df = clean_df.drop_duplicates(
    subset=["service_no", "vehicle_no", "travel_date"]
).reset_index(drop=True)

# =========================================================
# STEP 4 — SORT LIKE EXCEL
# Vehicle DESC, Date ASC
# =========================================================
sorted_df = clean_df.sort_values(
    by=["vehicle_no", "travel_date"],
    ascending=[False, True]
).reset_index(drop=True)

# =========================================================
# STEP 5 — TRIP INDEXING (COUNTIFS EQUIVALENT)
# =========================================================
sorted_df["trip_index"] = (
    sorted_df
    .groupby("vehicle_no")
    .cumcount() + 1
)

# =========================================================
# STEP 6 — OUT / RETURN CLASSIFICATION
# =========================================================
sorted_df["trip_type"] = sorted_df["trip_index"].apply(
    lambda x: "OUT" if x % 2 == 1 else "RETURN"
)

# =========================================================
# STEP 7 — RETURN DATE DERIVATION
# =========================================================
sorted_df["return_date"] = (
    sorted_df
    .groupby("vehicle_no")["travel_date"]
    .shift(-1)
)

sorted_df.loc[
    sorted_df["trip_type"] != "OUT",
    "return_date"
] = None

final_df = sorted_df.copy()

# =========================================================
# STEP 8 — BUILD HUMAN-READABLE OUT → RETURN PAIRS
# =========================================================
trip_view = final_df[
    ["vehicle_no", "travel_date", "trip_type", "service_no"]
].sort_values(
    ["vehicle_no", "travel_date"]
).reset_index(drop=True)

pairs = []

for vehicle, g in trip_view.groupby("vehicle_no"):
    g = g.reset_index(drop=True)
    i = 0

    while i < len(g) - 1:
        current = g.loc[i]
        next_row = g.loc[i + 1]

        if current["trip_type"] == "OUT" and next_row["trip_type"] == "RETURN":
            pairs.append({
                "vehicle_no": vehicle,
                "out_service": current["service_no"],
                "return_service": next_row["service_no"],
                "out_date": current["travel_date"],
                "return_date": next_row["travel_date"]
            })
            i += 2
        else:
            i += 1

pairs_df = pd.DataFrame(pairs)

# =========================================================
# STEP 9 — REMOVE DUPLICATE SERVICE PAIRS (SYMMETRIC)
# =========================================================
pairs_df["pair_key"] = pairs_df.apply(
    lambda r: tuple(sorted([r["out_service"], r["return_service"]])),
    axis=1
)

distinct_pairs_df = (
    pairs_df
    .drop_duplicates(subset=["vehicle_no", "pair_key"])
    .reset_index(drop=True)
)

# =========================================================
# STEP 10 — EXPORT TO EXCEL
# =========================================================
final_df.to_excel(
    output_trip_pairs,
    index=False,
    sheet_name="Trip_Return_Pairs"
)

distinct_pairs_df.to_excel(
    output_distinct_pairs,
    index=False,
    sheet_name="Distinct_Service_Pairs"
)

print("✅ Pipeline completed successfully")
print(f"Trip-level output     : {output_trip_pairs}")
print(f"Distinct service pairs: {output_distinct_pairs}")
print("📁 Working directory  :", os.getcwd())





import pandas as pd
import re
from openpyxl import Workbook

# =========================================================
# CONFIG
# =========================================================
file_path = r"C:\Users\amanb\OneDrive\Desktop\DATA Route.xlsx"
output_file = r"C:\Users\amanb\vehicle_distinct_pairs_with_dates.xlsx"

# =========================================================
# STEP 1 — READ RAW FILE
# =========================================================
raw = pd.read_excel(file_path, header=None)

# =========================================================
# STEP 2 — EXTRACT service_no, vehicle_no, travel_date
# =========================================================
records = []
current = {}

for i in range(len(raw)):
    row = raw.iloc[i]

    for cell in row:
        if isinstance(cell, str):
            text = cell.lower()

            if "service no" in text:
                current["service_no"] = cell.split(":")[-1].strip()

            elif "vehicle no" in text:
                current["vehicle_no"] = cell.split(":")[-1].strip()

            elif "travel date" in text:
                current["travel_date"] = pd.to_datetime(
                    cell.split(":")[-1].strip(),
                    dayfirst=True,
                    errors="coerce"
                )

    if (
        "service_no" in current and
        "vehicle_no" in current and
        "travel_date" in current
    ):
        records.append({
            "service_no": current["service_no"],
            "vehicle_no": current["vehicle_no"],
            "travel_date": current["travel_date"]
        })
        current = {}

df = pd.DataFrame(records)

# Remove blank vehicles
df = df[
    df["vehicle_no"].notna() &
    (df["vehicle_no"].astype(str).str.strip() != "")
].copy()

df["travel_date"] = pd.to_datetime(df["travel_date"])
df = df.sort_values(["vehicle_no", "travel_date"]).reset_index(drop=True)

# =========================================================
# STEP 3 — NORMALIZE CITY CODES
# =========================================================
CITY_MAP = {
    "MRJ": "MIRAJ",
    "MIRJ": "MIRAJ",
    "KLP": "KOLHAPUR",
    "KLPR": "KOLHAPUR",
    "GOA": "GOA",
    "BDLPR": "BADLAPUR",
    "BDPUR": "BADLAPUR",
    "MUM": "MUMBAI",
    "MUMBAI": "MUMBAI",
}

def normalize_city(code):
    code = code.upper().strip()
    return CITY_MAP.get(code, code)

def extract_route(service):
    cleaned = re.sub(r"[-_]", " ", service)
    parts = cleaned.split()
    if len(parts) >= 2:
        start = normalize_city(parts[0])
        end = normalize_city(parts[-1])
        return start, end
    return None, None

df[["start_city", "end_city"]] = df["service_no"].apply(
    lambda x: pd.Series(extract_route(x))
)

# =========================================================
# STEP 4 — CORRECT PAIRING LOGIC
# =========================================================
distinct_pairs = []

for vehicle, group in df.groupby("vehicle_no"):

    group = group.sort_values("travel_date").reset_index(drop=True)
    used = set()

    for i in range(len(group)):

        if i in used:
            continue

        out_trip = group.loc[i]
        candidates = []

        for j in range(i + 1, len(group)):

            if j in used:
                continue

            ret_trip = group.loc[j]

            if out_trip["service_no"] == ret_trip["service_no"]:
                continue

            if (
                out_trip["start_city"] == ret_trip["end_city"] and
                out_trip["end_city"] == ret_trip["start_city"]
            ):

                gap = (ret_trip["travel_date"] - out_trip["travel_date"]).days
                if gap >= 0:
                    candidates.append((j, gap))

        if candidates:

            best_j, best_gap = min(candidates, key=lambda x: x[1])
            ret_trip = group.loc[best_j]

            pair_type = "NORMAL" if best_gap <= 1 else "CONTRACT"

            distinct_pairs.append([
                vehicle,
                out_trip["service_no"],
                out_trip["travel_date"].date(),
                ret_trip["service_no"],
                ret_trip["travel_date"].date(),
                f'{out_trip["start_city"]} → {out_trip["end_city"]}',
                pair_type
            ])

            used.add(i)
            used.add(best_j)

        else:
            distinct_pairs.append([
                vehicle,
                out_trip["service_no"],
                out_trip["travel_date"].date(),
                None,
                None,
                f'{out_trip["start_city"]} → {out_trip["end_city"]}',
                "CONTRACT"
            ])

            used.add(i)

# =========================================================
# REMOVE SYMMETRIC DUPLICATES
# =========================================================
unique_pairs = {}
for row in distinct_pairs:
    vehicle, out_s, out_d, ret_s, ret_d, route, ptype = row
    key = tuple(sorted([out_s, ret_s if ret_s else "NO_RETURN"]))
    if (vehicle, key) not in unique_pairs:
        unique_pairs[(vehicle, key)] = row

final_data = list(unique_pairs.values())

# =========================================================
# EXPORT
# =========================================================
wb = Workbook()
ws = wb.active
ws.title = "Distinct_Vehicle_Pairs"

ws.append([
    "vehicle_no",
    "out_service",
    "out_date",
    "return_service",
    "return_date",
    "route",
    "pair_type"
])

for row in final_data:
    ws.append(row)

wb.save(output_file)

print("✅ FULLY CORRECTED LOGIC OUTPUT GENERATED")
print("Output:", output_file)

### Script which i have use for  Vaibhav Travels

import pandas as pd
import re
from openpyxl import Workbook

# =========================================================
# CONFIG
# =========================================================
file_path = r"C:\Users\amanb\OneDrive\Desktop\DATA Route.xlsx"
output_file = r"C:\Users\amanb\vehicle_distinct_pairs_FINAL.xlsx"

# =========================================================
# STEP 1 — READ RAW FILE
# =========================================================
raw = pd.read_excel(file_path, header=None)

# =========================================================
# STEP 2 — EXTRACT METADATA
# =========================================================
records = []
current = {}

for i in range(len(raw)):
    row = raw.iloc[i]

    for cell in row:
        if isinstance(cell, str):
            text = cell.lower()

            if "service no" in text:
                current["service_no"] = cell.split(":")[-1].strip()

            elif "vehicle no" in text:
                current["vehicle_no"] = cell.split(":")[-1].strip()

            elif "travel date" in text:
                current["travel_date"] = pd.to_datetime(
                    cell.split(":")[-1].strip(),
                    dayfirst=True,
                    errors="coerce"
                )

    if (
        "service_no" in current and
        "vehicle_no" in current and
        "travel_date" in current
    ):
        records.append({
            "service_no": current["service_no"],
            "vehicle_no": current["vehicle_no"],
            "travel_date": current["travel_date"]
        })
        current = {}

df = pd.DataFrame(records)

# =========================================================
# CLEAN
# =========================================================
df = df[
    df["vehicle_no"].notna() &
    (df["vehicle_no"].astype(str).str.strip() != "")
].copy()

df["travel_date"] = pd.to_datetime(df["travel_date"])

# Preserve original order index
df = df.reset_index().rename(columns={"index": "orig_index"})

df = df.sort_values(["vehicle_no", "travel_date", "orig_index"]).reset_index(drop=True)

# =========================================================
# NORMALIZE ROUTE CODES
# =========================================================
CITY_MAP = {
    "MRJ": "MIRAJ",
    "MIRJ": "MIRAJ",
    "KLP": "KOLHAPUR",
    "KLPR": "KOLHAPUR",
    "KOL": "KOLHAPUR",
    "GOA": "GOA",
    "BDLPR": "BADLAPUR",
    "BDPUR": "BADLAPUR",
    "MUM": "MUMBAI",
    "MUMBAI": "MUMBAI",
    "SURAT": "SURAT",
}

def normalize_city(code):
    code = code.upper().strip()
    return CITY_MAP.get(code, code)

def extract_route(service):
    cleaned = re.sub(r"[-_]", " ", service)
    parts = cleaned.split()
    if len(parts) >= 2:
        return normalize_city(parts[0]), normalize_city(parts[-1])
    return None, None

df[["start_city", "end_city"]] = df["service_no"].apply(
    lambda x: pd.Series(extract_route(x))
)

# =========================================================
# FINAL PAIRING ENGINE
# =========================================================
distinct_pairs = []

for vehicle, group in df.groupby("vehicle_no"):

    group = group.sort_values(["travel_date", "orig_index"]).reset_index(drop=True)
    used = set()

    for i in range(len(group)):

        if i in used:
            continue

        out_trip = group.loc[i]

        candidates = []

        for j in range(len(group)):

            if j == i or j in used:
                continue

            ret_trip = group.loc[j]

            if out_trip["service_no"] == ret_trip["service_no"]:
                continue

            # Only allow return trip on same or later date
            gap = (ret_trip["travel_date"] - out_trip["travel_date"]).days
            if gap < 0:
                continue

            # Reverse route check
            if (
                out_trip["start_city"] == ret_trip["end_city"] and
                out_trip["end_city"] == ret_trip["start_city"]
            ):
                candidates.append((j, gap, abs(j - i)))

        if candidates:

            # Priority:
            # 1) smallest date gap
            # 2) closest row distance
            candidates = sorted(candidates, key=lambda x: (x[1], x[2]))
            best_j = candidates[0][0]
            best_gap = candidates[0][1]

            ret_trip = group.loc[best_j]

            pair_type = "NORMAL" if best_gap <= 1 else "CONTRACT"

            distinct_pairs.append([
                vehicle,
                out_trip["service_no"],
                out_trip["travel_date"].date(),
                ret_trip["service_no"],
                ret_trip["travel_date"].date(),
                f'{out_trip["start_city"]} → {out_trip["end_city"]}',
                pair_type
            ])

            used.add(i)
            used.add(best_j)

        else:
            distinct_pairs.append([
                vehicle,
                out_trip["service_no"],
                out_trip["travel_date"].date(),
                None,
                None,
                f'{out_trip["start_city"]} → {out_trip["end_city"]}',
                "CONTRACT"
            ])
            used.add(i)

# =========================================================
# REMOVE SYMMETRIC DUPLICATES
# =========================================================
unique_pairs = {}
for row in distinct_pairs:
    vehicle, out_s, out_d, ret_s, ret_d, route, ptype = row
    key = tuple(sorted([out_s, ret_s if ret_s else "NO_RETURN"]))
    if (vehicle, key) not in unique_pairs:
        unique_pairs[(vehicle, key)] = row

final_data = list(unique_pairs.values())

# =========================================================
# EXPORT
# =========================================================
wb = Workbook()
ws = wb.active
ws.title = "Distinct_Vehicle_Pairs"

ws.append([
    "vehicle_no",
    "out_service",
    "out_date",
    "return_service",
    "return_date",
    "route",
    "pair_type"
])

for row in final_data:
    ws.append(row)

wb.save(output_file)

print("✅ FINAL MATCHING LOGIC COMPLETE")
print("Output:", output_file)
