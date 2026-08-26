# Deep Tech Lab

> A hands-on technical learning and research lab exploring **software engineering, artificial intelligence, cybersecurity, satellite communications, quantum computing, and their intersections**.

---

## About

**Deep Tech Lab** is my long-term technical learning, experimentation, and research repository.

The objective is not simply to complete courses or collect certifications. The goal is to build a strong understanding of the underlying concepts and demonstrate that knowledge through:

* Technical notes
* Coding exercises
* Hands-on laboratories
* Simulations
* Experiments
* Research reproductions
* Engineering projects
* Security labs
* Technical reports
* Open-source work

The repository will evolve from rebuilding fundamental software-engineering skills to exploring advanced areas of deep technology.

---

## Learning Philosophy

The core principle of this repository is:

```text
                    LEARN
                      │
                      ▼
                  UNDERSTAND
                      │
                      ▼
                   PRACTICE
                      │
                      ▼
                    BUILD
                      │
                      ▼
                    TEST
                      │
                      ▼
                 DOCUMENT
                      │
                      ▼
                  REFLECT
                      │
                      ▼
                  RESEARCH
```

A topic is not considered properly learned simply because I have watched a course or read documentation.

Whenever practical, each concept should result in a tangible artefact:

```text
Concept
   │
   ├── Notes
   ├── Exercises
   ├── Implementation
   ├── Experiment
   └── Project
```

---

# Areas of Study

The repository is organised around several interconnected technical domains.

```text
                           DEEP TECH LAB
                                │
              ┌─────────────────┼─────────────────┐
              │                 │                 │
              ▼                 ▼                 ▼
        SOFTWARE             AI / ML        CYBERSECURITY
       ENGINEERING
              │                 │                 │
              └─────────────────┼─────────────────┘
                                │
                         CRYPTOGRAPHY
                                │
                ┌───────────────┴───────────────┐
                │                               │
                ▼                               ▼
        SATELLITE / SPACE                 QUANTUM
        COMMUNICATIONS                   COMPUTING
                │                               │
                │                               │
                └───────────────┬───────────────┘
                                │
                                ▼
                         APPLIED RESEARCH
                                │
                                ▼
                   AI + SECURITY + SPACE
                         + QUANTUM
```

### 1. Software Engineering

Foundational engineering skills required to build reliable systems.

Topics include:

* Python
* C/C++
* Data structures and algorithms
* Object-oriented programming
* Software architecture
* APIs
* Databases
* Testing
* Debugging
* Git
* Linux
* Docker
* CI/CD
* System design

---

### 2. Artificial Intelligence & Machine Learning

Study and implementation of modern AI systems.

Topics include:

* Mathematics for ML
* Statistics
* Linear algebra
* Classical machine learning
* Deep learning
* Neural networks
* Computer vision
* Natural language processing
* Transformers
* Large language models
* Retrieval-Augmented Generation
* AI agents
* Model evaluation
* MLOps
* AI security

---

### 3. Cybersecurity

Understanding how systems are attacked, defended, monitored, and secured.

Topics include:

* Networking
* Linux security
* Cryptography
* Authentication
* Authorisation
* Web security
* Network security
* Vulnerability assessment
* Penetration testing
* Threat modelling
* Security monitoring
* Incident response
* Malware analysis
* Cloud security
* Application security
* AI security

All offensive-security experimentation will be performed only in authorised and controlled environments.

---

### 4. Cryptography

The mathematical and engineering foundations behind secure communication.

Topics include:

* Symmetric cryptography
* AES
* Hash functions
* HMAC
* Public-key cryptography
* RSA
* Elliptic-curve cryptography
* Digital signatures
* PKI
* TLS
* Key exchange
* Randomness
* Post-quantum cryptography
* Quantum cryptography

---

### 5. Satellite Communications

Study of communication systems used in space and ground infrastructure.

Topics include:

* Orbital mechanics fundamentals
* LEO / MEO / GEO
* Electromagnetic waves
* RF fundamentals
* Antennas
* Modulation
* Digital communications
* Link budgets
* Noise
* SNR
* Eb/N0
* BER
* Doppler
* Propagation
* Channel coding
* Software-defined radio
* Ground stations
* Space communication protocols
* CCSDS standards
* Satellite cybersecurity

---

### 6. Quantum Computing

Study of quantum information and programmable quantum systems.

Topics include:

* Complex numbers
* Linear algebra
* Probability
* Qubits
* Superposition
* Measurement
* Entanglement
* Quantum gates
* Quantum circuits
* Quantum algorithms
* Quantum Fourier Transform
* Grover's algorithm
* Shor's algorithm
* Variational algorithms
* Quantum error
* Error mitigation
* Quantum error correction
* Qiskit
* Quantum machine learning

---

### 7. Quantum Communication

A specialised area connecting quantum information with secure communications.

Topics include:

* Quantum key distribution
* BB84
* E91
* Decoy-state QKD
* Quantum channels
* QBER
* Secret-key rates
* Finite-key analysis
* Free-space optical communication
* Atmospheric effects
* Detector vulnerabilities
* Side channels
* Satellite QKD
* Quantum-safe communication

---

# Learning Roadmap

The learning path is intentionally progressive.

```text
                         FOUNDATION
                              │
                              ▼
                  SOFTWARE ENGINEERING
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
             PYTHON                      LINUX / GIT
                │                           │
                └─────────────┬─────────────┘
                              ▼
                     COMPUTER SCIENCE
                              │
                              ▼
                         NETWORKING
                              │
                ┌─────────────┴─────────────┐
                ▼                           ▼
              AI/ML                    CYBERSECURITY
                │                           │
                └─────────────┬─────────────┘
                              ▼
                         CRYPTOGRAPHY
                              │
                 ┌────────────┴────────────┐
                 ▼                         ▼
          SATELLITE SYSTEMS          QUANTUM COMPUTING
                 │                         │
                 ▼                         ▼
             RF / SDR                     QKD
                 │                         │
                 └────────────┬────────────┘
                              ▼
                     APPLIED RESEARCH
                              │
                              ▼
               AI + CYBER + SPACE + QUANTUM
```

The sequence may change as knowledge gaps and research interests become clearer.

---

# Repository Structure

```text
deep-tech-lab/
│
├── README.md
│
├── 00-foundations/
│   ├── programming/
│   ├── computer-science/
│   ├── mathematics/
│   ├── linux/
│   └── git/
│
├── 01-python/
│   ├── notes/
│   ├── exercises/
│   ├── experiments/
│   └── projects/
│
├── 02-computer-science/
│   ├── data-structures/
│   ├── algorithms/
│   ├── operating-systems/
│   ├── databases/
│   └── networking/
│
├── 03-ai/
│   ├── mathematics/
│   ├── machine-learning/
│   ├── deep-learning/
│   ├── computer-vision/
│   ├── nlp/
│   ├── llms/
│   ├── agents/
│   ├── mlops/
│   └── projects/
│
├── 04-cybersecurity/
│   ├── fundamentals/
│   ├── networking/
│   ├── cryptography/
│   ├── web-security/
│   ├── network-security/
│   ├── defensive-security/
│   ├── offensive-security/
│   ├── security-labs/
│   └── projects/
│
├── 05-satellite/
│   ├── orbital-mechanics/
│   ├── signals/
│   ├── digital-communications/
│   ├── rf/
│   ├── link-budgets/
│   ├── sdr/
│   ├── ccsds/
│   ├── satellite-security/
│   └── projects/
│
├── 06-quantum/
│   ├── mathematics/
│   ├── quantum-information/
│   ├── quantum-computing/
│   ├── qiskit/
│   ├── quantum-algorithms/
│   ├── qml/
│   ├── qkd/
│   └── projects/
│
├── 07-research/
│   ├── papers/
│   ├── paper-reproductions/
│   ├── experiments/
│   ├── technical-reports/
│   └── literature-reviews/
│
├── 08-projects/
│   ├── project-01/
│   ├── project-02/
│   └── ...
│
└── 09-certifications/
    ├── notes/
    ├── labs/
    └── exam-preparation/
```

---

# Daily Learning Log

This repository will also document the learning process.

The objective is to maintain a concise technical record rather than simply posting activity updates.

A typical entry should answer:

```text
What did I learn?
What did I implement?
What did I understand?
What was difficult?
What remains unclear?
What will I do next?
```

Example:

```text
Day 001 — Python Foundations

Learned:
- Functions
- Lists
- Dictionaries
- Exception handling

Built:
- CLI calculator
- Input validation

Key understanding:
- Functions should have clear responsibilities.
- Exceptions should be handled at appropriate boundaries.

Still unclear:
- Context managers
- Decorators

Next:
- Object-oriented programming
```

---

# Project Standards

Projects should progressively move from simple implementations to research-oriented systems.

Whenever applicable, projects should include:

```text
README
│
├── Problem statement
├── Background
├── Requirements
├── Architecture
├── Implementation
├── Experiments
├── Results
├── Testing
├── Limitations
├── Security considerations
└── References
```

The goal is to demonstrate not only **what was built**, but also **why it was built and how it was evaluated**.

---

# Research Methodology

For research-oriented work, the process will be:

```text
Research Question
       │
       ▼
Literature Review
       │
       ▼
Hypothesis / Objective
       │
       ▼
Methodology
       │
       ▼
Implementation
       │
       ▼
Experiment
       │
       ▼
Results
       │
       ▼
Analysis
       │
       ▼
Limitations
       │
       ▼
Conclusion
       │
       ▼
Future Work
```

Where possible, experiments will include reproducible code, documented assumptions, datasets, parameters, and evaluation metrics.

---

# Tools & Technologies

The technology stack will evolve with the learning roadmap.

### Programming

```text
Python
C
C++
SQL
Bash
```

### AI/ML

```text
NumPy
pandas
SciPy
scikit-learn
PyTorch
Transformers
```

### Cybersecurity

```text
Linux
Kali Linux
Wireshark
Burp Suite
Ghidra
Nmap
Docker
```

### Satellite / Communications

```text
GNU Radio
SDR
Python
MATLAB / GNU Octave
Orbital simulation tools
CCSDS standards
```

### Quantum

```text
Qiskit
NumPy
SciPy
IBM Quantum
```

The toolset is not fixed. Tools will be selected based on the problem rather than used merely for the sake of technology exposure.

---

# Certification Strategy

Certifications will be treated as **validation of knowledge**, not as substitutes for practical experience.

The intended progression may include areas such as:

```text
Networking
    ↓
Cybersecurity
    ↓
Cloud / AI
    ↓
Advanced Security
    ↓
Quantum / Research credentials
```

Certification choices will be made based on:

* Industry relevance
* Practical value
* Career objectives
* Cost
* Current certification validity
* Existing technical capability

---

# Engineering Principles

This repository follows several principles:

### 1. Understand before memorising

Conceptual understanding is more valuable than memorising commands.

### 2. Build before claiming proficiency

Whenever possible, knowledge should be demonstrated through implementation.

### 3. Measure instead of assuming

Experiments should produce observable results.

### 4. Document failures

Failed experiments are useful when the cause and lessons are documented.

### 5. Security by default

Security implications should be considered during system design rather than added afterwards.

### 6. Reproduce before extending

When studying research, first attempt to reproduce the relevant result before proposing modifications.

### 7. Use primary sources

Prefer:

* standards
* academic papers
* official documentation
* technical specifications
* reputable educational resources

over unsupported summaries.

---

# Current Status

```text
Software Engineering       [░░░░░] Starting
Python                     [░░░░░] Starting
Computer Science           [░░░░░] Starting
Networking                 [░░░░░] Starting
AI / Machine Learning      [░░░░░] Starting
Cybersecurity              [░░░░░] Starting
Cryptography               [░░░░░] Starting
Satellite Communications  [░░░░░] Starting
Quantum Computing          [░░░░░] Starting
Quantum Communication      [░░░░░] Starting
Research                   [░░░░░] Starting
```

Progress will be updated based on demonstrated capability rather than time spent.

---

# Long-Term Objective

The long-term objective is to develop into an engineer capable of working across the intersection of:

```text
                    ┌───────────────────┐
                    │   ARTIFICIAL      │
                    │   INTELLIGENCE    │
                    └─────────┬─────────┘
                              │
                              │
        ┌─────────────────────┼─────────────────────┐
        │                     │                     │
        ▼                     ▼                     ▼
┌───────────────┐      ┌──────────────┐      ┌───────────────┐
│ CYBERSECURITY │      │  DEEP TECH   │      │   QUANTUM     │
└───────┬───────┘      │   SYSTEMS    │      │  TECHNOLOGY   │
        │              └──────┬───────┘      └───────┬───────┘
        │                     │                      │
        └─────────────────────┼──────────────────────┘
                              │
                              ▼
                    ┌──────────────────┐
                    │    SATELLITE     │
                    │ COMMUNICATIONS   │
                    └──────────────────┘
```

The eventual focus is on **applied deep technology**, particularly systems where AI, cybersecurity, space communications, and quantum technologies intersect.

---

# Status

**Repository:** Active
**Purpose:** Learning · Engineering · Experimentation · Research
**Focus:** Deep Technology
**Approach:** Learn → Build → Test → Document → Research

---

## Disclaimer

Security experiments are intended for authorised and controlled environments only.

Research results, simulations, and implementations should not be interpreted as production-ready systems without appropriate validation, testing, threat modelling, and independent review.
