# AI-EdgeCore
# Microarchitecture Design Document

**Version:** 1.0  
**Status:** Initial Architecture Baseline  
**Project:** AI-EdgeCore — Configurable Neural Processing Unit (NPU)

---

## 1. Project Overview

AI-EdgeCore is a configurable Neural Processing Unit (NPU) designed to accelerate neural-network inference under memory constraints.

The project combines a configurable compute architecture, RAM-aware memory management, a RISC-V-based control subsystem, DMA-based data movement, and a digital ASIC implementation flow.

The initial benchmark workload is quantized ResNet-18. The architecture is intended to support multiple neural-network workload families through configurable execution and implemented operators.

### 1.1 Project Objectives

- Design a configurable and reusable NPU architecture.
- Accelerate matrix-oriented neural-network computations.
- Reduce unnecessary external-memory transfers.
- Improve data reuse and memory utilization.
- Develop a RAM-aware optimization and scheduling algorithm.
- Implement and verify the architecture using Verilog/SystemVerilog.
- Complete the RTL-to-GDSII digital ASIC design flow.

---

## 2. Top-Level System Architecture

The AI-EdgeCore architecture consists of the following subsystems:

1. Host Interface
2. RISC-V Controller
3. Command FIFO
4. DMA Subsystem
5. Shared On-Chip SRAM
6. Systolic Array Compute Engine
7. Vector Processing Unit
8. Result Collection Unit
9. Double-Buffered Output Storage
10. Interrupt and Status Control Logic

### 2.1 Conceptual Data Flow

Host System  
↓  
AXI4-Lite Control Interface / AXI4 Data Interface  
↓  
RISC-V Controller and DMA Subsystem  
↓  
Command FIFO and Shared Memory  
↓  
Compute Subsystem  
- 8×8 Systolic Array
- Vector Processing Unit  
↓  
Parallel Row-Wise Result Collector  
↓  
Double-Buffered Output Storage  
↓  
DMA Transfer to External Memory

The RISC-V controller manages NPU configuration and execution. The systolic array performs the primary matrix-oriented computations.

---

## 3. Compute Architecture

### 3.1 Systolic Array

The primary compute engine consists of an 8×8 systolic array containing 64 Processing Elements (PEs).

| Parameter | Configuration |
|---|---|
| Array dimensions | 8×8 |
| Total PEs | 64 |
| PE architecture | Basic MAC |
| Input precision | INT8 |
| Accumulator precision | INT32 |
| Dataflow | Output Stationary |
| Array utilization | Configurable active rows and columns |

The architecture supports smaller active configurations:

- 2×2 — 4 active PEs
- 4×4 — 16 active PEs
- 4×8 — 32 active PEs
- 8×8 — 64 active PEs

The active row and column configuration will use fields capable of representing values from 1 through 8.

### 3.2 Processing Element Architecture

Each Processing Element performs multiply-accumulate operations.

**Selected PE datapath:**

1. INT8 Multiplier
2. Product Pipeline Register
3. INT32 Accumulation Logic
4. Dedicated INT32 Accumulator Register

The fundamental operation is:

`accumulator = accumulator + (activation × weight)`

Each PE maintains its partial output sum locally during computation.

**Initial PE interface proposal:**

| Signal | Description |
|---|---|
| clk | Clock input |
| reset | Reset input |
| enable | PE operation enable |
| clear_acc | Accumulator clear control |
| in_valid | Indicates valid input operands |
| activation | INT8 activation operand |
| weight | INT8 weight operand |
| acc_out | INT32 accumulated result |
| out_valid | Indicates valid result |

Operand-forwarding signals and their timing must also be defined.

**Pending implementation details:**

- Pipeline latency and accumulator feedback handling.
- Valid-signal alignment.
- Stall and forwarding behavior.
- Signedness of operands.
- Overflow and saturation behavior.

### 3.3 Numerical Representation

| Parameter | Selected configuration |
|---|---|
| Activation operand | INT8 |
| Weight operand | INT8 |
| Multiplication result | 16-bit |
| Accumulator | INT32 |

Signedness, rounding, overflow and saturation behavior remain to be finalized.

### 3.4 Dataflow Architecture

The selected dataflow is Output Stationary.

Each PE maintains its partial output sum locally while activation and weight operands are distributed through the array.

The selected operand-distribution approach is hybrid row/column distribution:

- Row-oriented activation distribution.
- Column-oriented weight distribution.
- Local propagation between neighboring PEs.
- Local accumulation of partial sums.

The exact propagation directions, timing and operand alignment must be specified during detailed array design.

### 3.5 PE Enable Control

Unused PEs will initially be disabled using enable-based control.

This prevents unnecessary register updates but does not stop clock-tree switching. Integrated clock gating may be considered during physical-design optimization.

---

## 4. Result Collection Architecture

### 4.1 Parallel Row-Wise Collection

The selected result collection mechanism is parallel row-wise collection.

All eight PEs in a selected row provide their INT32 results simultaneously.

**Collection width:**

8 PEs × 32 bits = 256 bits.

The row collector transfers completed results into the output storage subsystem.

### 4.2 Double-Buffered Output Storage

The output subsystem uses two buffers.

| Parameter | Configuration |
|---|---|
| Number of buffers | 2 |
| Entries per buffer | 64 |
| Width per entry | 32 bits |
| Capacity per buffer | 2,048 bits |
| Capacity per buffer | 256 bytes |
| Total output storage | 512 bytes |

Each buffer stores one complete 8×8 output tile.

One buffer can receive results while the other transfers previously collected results through DMA.

The buffers exchange roles when the receiving buffer is available and the transferring buffer has completed its operation.

### 4.3 Backpressure Mechanism

Backpressure is selected for output-flow management.

When both output buffers are occupied:

1. The output controller detects that no buffer is available.
2. It prevents additional results from being accepted.
3. The compute subsystem pauses safely.
4. DMA transfers data from an occupied buffer.
5. The freed buffer becomes available.
6. Computation resumes.

PE accumulators and in-flight pipeline operations must be preserved during stalls.

---

## 5. Memory Architecture

### 5.1 Hierarchical Memory Organization

The selected memory hierarchy consists of:

1. Local PE registers and buffers.
2. Shared on-chip SRAM.
3. External DRAM.

### 5.2 Shared SRAM

The shared SRAM uses a banked organization.

| Parameter | Configuration |
|---|---|
| Organization | Shared banked SRAM |
| Initial bank count | 2 |
| Allocation | Flexible |
| Access management | Arbitration required |

The initial bank count is selected, but total capacity and bank dimensions remain to be calculated.

**Pending specifications:**

- Total SRAM capacity.
- Capacity per bank.
- Bank width.
- Read/write port organization.
- Arbitration policy.
- Simultaneous-access behavior.
- Bank-conflict handling.

### 5.3 RAM-Aware Optimization

The RAM-aware optimization algorithm aims to:

- Manage weight and activation placement.
- Reduce unnecessary external-memory transfers.
- Improve data reuse.
- Schedule computations according to available memory.
- Manage memory allocation under capacity constraints.

The algorithm and its integration with the command scheduler require separate detailed specifications.

---

## 6. Controller and Scheduling Architecture

### 6.1 RISC-V Controller

An existing open-source RISC-V processor will be integrated as the NPU controller.

Its responsibilities include:

- Configuring the NPU.
- Issuing computation commands.
- Managing execution order.
- Configuring array dimensions.
- Coordinating DMA operations.
- Handling completion interrupts.
- Monitoring status and error registers.

The specific RISC-V core has not yet been selected.

### 6.2 Command Delivery

A Command FIFO is selected.

The RISC-V controller submits commands to the FIFO, and the NPU execution-control logic processes them.

### 6.3 Command Format

The initial command format is minimal.

The command architecture must provide sufficient information to identify an operation and its required operands, dimensions and destination.

Exact fields and encoding remain to be finalized.

---

## 7. DMA Architecture

### 7.1 DMA Channels

Two DMA channels are selected.

Initial intended allocation:

- Channel 1: Input and weight data transfers into the NPU.
- Channel 2: Output data transfers from the NPU.

The precise arbitration and scheduling of input versus weight transfers must be defined.

### 7.2 External Memory Interface

The selected interface is AXI4 memory-mapped.

DMA will act as an AXI4 master for external-memory transactions.

**Pending specifications:**

- AXI address width.
- AXI data width.
- Burst length.
- Outstanding transactions.
- Alignment requirements.
- Read and write response handling.
- Error response handling.

---

## 8. Vector Processing Unit

An intermediate-capability vector unit is selected.

Its intended operations include:

- Basic arithmetic.
- Elementwise operations.
- Comparison operations.
- Pooling support.

Activation-function execution is selected as software-controlled.

The exact division of responsibilities between the vector unit and software must be defined to avoid unsupported or overlapping operations.

---

## 9. Neural-Network Workload Mapping

### 9.1 Initial Benchmark

The first benchmark is quantized ResNet-18.

Input resolution will be configurable.

Initial implementation will use smaller test dimensions before progressing toward 224×224 input resolution.

### 9.2 Convolution Mapping

Convolution operations will be transformed into matrix multiplication and executed using the shared systolic array.

This avoids implementing a separate complete convolution engine.

The required data-layout transformation, memory overhead and mapping strategy must be evaluated.

### 9.3 Intended Workload Support

The broader architecture is intended to support workload families such as:

- CNN
- MLP
- Transformer
- RNN
- LSTM and GRU
- 1D CNN
- Hybrid neural networks

Actual support depends on implemented operators, numerical formats, memory mapping and execution software.

---

## 10. Host Interface and Control

### 10.1 Selected Interfaces

| Interface | Purpose |
|---|---|
| AXI4-Lite | Control and status register access |
| AXI4 | Bulk memory transactions |
| DMA | Automated data movement |
| Interrupt | Completion and error notification |

### 10.2 Interrupt and Status Architecture

Interrupt-based notification is selected.

The NPU will notify the RISC-V controller when relevant events occur.

Status registers will also expose:

- Operation completion.
- Execution status.
- Error status.
- DMA status.
- Interrupt source.

---

## 11. Error Handling

Basic error handling is selected for Version 1.

Initial error cases should include:

- Invalid commands.
- Reset conditions.
- Basic interface errors.

More advanced fault isolation, recovery and error logging can be considered in future revisions.

---

## 12. Clock and Reset Architecture

### 12.1 Clock

A single clock domain will be used initially.

This reduces clock-domain crossing complexity and simplifies functional verification.

Multiple clock domains may be considered in later revisions if performance or power requirements justify them.

### 12.2 Reset

The selected reset architecture is a global reset with local reset control.

A common reset initializes the system, while local reset controls allow individual subsystems to be managed where necessary.

Reset synchronization and sequencing must be specified for the selected implementation technology.

---

## 13. Verification Strategy

The selected strategy combines module-level, subsystem-level and system-level verification.

### 13.1 Module-Level Verification

Each major RTL block will be verified independently.

Initial modules include:

- Processing Element.
- Systolic Array.
- Row Result Collector.
- Output Buffer Controller.
- Command FIFO.
- DMA Controller.
- SRAM Controller.
- Vector Processing Unit.
- Register Interface.
- Interrupt Controller.

### 13.2 Subsystem-Level Verification

Subsystem integration tests will verify:

- PE-to-array data movement.
- Array-to-output collection.
- Output buffering and backpressure.
- Controller-to-command-FIFO communication.
- DMA-to-memory communication.
- Interrupt generation and handling.

### 13.3 System-Level Verification

The integrated NPU will be tested using supported neural-network workloads.

The initial system-level benchmark will be quantized ResNet-18.

A software reference model will be used to compare expected and simulated hardware outputs.

---

## 14. ASIC Implementation Flow

The intended implementation flow is:

1. Architecture specification.
2. Microarchitecture specification.
3. RTL design.
4. Functional simulation.
5. Verification and debugging.
6. Logic synthesis.
7. Static timing analysis.
8. Floorplanning.
9. Placement.
10. Clock-tree synthesis.
11. Routing.
12. Physical verification.
13. GDSII generation.

The target process design kit, standard-cell library and implementation toolchain have not yet been selected.

Fabrication, packaging and deployment are outside the current project scope.

---

## 15. Open Engineering Decisions

The architecture is selected, but the following implementation details remain unresolved.

| Area | Pending Specification |
|---|---|
| RISC-V | Specific core selection |
| PE | Pipeline latency and feedback handling |
| PE | Signedness and overflow behavior |
| Array | Exact operand propagation timing |
| SRAM | Capacity, width and port organization |
| SRAM | Arbitration and conflict handling |
| DMA | AXI4 widths and burst configuration |
| Command FIFO | Depth and command field definitions |
| Command architecture | Queue control and execution sequencing |
| Vector unit | Exact supported operations |
| Output subsystem | Buffer state machine and stall protocol |
| Clock | Target frequency |
| Reset | Synchronization and sequencing |
| ASIC | Target PDK and standard-cell library |
| Benchmark | Layer mapping and performance metrics |

These decisions must be resolved before their corresponding RTL modules are finalized.

---

## 16. Version 1 Architecture Baseline

The current Version 1 architecture consists of:

- Configurable 8×8 systolic array.
- 64 basic MAC processing elements.
- INT8 multiplication and INT32 accumulation.
- Output Stationary dataflow.
- Configurable active array dimensions.
- Two-bank shared SRAM.
- Hierarchical memory organization.
- Hybrid row/column operand distribution.
- Parallel row-wise result collection.
- Double-buffered output storage.
- Backpressure-based flow control.
- Existing RISC-V controller.
- Command FIFO.
- Two DMA channels.
- AXI4 and AXI4-Lite interfaces.
- Intermediate vector processing unit.
- Software-controlled activation functions.
- Convolution-to-matrix-multiplication mapping.
- Interrupt and status-register support.
- Single-clock initial implementation.
- Global reset with local reset control.
- Module, subsystem and system-level verification.

**Design Status:** First-pass architecture established. Detailed microarchitecture, interface contracts, RTL implementation and verification remain in progress.
