# AI-EdgeCore
## Project Requirements and Specification

**Project Type:** Neural Processing Unit (NPU) ASIC  
**Implementation Language:** Verilog HDL  
**Development Environment:** VS Code  
**Project Stage:** Initial Design and Development  
**Target:** RTL-to-GDSII ASIC design flow

---

## 1. Project Overview

AI-EdgeCore is a configurable, multi-workload Neural Processing Unit (NPU) ASIC designed to accelerate neural-network inference through dedicated computational hardware and efficient memory management.

The project aims to develop a hardware architecture capable of supporting different neural-network model families, including Convolutional Neural Networks (CNNs), Multi-Layer Perceptrons (MLPs), Transformers and other supported workloads.

The design will incorporate a RAM-aware optimization algorithm to improve memory utilization, reduce unnecessary data movement and improve computational efficiency.

The complete digital design will be developed and evaluated through RTL implementation, functional verification, synthesis and physical-design exploration.

## 2. Problem Statement

Modern neural networks require substantial computational resources and memory bandwidth. General-purpose processors may not efficiently handle the computational and memory requirements of different neural-network workloads.

A dedicated accelerator can improve execution efficiency by using specialized computational units, configurable data paths and optimized memory management.

AI-EdgeCore aims to address these challenges by developing a configurable NPU architecture that supports multiple neural-network workloads while balancing performance, power consumption and silicon area.

## 3. Project Objectives

1. Design a configurable NPU architecture for neural-network inference.
2. Support multiple neural-network model families through reusable hardware components.
3. Develop a RAM-aware optimization algorithm for efficient memory utilization.
4. Implement computational units using Verilog RTL.
5. Develop a memory subsystem for efficient data storage and transfer.
6. Perform functional verification using simulation and testbenches.
7. Evaluate the design using performance, power and area metrics.
8. Complete the ASIC implementation flow up to GDSII generation.

## 4. Target Neural-Network Workloads

The intended workload families are:

| Model family | Example applications |
|---|---|
| CNN | Image classification and object detection |
| MLP | Classification and regression |
| Transformer | Language and attention-based models |
| RNN / LSTM / GRU | Sequential-data processing |
| 1D CNN | Sensor signals and EMG processing |
| Hybrid networks | Combined neural-network architectures |

Actual compatibility will depend on the supported operators, numerical formats and hardware implementation.

## 5. Proposed Hardware Architecture

The following components are proposed for investigation and design:

### 5.1 Computational Units
- Configurable Multiply-Accumulate (MAC) units.
- Matrix computation engine.
- Vector processing unit.
- Convolution support.
- Activation function support.
- Pooling support.

### 5.2 Control Unit
- Instruction and operation control.
- Processing-unit coordination.
- Execution sequencing.
- Data-transfer coordination.

### 5.3 Memory Subsystem
- On-chip memory.
- Weight and activation storage.
- Memory controller.
- Data buffering.
- DMA or equivalent data-transfer mechanism.
- Memory scheduling and data reuse.

### 5.4 Interconnect
- Communication between computational units.
- Memory-to-compute data transfer.
- Control and status communication.

The final microarchitecture and hardware configurations will be determined after architectural analysis.

## 6. RAM-Aware Optimization Algorithm

A major objective of AI-EdgeCore is to develop a RAM-aware optimization algorithm for neural-network inference.

The algorithm will investigate:

- Efficient allocation of available memory.
- Weight and activation management.
- Data reuse.
- Reduction of unnecessary memory transfers.
- Memory-aware scheduling of computations.
- Optimization under limited memory capacity.

The algorithm will be evaluated against an appropriate baseline using measurable memory and performance metrics.

## 7. Design and Optimization Goals

The project will target a balanced optimization of:

**Performance**
- Inference latency.
- Computational throughput.
- Efficient parallel execution.

**Power**
- Computational power consumption.
- Memory-access energy.
- Overall estimated power.

**Area**
- Computational-unit area.
- Memory area.
- Control and interconnect overhead.

The final quantitative targets will be established after selecting the benchmark workloads, numerical precision and implementation technology.

## 8. Numerical Precision

Potential numerical formats for investigation:

- FP32
- FP16
- INT8
- INT4

The selected formats will depend on computational requirements, model accuracy, memory utilization and hardware complexity.

## 9. Verification and Testing

The design will undergo:

1. RTL simulation.
2. Functional verification.
3. Unit-level testbench development.
4. Integration testing.
5. Model-based reference comparison.
6. Synthesis and timing analysis.
7. Physical-design evaluation.

## 10. ASIC Development Flow

The intended development sequence is:

1. Requirements analysis.
2. System architecture design.
3. Microarchitecture design.
4. Algorithm development.
5. RTL implementation.
6. Functional verification.
7. Logic synthesis.
8. Floorplanning.
9. Placement.
10. Clock Tree Synthesis (CTS).
11. Routing.
12. Static Timing Analysis (STA).
13. Power, Performance and Area (PPA) evaluation.
14. Physical verification.
15. GDSII generation.

Physical fabrication and packaging are outside the initial project scope.

## 11. Project Scope

### Included
- NPU architecture design.
- RAM-aware optimization algorithm.
- Verilog RTL development.
- Functional verification.
- Simulation and synthesis.
- ASIC physical-design exploration.
- PPA evaluation.
- GDSII generation.

### Excluded from Initial Scope
- Commercial chip fabrication.
- Packaging and manufacturing.
- Commercial deployment.
- Guaranteed compatibility with every neural-network model.

## 12. Initial Benchmark Strategy

The project will use representative neural-network models to evaluate different computational workloads.

Proposed evaluation categories:

- CNN benchmark.
- MLP benchmark.
- Transformer benchmark.
- Sensor-based or 1D CNN benchmark.

The exact models will be selected after evaluating their operators, memory requirements and computational complexity.

## 13. Open Design Decisions

The following decisions remain to be finalized:

1. Supported numerical precision.
2. Initial benchmark models.
3. MAC and processing-element configuration.
4. On-chip memory capacity.
5. Memory hierarchy and dataflow.
6. Computational-unit architecture.
7. Interconnect architecture.
8. RAM-aware algorithm design.
9. Target PDK and ASIC design tools.
10. Quantitative performance, power and area targets.

---

**Document Status:** Initial Requirements Draft  
**Version:** 1.0  
**Next Stage:** System Architecture and Microarchitecture Design