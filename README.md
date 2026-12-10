
<div align="center">

# 🔒 DeadlockSimulator

### Interactive Operating System Deadlock Simulation Platform

**Analyze • Detect • Avoid • Visualize**

An educational simulation platform for understanding operating system deadlocks, resource allocation, safe states and graph-based deadlock detection through an interactive interface.

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![GNU](https://img.shields.io/badge/GNU_Compiler-A42E2B?style=for-the-badge&logo=gnu&logoColor=white)

![Operating Systems](https://img.shields.io/badge/Domain-Operating_Systems-blue?style=flat-square)
![Algorithms](https://img.shields.io/badge/Algorithms-Bankers_%26_DFS-success?style=flat-square)
![Architecture](https://img.shields.io/badge/Architecture-Python_%2B_C++-purple?style=flat-square)
![Application](https://img.shields.io/badge/Application-Interactive_Simulator-orange?style=flat-square)

[Overview](#-overview) •
[Features](#-key-features) •
[Algorithms](#-implemented-algorithms) •
[Architecture](#-system-architecture) •
[Workflow](#-application-workflow) •
[Installation](#-installation)

</div>

---

## 📌 Overview

**DeadlockSimulator** is an interactive educational application designed to demonstrate fundamental deadlock concepts in operating systems.

The project combines a Python-based Streamlit interface with C++ algorithm implementations to simulate resource allocation, determine system safety and identify potential deadlocks.

Users can experiment with resource allocation matrices and directed graphs to understand how operating systems analyze and manage competing resource requirements.

The application bridges theoretical operating system concepts with practical algorithm implementation.

---

## 🎯 Problem Statement

In multiprogramming environments, multiple processes compete for limited system resources.

A deadlock occurs when a group of processes becomes permanently blocked because each process is waiting for a resource held by another process in the group.

Understanding deadlocks through theoretical examples alone can be challenging due to:

- Complex resource allocation matrices.
- Multiple processes competing for resources.
- Difficulty identifying safe execution sequences.
- Circular dependencies between processes.
- Limited interactive learning environments.

DeadlockSimulator addresses these challenges through interactive algorithm simulation.

---

## 💡 Proposed Solution

The application provides a unified interface for experimenting with:

- Banker's Algorithm.
- Safe and unsafe system states.
- Safe sequence generation.
- Resource Allocation Graph analysis.
- Directed graph cycle detection.
- Deadlock identification under appropriate resource assumptions.

The user provides input through Streamlit, while compiled C++ modules execute the core algorithms.

```mermaid
flowchart LR

    A["User Input"]
    B["Streamlit Interface"]
    C["Python Input Processing"]
    D["C++ Algorithm Execution"]
    E["Result Processing"]
    F["Simulation Output"]

    A --> B --> C --> D --> E --> F

    style B fill:#FF4B4B,color:#fff
    style C fill:#3776AB,color:#fff
    style D fill:#00599C,color:#fff
    style F fill:#059669,color:#fff
```

---

## ✨ Key Features

| Feature | Description |
|---|---|
| 🏦 Banker's Algorithm | Determines whether a resource allocation state is safe |
| 🔢 Safe Sequence Generation | Identifies a possible safe process execution order |
| ⚠️ Unsafe State Detection | Identifies states without a guaranteed safe sequence |
| 🔗 Resource Allocation Graph | Analyzes process-resource dependencies |
| 🔄 Cycle Detection | Detects cycles in directed graphs |
| 🧠 DFS Algorithm | Uses depth-first search for graph traversal |
| 🖥️ Interactive UI | Streamlit-based simulation interface |
| ⚙️ C++ Algorithm Modules | Executes core algorithms using compiled programs |
| 🔌 Python-C++ Integration | Uses subprocess communication |
| 🎓 Educational Simulation | Supports practical understanding of OS concepts |

---

## 📚 Operating System Concepts

### What is Deadlock?

A deadlock is a condition in which a set of processes cannot proceed because each process is waiting for a resource or event that another blocked process must release or trigger.

### Necessary Conditions for Deadlock

The four Coffman conditions are:

| Condition | Description |
|---|---|
| Mutual Exclusion | At least one resource is non-shareable |
| Hold and Wait | A process holds resources while requesting additional resources |
| No Preemption | Resources cannot be forcibly taken from a process |
| Circular Wait | Processes form a circular chain of resource dependencies |

All four conditions must hold for a resource deadlock to occur.

### Deadlock Handling Strategies

| Strategy | Purpose |
|---|---|
| Prevention | Prevent at least one necessary deadlock condition |
| Avoidance | Allocate resources while maintaining a safe state |
| Detection | Identify existing deadlocks |
| Recovery | Recover from detected deadlocks |

DeadlockSimulator primarily focuses on safety analysis and graph-based detection concepts.

---

## 🏗️ System Architecture

The application separates user interaction, input processing and algorithm execution.

```mermaid
flowchart TD

    USER["Student / User"]

    subgraph UI["Presentation Layer"]
        STREAMLIT["Streamlit Application"]
        INPUT["Simulation Input"]
        OUTPUT["Results Display"]
    end

    subgraph PYTHON["Application Layer"]
        APP["app.py"]
        UTILS["utils.py"]
        PARSE["Input Parsing"]
        SUBPROCESS["Subprocess Management"]
    end

    subgraph CPP["Algorithm Layer - C++"]
        BANKER["Banker's Algorithm"]
        RAG["Resource Allocation Graph"]
        DFS["DFS Cycle Detection"]
    end

    subgraph EXEC["Execution Layer"]
        BIN["Compiled C++ Executables"]
        RESULT["Algorithm Output"]
    end

    USER --> STREAMLIT
    STREAMLIT --> INPUT
    INPUT --> APP
    APP --> UTILS
    UTILS --> PARSE
    PARSE --> SUBPROCESS

    SUBPROCESS --> BIN

    BANKER -. Compiled into .-> BIN
    RAG -. Compiled into .-> BIN
    DFS -. Compiled into .-> BIN

    BIN --> RESULT
    RESULT --> UTILS
    UTILS --> APP
    APP --> OUTPUT
    OUTPUT --> USER
```

### Architecture Layers

| Layer | Responsibility |
|---|---|
| Presentation Layer | Streamlit interface and user interaction |
| Application Layer | Python application logic |
| Utility Layer | Input parsing and subprocess management |
| Algorithm Layer | C++ implementations of OS algorithms |
| Execution Layer | Compiled binaries and result generation |

### Architecture Benefits

- Separation of user interface and algorithm logic.
- Modular algorithm implementation.
- Reusable C++ components.
- Interactive simulation through Python.
- Easier algorithm maintenance and extension.
- Practical cross-language integration.

---

## 🔄 Application Workflow

```mermaid
flowchart TD

    A([Start Application])
    B["Open Streamlit Interface"]
    C["Select Simulation Algorithm"]
    D{"Algorithm Selection"}

    E["Banker's Algorithm"]
    F["Resource Allocation Graph"]
    G["Directed Graph Cycle Detection"]

    H["Enter Simulation Input"]
    I["Parse Input Using Python"]
    J["Execute C++ Binary"]
    K["Run Selected Algorithm"]
    L["Capture Algorithm Output"]
    M["Display Simulation Results"]
    N{"Run Another Simulation?"}
    O([End])

    A --> B --> C --> D

    D --> E
    D --> F
    D --> G

    E --> H
    F --> H
    G --> H

    H --> I --> J --> K --> L --> M --> N

    N -->|Yes| C
    N -->|No| O
```

### Step 1 — Algorithm Selection

The user selects the required deadlock-related simulation through the Streamlit interface.

### Step 2 — Input Collection

The application accepts the relevant simulation input, such as:

- Process information.
- Resource allocation values.
- Maximum resource requirements.
- Available resources.
- Directed graph dependencies.

### Step 3 — Input Processing

Python utility functions prepare the input in a format suitable for the selected C++ executable.

### Step 4 — Algorithm Execution

The Python application invokes the corresponding compiled C++ program through subprocess management.

### Step 5 — Result Generation

The C++ module executes the selected algorithm and produces the corresponding result.

### Step 6 — Output Processing

Python captures the executable's output and prepares it for presentation.

### Step 7 — Results Display

The Streamlit interface displays the algorithm results, such as:

- Safe or unsafe system state.
- Safe execution sequence.
- Cycle detection result.
- Graph-based deadlock analysis.

---

## 🧮 Implemented Algorithms

### 1. Banker's Algorithm

Banker's Algorithm is a deadlock avoidance algorithm that checks whether a resource allocation state is safe.

A system is considered safe if there exists at least one execution sequence in which every process can obtain its remaining required resources and complete execution.

#### Input Parameters

| Parameter | Description |
|---|---|
| Processes | Number of active processes |
| Resources | Number of resource types |
| Allocation | Resources currently allocated to each process |
| Maximum | Maximum resource demand of each process |
| Available | Currently available resources |
| Need | Remaining resource requirements |

#### Formula

```text
Need[i][j] = Maximum[i][j] - Allocation[i][j]
```

Where:

- i represents a process.
- j represents a resource type.

#### Safety Algorithm

```text
1. Calculate the Need matrix.

2. Initialize:
   Work = Available
   Finish[i] = false

3. Find an unfinished process such that:
   Need[i] <= Work

4. If a suitable process exists:
   Work = Work + Allocation[i]
   Finish[i] = true
   Add process to safe sequence.

5. Repeat until all processes finish
   or no suitable process remains.

6. If all processes finish:
   System is SAFE.

7. Otherwise:
   System is UNSAFE.
```

#### Algorithm Workflow

```mermaid
flowchart TD

    A([Start])
    B["Read Allocation, Maximum and Available"]
    C["Calculate Need = Maximum - Allocation"]
    D["Initialize Work and Finish"]
    E{"Find Unfinished Process<br/>with Need <= Work?"}
    F["Execute Process"]
    G["Release Allocated Resources"]
    H["Add Process to Safe Sequence"]
    I{"All Processes Finished?"}
    J["Display Safe State and Sequence"]
    K["Display Unsafe State"]
    L([End])

    A --> B --> C --> D --> E

    E -->|Yes| F --> G --> H --> I
    I -->|No| E
    I -->|Yes| J --> L

    E -->|No| K --> L
```

#### Example Simulation

Consider five processes and three resource types.

**Allocation Matrix**

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 0 | 1 | 0 |
| P1 | 2 | 0 | 0 |
| P2 | 3 | 0 | 2 |
| P3 | 2 | 1 | 1 |
| P4 | 0 | 0 | 2 |

**Maximum Matrix**

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 7 | 5 | 3 |
| P1 | 3 | 2 | 2 |
| P2 | 9 | 0 | 2 |
| P3 | 2 | 2 | 2 |
| P4 | 4 | 3 | 3 |

**Available Resources**

```text
Available = [3, 3, 2]
```

**Calculated Need Matrix**

| Process | A | B | C |
|---|---:|---:|---:|
| P0 | 7 | 4 | 3 |
| P1 | 1 | 2 | 2 |
| P2 | 6 | 0 | 0 |
| P3 | 0 | 1 | 1 |
| P4 | 4 | 3 | 1 |

**Execution Analysis**

| Selected Process | Work Before | Work After |
|---|---|---|
| P1 | [3, 3, 2] | [5, 3, 2] |
| P3 | [5, 3, 2] | [7, 4, 3] |
| P4 | [7, 4, 3] | [7, 4, 5] |
| P0 | [7, 4, 5] | [7, 5, 5] |
| P2 | [7, 5, 5] | [10, 5, 7] |

**Expected Result**

```text
System State: SAFE

One possible safe sequence:

P1 -> P3 -> P4 -> P0 -> P2
```

An unsafe state does not necessarily mean that a deadlock has already occurred.

#### Complexity

| Metric | Complexity |
|---|---|
| Time Complexity | O(n² × m) |
| Auxiliary Space | O(n + m) |
| Matrix Storage | O(n × m) |

Where n is the number of processes and m is the number of resource types.

---

### 2. Resource Allocation Graph

A Resource Allocation Graph (RAG) is a directed graph representing relationships between processes and resources.

#### Graph Components

| Component | Meaning |
|---|---|
| Process Node | Represents an executing process |
| Resource Node | Represents a resource type |
| Request Edge | Process requests a resource |
| Assignment Edge | Resource is allocated to a process |

#### Edge Representation

```text
Process -> Resource : Request Edge

Resource -> Process : Assignment Edge
```

#### Example: Deadlock

```mermaid
flowchart LR

    P1(("P1"))
    P2(("P2"))
    R1["R1"]
    R2["R2"]

    R1 -->|Allocated| P1
    P1 -->|Requests| R2
    R2 -->|Allocated| P2
    P2 -->|Requests| R1

    style P1 fill:#2563eb,color:#fff
    style P2 fill:#2563eb,color:#fff
    style R1 fill:#dc2626,color:#fff
    style R2 fill:#dc2626,color:#fff
```

#### Analysis

- Process P1 holds resource R1.
- Process P2 holds resource R2.
- Process P1 requests resource R2.
- Process P2 requests resource R1.
- A circular dependency exists.

```text
P1 -> R2 -> P2 -> R1 -> P1
```

If each resource type has exactly one instance, this cycle indicates a deadlock.

#### Important Conditions

| Graph Condition | Interpretation |
|---|---|
| No cycle | No resource deadlock |
| Cycle with single-instance resources | Deadlock exists |
| Cycle with multiple-instance resources | Deadlock may exist |

For multiple-instance resources, additional resource allocation analysis is required.

---

### 3. Directed Graph Cycle Detection Using DFS

Depth-First Search is used to identify cycles in a directed graph.

The algorithm explores graph vertices while tracking nodes in the current recursion path.

#### Node States

| State | Meaning |
|---|---|
| Unvisited | Node has not been explored |
| Visiting | Node is in the current DFS recursion path |
| Visited | Node exploration is complete |

A directed cycle exists when DFS encounters an edge to a node currently in the recursion path.

#### Algorithm

```text
1. Mark the current node as visiting.

2. Explore each adjacent node.

3. If an adjacent node is visiting:
   A cycle exists.

4. If an adjacent node is unvisited:
   Recursively perform DFS.

5. After exploring all neighbors:
   Mark the current node as visited.

6. Repeat for all unvisited vertices.
```

#### DFS Workflow

```mermaid
flowchart TD

    A([Start DFS])
    B["Mark Node as Visiting"]
    C{"Unprocessed Neighbor Exists?"}
    D{"Neighbor State"}
    E["Cycle Detected"]
    F["Recursively Explore Neighbor"]
    G["Continue Neighbor Processing"]
    H["Mark Node as Visited"]
    I["Return No Cycle from Current Node"]

    A --> B --> C

    C -->|Yes| D

    D -->|Visiting| E
    D -->|Unvisited| F
    D -->|Visited| G

    F -->|Cycle Found| E
    F -->|No Cycle| G

    G --> C

    C -->|No| H --> I
```

#### Example: Cyclic Graph

```mermaid
flowchart LR

    A(("A")) --> B(("B"))
    B --> C(("C"))
    C --> A
    C --> D(("D"))

    style A fill:#dc2626,color:#fff
    style B fill:#dc2626,color:#fff
    style C fill:#dc2626,color:#fff
```

Expected result:

```text
Cycle detected: A -> B -> C -> A
```

#### Example: Acyclic Graph

```mermaid
flowchart LR

    A(("A")) --> B(("B"))
    A --> C(("C"))
    B --> D(("D"))
    C --> D

    style A fill:#059669,color:#fff
    style B fill:#059669,color:#fff
    style C fill:#059669,color:#fff
    style D fill:#059669,color:#fff
```

Expected result:

```text
No cycle detected.
```

#### Complexity

For an adjacency-list representation:

| Metric | Complexity |
|---|---|
| Time Complexity | O(V + E) |
| Auxiliary Space | O(V) |
| Graph Storage | O(V + E) |

Where V represents vertices and E represents edges.

---

## ⚖️ Algorithm Comparison

| Algorithm | Purpose | Input | Output |
|---|---|---|---|
| Banker's Algorithm | Deadlock avoidance and safety analysis | Resource matrices | Safe state and sequence |
| Resource Allocation Graph | Resource dependency analysis | Processes and resources | Cycle or deadlock analysis |
| DFS Cycle Detection | Directed graph cycle detection | Vertices and edges | Cycle presence |

---

## 🔌 Python and C++ Integration

The project demonstrates cross-language integration by combining Python's application development capabilities with C++ algorithm implementations.

```mermaid
sequenceDiagram

    participant U as User
    participant S as Streamlit
    participant P as Python Utilities
    participant C as C++ Executable

    U->>S: Enter simulation input
    S->>P: Process input
    P->>C: Execute program using subprocess
    C->>C: Run selected algorithm
    C-->>P: Return algorithm output
    P-->>S: Processed results
    S-->>U: Display simulation results
```

### Why Python?

- Simplified application development.
- Streamlit integration.
- Input processing.
- Subprocess management.
- Interactive user interface.

### Why C++?

- Efficient algorithm execution.
- Support for matrices and graph data structures.
- Standard Template Library.
- Practical implementation of operating system algorithms.
- Strong control over algorithmic logic.

### Subprocess Communication

Python communicates with compiled C++ executables through the subprocess module.

An illustrative integration pattern is:

```python
import subprocess

result = subprocess.run(
    [executable_path],
    input=formatted_input,
    text=True,
    capture_output=True,
    check=True
)

print(result.stdout)
```

This example demonstrates the integration concept rather than reproducing the exact implementation in utils.py.

---

## 🛠️ Technology Stack

| Category | Technology | Purpose |
|---|---|---|
| Frontend | Streamlit | Interactive simulation interface |
| Application Language | Python | Application logic and integration |
| Algorithm Language | C++ | Core algorithm implementation |
| Process Integration | Python subprocess | Executable communication |
| Compiler | GNU g++ | C++ compilation |
| Build Automation | Bash | Compilation script |
| Version Control | Git & GitHub | Source code management |
| Domain | Operating Systems | Deadlock concepts |
| Data Structures | Matrices and Graphs | Resource and dependency representation |

---

## 📂 Repository Structure

```text
DeadlockSimulator/
│
├── app.py
├── utils.py
├── requirements.txt
├── README.md
│
├── cpp/
│   ├── C++ Algorithm Source Files
│   └── compile.sh
│
└── executables/
    └── Compiled C++ Binaries
```

### Module Responsibilities

| File / Directory | Responsibility |
|---|---|
| app.py | Streamlit application entry point |
| utils.py | Input parsing and subprocess management |
| requirements.txt | Python dependencies |
| cpp/ | C++ algorithm implementations |
| cpp/compile.sh | Compilation automation |
| executables/ | Generated executable binaries |

---

## 🚀 Installation

### Prerequisites

Ensure the following are installed:

- Python 3.8 or higher, subject to dependency compatibility.
- pip.
- GNU g++ or compatible C++ compiler.
- Bash-compatible terminal.
- Git.

For Windows, use a compatible C++ compiler and a Bash environment such as Git Bash or WSL.

### Step 1 — Obtain the Repository

Clone or download this repository using the GitHub Code menu.

Open a terminal in the project root directory.

### Step 2 — Create Virtual Environment

```bash
python -m venv venv
```

#### Windows PowerShell

```powershell
.\venv\Scripts\Activate.ps1
```

#### Linux / macOS

```bash
source venv/bin/activate
```

### Step 3 — Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4 — Verify Compiler Installation

```bash
g++ --version
```

### Step 5 — Compile C++ Modules

```bash
bash cpp/compile.sh
```

The compilation script generates the C++ executables inside the executables directory.

### Step 6 — Run Streamlit Application

```bash
streamlit run app.py
```

### Step 7 — Open Application

```text
http://localhost:8501
```

---

## ⚙️ Compilation Workflow

```mermaid
flowchart LR

    A["C++ Source Files"]
    B["compile.sh"]
    C["GNU g++ Compiler"]
    D["Compiled Executables"]
    E["Python Subprocess"]
    F["Streamlit Application"]

    A --> B --> C --> D
    D --> E --> F
```

The compilation script automates the process of converting C++ source files into executable programs.

The generated binaries are subsequently invoked by the Python application.

### Platform Compatibility

Compiled binaries are platform-dependent.

Executables generated on Windows may not run on Linux, and Linux executables may not run on Windows.

Recompile the C++ modules for the target operating system and ensure the Python application references the corresponding executable filenames.

---

## ☁️ Deployment Considerations

The Streamlit interface can be hosted using a compatible cloud environment.

Unlike a pure Python Streamlit application, DeadlockSimulator also requires compiled C++ executables.

### Deployment Workflow

```mermaid
flowchart LR

    A["GitHub Repository"]
    B["Hosting Environment"]
    C["Install Python Dependencies"]
    D["Compile C++ Modules"]
    E["Launch Streamlit"]
    F["Interactive Web Application"]

    A --> B --> C --> D --> E --> F
```

### Deployment Requirements

- Python runtime.
- Streamlit dependencies.
- Compatible C++ compiler or precompiled binaries.
- Executable file permissions.
- Correct executable paths.
- Subprocess execution support.

The target hosting environment must support the compilation and execution of the C++ modules.

For Streamlit Community Cloud, verify compiler availability and Linux binary compatibility before deployment.

---

## 📖 Usage

### Banker's Algorithm Simulation

1. Launch the application.
2. Select Banker's Algorithm.
3. Provide the process and resource information.
4. Enter the allocation matrix.
5. Enter the maximum demand matrix.
6. Provide the available resource vector.
7. Execute the simulation.
8. Review the system safety result and safe sequence.

### Resource Allocation Graph Simulation

1. Select the Resource Allocation Graph module.
2. Provide process and resource information.
3. Specify resource dependencies.
4. Execute the analysis.
5. Review the graph-based deadlock result.

### DFS Cycle Detection

1. Select the cycle detection module.
2. Provide graph vertices and directed edges.
3. Execute the algorithm.
4. Review whether the graph contains a cycle.

---

## 🧪 Testing Scenarios

The following scenarios can be used for functional and algorithm testing.

| Test ID | Module | Test Scenario | Expected Result |
|---|---|---|---|
| TC01 | Banker's Algorithm | Safe allocation state | Safe sequence exists |
| TC02 | Banker's Algorithm | Unsafe allocation state | No safe sequence |
| TC03 | Banker's Algorithm | All processes have zero remaining need | All processes can finish |
| TC04 | Banker's Algorithm | Single process with sufficient resources | Safe state |
| TC05 | RAG | Circular dependency with single-instance resources | Deadlock detected |
| TC06 | RAG | Graph without circular dependency | No deadlock |
| TC07 | DFS | Directed graph containing a cycle | Cycle detected |
| TC08 | DFS | Directed acyclic graph | No cycle |
| TC09 | DFS | Disconnected graph containing a cycle | Cycle detected |
| TC10 | DFS | Self-loop | Cycle detected |
| TC11 | Integration | Valid executable input | Algorithm output returned |
| TC12 | Integration | Missing executable | Execution failure handled or reported |
| TC13 | UI | Invalid simulation input | Validation behavior verified |
| TC14 | Build | Compile C++ modules | Executables generated |

These are proposed test scenarios, not verified automated test results.

---

## 🔧 Troubleshooting

| Problem | Possible Solution |
|---|---|
| Streamlit command not found | Install requirements or activate virtual environment |
| g++ command not found | Install a compatible C++ compiler |
| Bash command not found | Use Git Bash, WSL or a Linux terminal |
| Executable not found | Run cpp/compile.sh |
| Permission denied | Verify executable permissions |
| Exec format error | Recompile binaries for the current operating system |
| Subprocess execution error | Verify executable path and input format |
| Application not opening | Check Streamlit terminal output |
| Incorrect algorithm result | Verify resource matrices and graph inputs |

Check installed versions:

```bash
python --version

g++ --version

streamlit --version
```

On Linux, executable permissions may need to be configured:

```bash
chmod +x cpp/compile.sh
```

---

## 🔒 Reliability and Security Considerations

Recommended practices for subprocess-based applications include:

- Validate all simulation inputs.
- Reject invalid matrix dimensions.
- Reject negative resource quantities.
- Ensure allocation does not exceed maximum demand.
- Validate graph vertex indices.
- Use fixed executable paths.
- Avoid shell-based execution of untrusted input.
- Configure subprocess timeouts.
- Handle compilation and execution failures.
- Limit excessive resource usage.

These practices help improve application reliability and security.

---

## 📈 Applications

DeadlockSimulator can be used for:

- Operating Systems laboratory experiments.
- Academic demonstrations.
- Deadlock algorithm visualization.
- Resource allocation analysis.
- Graph algorithm practice.
- Technical interview preparation.
- Computer science education.
- Python and C++ integration experiments.

---

## 🔮 Future Enhancements

### Operating System Algorithms

- [ ] Resource request algorithm.
- [ ] Multiple-instance deadlock detection.
- [ ] Wait-for graph simulation.
- [ ] Deadlock recovery strategies.
- [ ] Resource preemption simulation.
- [ ] Deadlock prevention strategies.

### Visualization Enhancements

- [ ] Interactive Resource Allocation Graph rendering.
- [ ] Step-by-step Banker's Algorithm animation.
- [ ] DFS traversal animation.
- [ ] Dynamic resource allocation visualization.
- [ ] Safe sequence comparison.

### Software Engineering Enhancements

- [ ] Automated testing using Pytest.
- [ ] C++ unit testing.
- [ ] Input validation improvements.
- [ ] Subprocess timeout management.
- [ ] GitHub Actions CI/CD.
- [ ] Docker-based deployment.
- [ ] Cross-platform compilation automation.
- [ ] Simulation report export.

---

## 🎓 Learning Outcomes

This project demonstrates practical understanding of:

### Operating Systems

- Deadlock fundamentals.
- Coffman conditions.
- Deadlock avoidance.
- Deadlock detection.
- Resource allocation.
- Safe and unsafe states.
- Banker's Algorithm.
- Resource Allocation Graphs.

### Data Structures and Algorithms

- Matrix manipulation.
- Directed graphs.
- Graph traversal.
- Depth-First Search.
- Recursion.
- Cycle detection.
- Time and space complexity analysis.

### Software Development

- Python programming.
- C++ programming.
- Streamlit application development.
- Cross-language integration.
- Subprocess management.
- Modular software architecture.
- Compilation automation.
- Software testing and debugging.
- Git and GitHub.

---

## 🤝 Contributing

Contributions, suggestions and bug reports are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Implement the changes.
4. Commit and push the changes.
5. Open a pull request.

---

## 👨‍💻 Developer

### Ajay Kumar Yerragunta

Information Technology Undergraduate  
Vasavi College of Engineering, Hyderabad

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/YerraguntaAjayKumar)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/ajaykumaryerragunta)
[![Portfolio](https://img.shields.io/badge/Portfolio-111827?style=for-the-badge&logo=githubpages&logoColor=white)](https://yerraguntaajaykumar.github.io/Myportfolio/)
[![LeetCode](https://img.shields.io/badge/LeetCode-FFA116?style=for-the-badge&logo=leetcode&logoColor=black)](https://leetcode.com/u/I_ajay/)

---

## 🙏 Acknowledgments

- Operating Systems academic resources.
- Python documentation.
- C++ Standard Library.
- GNU Compiler Collection.
- Streamlit documentation.

---

<div align="center">

### 🔒 Understand Deadlocks. Master Resource Allocation.

**DeadlockSimulator — Interactive Operating System Learning Platform**

Built with Python, C++, Streamlit and Algorithmic Problem Solving.

⭐ Star this repository if you find it useful!

</div>
