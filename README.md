# Foolproof Tutorial: Enabling Triple Modular Redundancy (TMR) on FABulous eFPGA

This tutorial will guide you step-by-step on how to add a highly robust Triple Modular Redundancy (TMR) flow to any fresh, untouched FABulous FPGA build.

By following these instructions, you will create a unified FPGA architecture. This means your hardware will support both **Normal Mode** (standard execution) and **TMR Mode** (radiation/fault-tolerant execution) seamlessly on the exact same physical chip. You will be able to toggle between them simply by running different shell scripts.

---

## Step 1: Copy Required Scripts to Your Project

Before doing anything, create the following files in the root of your FABulous project directory.

### `patch_tmr.py`
This script injects the physical voter hardware directly into the FPGA Verilog tile.
```python
import os

filepath = 'Tile/LUT4AB/LUT4AB.v'
with open(filepath, 'r') as f:
    content = f.read()

if "TMR Voter Logic" in content:
    print("LUT4AB.v is already patched!")
    exit(0)

# Replace outputs with raw
for l in ["LA", "LB", "LC", "LE", "LF", "LG"]:
    content = content.replace(f".O({l}_O),", f".O({l}_O_raw),")

# Replace inputs for B and C
content = content.replace(
    ".I({LB_I3, LB_I2, LB_I1, LB_I0}),",
    ".I(ConfigBits[75] ? {LA_I3, LA_I2, LA_I1, LA_I0} : {LB_I3, LB_I2, LB_I1, LB_I0}),"
)
content = content.replace(
    ".I({LC_I3, LC_I2, LC_I1, LC_I0}),",
    ".I(ConfigBits[75] ? {LA_I3, LA_I2, LA_I1, LA_I0} : {LC_I3, LC_I2, LC_I1, LC_I0}),"
)
for l in ["LB", "LC"]:
    content = content.replace(f".Ci({l}_Ci),", f".Ci(ConfigBits[75] ? LA_Ci : {l}_Ci),")
    content = content.replace(f".SR({l}_SR),", f".SR(ConfigBits[75] ? LA_SR : {l}_SR),")
    content = content.replace(f".EN({l}_EN),", f".EN(ConfigBits[75] ? LA_EN : {l}_EN),")

# Replace inputs for F and G
content = content.replace(
    ".I({LF_I3, LF_I2, LF_I1, LF_I0}),",
    ".I(ConfigBits[151] ? {LE_I3, LE_I2, LE_I1, LE_I0} : {LF_I3, LF_I2, LF_I1, LF_I0}),"
)
content = content.replace(
    ".I({LG_I3, LG_I2, LG_I1, LG_I0}),",
    ".I(ConfigBits[151] ? {LE_I3, LE_I2, LE_I1, LE_I0} : {LG_I3, LG_I2, LG_I1, LG_I0}),"
)
for l in ["LF", "LG"]:
    content = content.replace(f".Ci({l}_Ci),", f".Ci(ConfigBits[151] ? LE_Ci : {l}_Ci),")
    content = content.replace(f".SR({l}_SR),", f".SR(ConfigBits[151] ? LE_SR : {l}_SR),")
    content = content.replace(f".EN({l}_EN),", f".EN(ConfigBits[151] ? LE_EN : {l}_EN),")

# Add voter logic before endmodule
voter_logic = """
    // TMR Voter Logic (Injected by patch_tmr.py)
    wire LA_O_raw, LB_O_raw, LC_O_raw;
    wire LE_O_raw, LF_O_raw, LG_O_raw;
    
    wire TMR1_out = (LA_O_raw & LB_O_raw) | (LB_O_raw & LC_O_raw) | (LA_O_raw & LC_O_raw);
    wire TMR2_out = (LE_O_raw & LF_O_raw) | (LF_O_raw & LG_O_raw) | (LE_O_raw & LG_O_raw);
    
    assign LA_O = ConfigBits[75] ? TMR1_out : LA_O_raw;
    assign LB_O = ConfigBits[75] ? TMR1_out : LB_O_raw;
    assign LC_O = ConfigBits[75] ? TMR1_out : LC_O_raw;
    
    assign LE_O = ConfigBits[151] ? TMR2_out : LE_O_raw;
    assign LF_O = ConfigBits[151] ? TMR2_out : LF_O_raw;
    assign LG_O = ConfigBits[151] ? TMR2_out : LG_O_raw;
"""
content = content.replace("endmodule", voter_logic + "\nendmodule")

with open(filepath, 'w') as f:
    f.write(content)

print("LUT4AB.v patched with TMR logic!")
```

### `toggle_tmr.py`
This script applies necessary backend patches to the FABulous python generators.
```python
import os
import sys
import glob

def patch_system_bit_gen():
    # Locate the pipx-installed FABulous backend
    paths = glob.glob(os.path.expanduser("~/.local/share/pipx/venvs/fabulous-fpga/lib/python*/site-packages/FABulous_bit_gen/bit_gen.py"))
    
    if not paths:
        print("Could not find bit_gen.py in ~/.local/share/pipx/venvs. Ensure FABulous is installed via pipx.")
        sys.exit(1)
        
    filepath = paths[0]
    
    with open(filepath, 'r') as f:
        content = f.read()
        
    if "# --- TMR BITSTREAM EXPANSION ---" in content:
        print(f"bit_gen.py ({filepath}) is already patched!")
        return
        
    patch_block = """
            # --- TMR BITSTREAM EXPANSION ---
            if tileVals[1] in ["A", "E"] and os.environ.get("ENABLE_TMR") == "1":
                prefixes = ["LA", "LB", "LC"] if tileVals[1] == "A" else ["LE", "LF", "LG"]
                for p in prefixes:
                    fn = f"{p}_{tileVals[2]}"
                    if fn in specDict["TileSpecs"][tileLoc]:
                        if specDict["TileSpecs"][tileLoc][fn]:
                            for bitIndex in specDict["TileSpecs"][tileLoc][fn]:
                                tileDict[tileLoc][bitIndex] = int(specDict["TileSpecs"][tileLoc][fn][bitIndex])
                            for bitIndex_No_Mask in specDict["TileSpecs_No_Mask"][tileLoc][fn]:
                                tileDict_No_Mask[tileLoc][bitIndex_No_Mask] = int(specDict["TileSpecs_No_Mask"][tileLoc][fn][bitIndex_No_Mask])
                tmr_en_feat = "LD_SET_NORESET" if tileVals[1] == "A" else "LH_SET_NORESET"
                if tmr_en_feat in specDict["TileSpecs"][tileLoc]:
                     if specDict["TileSpecs"][tileLoc][tmr_en_feat]:
                         for bitIndex in specDict["TileSpecs"][tileLoc][tmr_en_feat]:
                             tileDict[tileLoc][bitIndex] = 1
                         for bitIndex_No_Mask in specDict["TileSpecs_No_Mask"][tileLoc][tmr_en_feat]:
                             tileDict_No_Mask[tileLoc][bitIndex_No_Mask] = 1
                continue
            # -------------------------------
"""

    anchor = 'tileType = specDict["TileMap"][tileLoc]'
    if anchor not in content:
        print("Could not find the anchor point in bit_gen.py!")
        sys.exit(1)
        
    content = content.replace(anchor, anchor + "\n" + patch_block)
    
    if "import os" not in content:
        content = "import os\n" + content
        
    with open(filepath, 'w') as f:
        f.write(content)
        
    print(f"Successfully patched {filepath} with TMR bitstream expansion!")

if __name__ == "__main__":
    patch_system_bit_gen()
```

### `filter_bels.py`
This script dynamically limits the Nextpnr placement algorithm by hiding redundant BELs when TMR is active. It keeps a pristine backup so you can switch between normal and TMR modes seamlessly without reloading the fabric.
```python
import sys
import os
import shutil

def filter_bels(file_path):
    bak_path = file_path + ".bak"
    
    # If a backup doesn't exist, create it (assuming current is pristine)
    if not os.path.exists(bak_path):
        shutil.copy2(file_path, bak_path)
    
    enable_tmr = os.environ.get("ENABLE_TMR") == "1"
    
    # Always read from the pristine backup
    with open(bak_path, 'r') as f:
        lines = f.readlines()
        
    out_lines = []
    skip = False
    banned = {"B", "C", "D", "F", "G", "H"}
    
    for line in lines:
        if line.startswith("BelBegin"):
            parts = line.strip().split(',')
            bel_name = parts[2]
            bel_type = parts[3] if len(parts) > 3 else ""
            # Only filter if TMR is enabled
            if enable_tmr and bel_name in banned and bel_type == "FABULOUS_LC":
                skip = True
            else:
                skip = False
        
        if not skip:
            out_lines.append(line)
            
        if line.startswith("BelEnd"):
            skip = False
            
    # Write back the filtered (or restored) content
    with open(file_path, 'w') as f:
        f.writelines(out_lines)

filter_bels(".FABulous/bel.v2.txt")
```

### `ban_set_ff.v`
Dealing with asynchronous Set (Force to '1') pins across three redundant flip-flops can cause severe routing issues or logic bugs inside a TMR block. This file intercepts any attempt by the synthesizer to use a flip-flop with a Set pin (`LUTFF_SS`), and replaces it with a Reset flip-flop (`LUTFF_SR`) using "bubble pushing" (inverting the inputs and outputs). This perfectly sidesteps hardware bugs while preserving your logic behavior exactly!
```verilog
(* techmap_celltype = "LUTFF_SS" *)
module ban_lutff_ss (input D, CLK, S, output O);
    wire D_inv = ~D;
    wire O_inv;
    // Replace Set-to-1 flip-flop with Reset-to-0 flip-flop and inverters
    LUTFF_SR _TECHMAP_REPLACE_ (.D(D_inv), .O(O_inv), .CLK(CLK), .R(S));
    assign O = ~O_inv;
endmodule

(* techmap_celltype = "LUTFF_ESS" *)
module ban_lutff_ess (input D, CLK, E, S, output O);
    wire D_inv = ~D;
    wire O_inv;
    // Replace Enabled Set-to-1 flip-flop with Enabled Reset-to-0 flip-flop and inverters
    LUTFF_ESR _TECHMAP_REPLACE_ (.D(D_inv), .O(O_inv), .CLK(CLK), .E(E), .R(S));
    assign O = ~O_inv;
endmodule
```

---

## Step 2: Initialize the Fabric

Run the following commands strictly **IN ORDER**:

1. Patch your python backend globally:
   ```bash
   python3 toggle_tmr.py
   ```
2. Generate your pristine fabric database:
   *(This step takes several minutes. It creates the layout of the FPGA chip itself).*
   ```bash
   fabulous -p . run "load_fabric; run_FABulous_fabric; exit"
   ```
3. Your FPGA hardware is now ready! **You do not need to run `load_fabric` ever again.** 

---

## Step 3: Run the Compilation Flows

You can now toggle between Normal mode and TMR mode endlessly. Both modes use the exact same physical FPGA architecture. Create the following shell scripts:

### `run_tmr_flow.sh`
This script synthesizes your design for TMR, filters the BEL database down to only 416 placements, and generates the TMR bitstream.
*(Make sure to adjust the `read_verilog` line to point to your specific user design files).*
```bash
#!/bin/bash

echo "========================================="
echo "  1. Patching TMR Fabric Verilog         "
echo "========================================="
# Safely injects the TMR multiplexers and voters (skips if already patched)
python3 patch_tmr.py
echo ""

echo "========================================="
echo "  2. Yosys Synthesis                     "
echo "========================================="
# Note the inclusion of `techmap -map ban_set_ff.v`!
/home/aarav/oss-cad-suite/bin/yosys -p "read_verilog user_design/uart/uart.v user_design/top_wrapper.v; synth_fabulous -top top_wrapper; techmap -map ban_set_ff.v; write_json npnr.json"
echo ""

# Filter the BELs database to enforce TMR constraints (leaving B, C, D, F, G, H empty)
ENABLE_TMR=1 python3 filter_bels.py

echo "========================================="
echo "  3. Nextpnr Place & Route               "
echo "========================================="
ENABLE_TMR=1 FAB_ROOT=. /home/aarav/oss-cad-suite/bin/nextpnr-generic --uarch fabulous --json npnr.json -o fasm=npnr.fasm
echo ""

echo "========================================="
echo "  4. TMR Bitstream Generation            "
echo "========================================="
ENABLE_TMR=1 ~/.local/share/pipx/venvs/fabulous-fpga/bin/bit_gen -genBitstream npnr.fasm .FABulous/bitStreamSpec.bin bitstream_tmr.bin

echo "========================================="
echo "  SUCCESS! bitstream_tmr.bin generated!  "
echo "========================================="
```

### `run_normal_flow.sh`
This script restores your full architecture for standard place-and-route.
```bash
#!/bin/bash
# Normal "No Space Redundancy" Flow

echo "========================================="
echo "  1. Standard Yosys Synthesis            "
echo "========================================="
/home/aarav/oss-cad-suite/bin/yosys -p "read_verilog user_design/uart/uart.v user_design/top_wrapper.v; synth_fabulous -top top_wrapper; write_json npnr.json"
echo ""

# Restore the BELs database in case it was previously filtered by the TMR flow
ENABLE_TMR=0 python3 filter_bels.py

echo "========================================="
echo "  2. Standard Nextpnr Place & Route      "
echo "========================================="
FAB_ROOT=. /home/aarav/oss-cad-suite/bin/nextpnr-generic --uarch fabulous --json npnr.json -o fasm=npnr.fasm
echo ""

echo "========================================="
echo "  3. Standard Bitstream Generation       "
echo "========================================="
ENABLE_TMR=0 ~/.local/share/pipx/venvs/fabulous-fpga/bin/bit_gen -genBitstream npnr.fasm .FABulous/bitStreamSpec.bin bitstream_normal.bin

echo "========================================="
echo "  SUCCESS! bitstream_normal.bin generated"
echo "========================================="
```

### That's it! 
You can now run `./run_normal_flow.sh` or `./run_tmr_flow.sh` as many times as you want. The hardware remains identical, but the generated bitstream (`bitstream_normal.bin` vs `bitstream_tmr.bin`) dictates whether the voting logic is bypassed or activated!
