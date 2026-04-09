🥤 Vending Machine Controller with Exact Change (FSM-Based)
📌 Overview
<img width="400" height="500" alt="FSM-based vending machine controller design" src="https://github.com/user-attachments/assets/0f8d93ac-a72b-4163-9477-64d0d835fb8d" />


This project implements a Finite State Machine (FSM)-based Vending Machine Controller using digital design principles. The system simulates a real-life vending machine capable of handling coin inputs, managing inventory, dispensing products, and returning exact change using the minimum number of coins.

The design is implemented on FPGA hardware, making it a practical and real-time embedded system.

⚙️ Features
Accepts coin inputs: 10 Tk, 20 Tk, 50 Tk
Displays inserted credit using 7-segment display
Maintains:
🧃 Product inventory (limited stock)
💰 Coin inventory (dynamic update)
Dispenses product when sufficient credit is inserted
Calculates minimum coin change using a Sub-FSM
Handles real-world error conditions:
❌ Sold Out
❌ No Exact Change Available
Includes debouncing module for stable button input
Implemented using Moore-type FSM
🧠 System Design
🔹 Main FSM States
IDLE – Initial state
COLLECT – Coin insertion
CHECK – Validate credit & availability
DISPENSE – Product dispensing
CHANGE – Change calculation
REFUND – Return money if no exact change
SOLD_OUT – Product unavailable
HOLD – Output display delay
🔹 Sub-FSM (Change Calculation)

The sub-FSM ensures minimum number of coins is returned:

States: CH_IDLE, CH_WAIT, CH_50, CH_20, CH_10, CH_DONE
Priority-based coin selection:
50 Tk → 20 Tk → 10 Tk
Checks coin availability before dispensing

🔄 Working Principle
User selects product
Machine checks availability
User inserts coins
System evaluates:
Credit ≥ price?
Exact change possible?
If valid:
Dispense product
Return optimized change
Otherwise:
Show error or refund

🛠️ Implementation
  Design Type: Moore FSM
  Platform: FPGA
  Language: Verilog / Digital Logic Design
  Inputs: Push buttons (coin + selection)
  Outputs: LEDs, 7-segment display
  
⚠️ Limitations
    Uses push buttons instead of real coins
    Requires debouncing logic
    Limited product and coin capacity
    
🚀 Future Improvements
  Multiple product selection at once
  Smart inventory refill system
  LCD display instead of 7-segment
  Integration with mobile payment systems
  
📷 Demo & Results
  Successfully tested on FPGA
  Verified scenarios:
  Exact change available
  No change condition
  Sold out case
  Refund operation
  
👥 Team Members
Raihan Chowdhury Showrov
Md. Nafshan Hussain
Md. Maksudul Azom
Md. Ahsanul Karim

📚 References
Ana Monga, Balwinder Singh – FSM-based Vending Machine
Stephen J. Brown – Fundamentals of Digital Logic with Verilog Design
Xilinx Spartan FPGA Documentation
