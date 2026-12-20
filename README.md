# 🚀 RISC CPU Instruction Execution Simulator & Visualizer

An interactive, educational micro-architecture simulator and real-time execution visualizer built with **Python**, **PyQt5**, and **Google Gemini AI**. 

Designed for **Computer Architecture (CSE-211)** education, this tool bridges the gap between abstract theoretical hardware concepts and practical software simulation by visually demonstrating instruction cycle execution, control signal routing, register writebacks, and static data hazard analysis.

---

## 🌟 Key Features

* **⚡ Interactive Micro-Architecture Pipeline:** Step-by-step visual transitions through **Fetch**, **Decode**, and **Execute / Memory / Writeback** stages.
* **📡 Real-Time Control Signals:** Dynamic visual pill badges that illuminate as control signals (`FETCH`, `DECODE`, `EXECUTE`, `MEMORY`, `WRITEBACK`) assert and deassert.
* **⚠️ Static RAW Hazard Detection Engine:** Automatically scans instruction streams before execution using a sliding pipeline window ($k=2$) to flag **Read-After-Write (RAW)** data dependencies with high-contrast warning badges.
* **🤖 AI-Powered Program Synthesis:** Integrates Google's **Gemini 2.5 Flash** model via the `google-genai` SDK to dynamically synthesize ISA-compliant assembly programs on demand.
* **🛡️ Offline Fallback Recovery:** Seamlessly transitions to built-in deterministic assembly presets if the API is offline or quota is exhausted.
* **💾 Dynamic Register & Memory Grid:** Live monitoring of 8 general-purpose registers (`R0`–`R7`) and 256-byte word-addressable memory (`0x0000`–`0x00FC`) with emerald-green change detection highlights.
* **📜 Millisecond Execution Logger:** Comprehensive chronological trace logging of micro-step state transitions, arithmetic computations, and memory accesses.
* **🔁 Intelligent Auto-Restart:** Automatically rewinds PC to 0 upon reaching `HALT` when clicking Run/Step, allowing frictionless re-runs without manual state clearing.

---

## 🛠️ Supported Instruction Set Architecture (ISA)

The simulator implements an 8-register, 32-bit word-aligned RISC architecture:

| Opcode | Syntax | Semantics / Operation | Description |
| :--- | :--- | :--- | :--- |
| `ADD` | `ADD Rd, Rs1, Rs2` | $Rd \leftarrow Rs1 + Rs2$ | Adds two source registers, stores in destination |
| `SUB` | `SUB Rd, Rs1, Rs2` | $Rd \leftarrow Rs1 - Rs2$ | Subtracts $Rs2$ from $Rs1$, stores in destination |
| `MOV` | `MOV Rd, imm` | $Rd \leftarrow \text{imm}$ | Loads an immediate integer constant into register |
| `LOAD` | `LOAD Rd, addr` | $Rd \leftarrow M[\text{addr}]$ | Loads word from memory address (Hex/Dec) to register |
| `STORE` | `STORE Rs, addr` | $M[\text{addr}] \leftarrow Rs$ | Stores register word into memory address |
| `JUMP` | `JUMP addr` | $PC \leftarrow \text{addr}$ | Unconditional jump to target instruction index/address |
| `BEQ` | `BEQ Rs1, Rs2, addr` | if ($Rs1 == Rs2$) $PC \leftarrow \text{addr}$ | Conditional branch if source registers are equal |
| `NOP` | `NOP` | $PC \leftarrow PC + 1$ | No operation; advances execution cycle |
| `HALT` | `HALT` | Halted $\leftarrow \text{True}$ | Terminates program execution cycle |

---

## 📋 Prerequisites & Installation

### 1. Clone the Repository
```bash
git clone https://github.com/AsadIslam111/CPU-Execution-Visualization.git
cd CPU-Execution-Visualization
```

### 2. Install Required Dependencies
Ensure you have **Python 3.8+** installed, then install the required packages:
```bash
pip install PyQt5 google-genai
```

---

## 🔑 AI Configuration (Optional)

To enable Gemini-powered automatic assembly program generation:
1. Obtain a free API key from [Google AI Studio](https://aistudio.google.com/).
2. Open `cpu execution visualization.py` and replace `"Paste Your Ai studio API Here"` on line 192:
   ```python
   self.client = genai.Client(api_key="YOUR_ACTUAL_GEMINI_API_KEY")
   ```
*(Note: If no API key is provided, clicking **✨ Generate Program** will automatically use the built-in offline fallback generator without crashing.)*

---

## 🖥️ Running the Application

Launch the GUI application by executing:
```bash
python "cpu execution visualization.py"
```

### UI Controls:
* **▶ Step:** Advances the processor by one discrete micro-stage (`Fetch` $\rightarrow$ `Decode` $\rightarrow$ `Execute`).
* **⏵ Run:** Initiates continuous clock execution with a 500ms cycle interval.
* **⏸ Pause:** Suspends continuous execution at the current micro-state.
* **⏹ Reset:** Completely clears all registers, memory cells, logs, and resets PC to 0.
* **📂 Load Program:** Opens a file dialog to load assembly programs from `.txt` files (supports comments `#`, `//`, `;` and optional comma separators).
* **📜 Show/Hide Logs:** Toggles the millisecond execution trace panel.
* **✨ Generate Program:** Triggers Gemini AI to generate a valid assembly program conforming to the ISA.

---

## 📁 Sample Assembly Program

```assembly
# Compute arithmetic and memory transfer
MOV R1 10        # R1 = 10
MOV R2 20        # R2 = 20
ADD R3 R1 R2     # R3 = 30 (RAW dependency on R1, R2)
STORE R3 0x0FC   # Store 30 at memory address 0x00FC
LOAD R4 0x0FC    # Load 30 from memory address into R4
SUB R5 R4 R1     # R5 = 30 - 10 = 20
BEQ R5 R2 8      # Branch to line 8 if R5 == R2 (True)
MOV R6 99        # Skipped by branch
HALT             # Execution terminates
```

---

## 👥 Authors & Academic Context

* **Course:** Computer Architecture (CSE-211)
* **Institution:** Green University of Bangladesh (GUB)
* **Department:** Department of Computer Science and Engineering (CSE)

---

## 📄 License
This project is open-source under the [MIT License](LICENSE).
