# Bilevel Stackelberg Game for Optimal Cyber-Physical Security Investment in Process Control Networks

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Optimization: HiGHS](https://img.shields.io/badge/Solver-HiGHS%20via%20SciPy-green.svg)](https://highs.dev/)

This repository contains code and parameterized benchmark data for the manuscript “Bilevel Stackelberg Game for Optimal Cyber-Physical Security Investment in Process Control Networks.”

## 1. Overview and Theoretical Framework

Cyber-Physical Systems (CPS) and Industrial Control Systems (ICS) face increasingly sophisticated, coordinated cyber-physical threats. Defending such networks requires allocating constrained defensive budgets across combinatorial security control candidates under strategic, adversarial behavior.

```
                      +---------------------------------------+
                      |       LEADER (System Defender)        |
                      |       Minimizes Model-Based Risk      |
                      |    Subject to: Budget Constraint B    |
                      |       Decisions: x_j in {0, 1}        |
                      +-------------------+-------------------+
                                          |
                      Defensive Strategy  |  Observed by
                      Investment Profile  |  Attacker
                                          v
                      +-------------------+-------------------+
                      |      FOLLOWER (Strategic Attacker)    |
                      |     Maximizes Attack Utility U_A      |
                      |        Decisions: 0 <= y_i <= 1       |
                      +-------------------+-------------------+
```

### Core Mathematical Methodology
1. **Bilevel Stackelberg Security Game (SSG):** Modeled as a leader-follower non-cooperative game where the defender selects binary security investments $x_j \in \{0, 1\}$ from NIST SP 800-53 controls, and the attacker allocates normalized effort $y_i \in [0, 1]$ across assets subject to an effort budget.
2. **Strong Duality Reformulation:**  For fixed defender decisions, the follower solves a feasible, bounded linear program. Strong duality relates the primal and dual optimal objective values.
3. **Big-$M$ Linearization:** The MILP uses disjunctive Big-$M$ constraints to encode complementarity. Equivalence requires valid bounds for the quantities in those constraints. The reported sensitivity comparison covers only the tested nominal budget pair.
4. **Solver setting:** The script requests a relative MIP gap tolerance of $10^{-4}$. This setting is not an achieved gap. If the solver interface does not return a gap, the legacy script can record the requested tolerance or zero as a fallback. Without the original solver records, these entries cannot be verified as achieved gaps.

---

## 2. Repository Structure (Flat Single-Root Directory)

The repository contains the experiment script, parameterized benchmark inputs, saved numerical results, and archived figures:

```
cps-ssg-optimization/
├── README.md                       # Complete documentation and reproduction guide
├── LICENSE                         # MIT License
├── run_experiments_v40.py          # Complete optimization engine & experiment driver
├── cps_stc4.xlsx                   # Parameterized TEP-inspired benchmark inputs
├── ssg_computational_results.xlsx  # Saved benchmark results
├── Figure_1_Pareto_Front.png       # Archived comparison across defender budgets
├── Figure_2_Budget_Heatmap.png     # Archived risk scores across budget pairs
├── Figure_3_BigM_Analysis.png      # Archived Big-M sensitivity plot
├── Figure_3_BigM_Analysis.pdf      # PDF version of the archived Big-M plot
└── Figure_4_Target_Shifting.png    # Archived normalized effort by asset
```

### File Inventory Details
* **`run_experiments_v40.py`**:Legacy experiment script that reads the benchmark workbook, builds and solves the MILP, and exports numerical results and plots.
* **`cps_stc4.xlsx`**: Parameterized ten-asset Tennessee Eastman Process (TEP)-inspired benchmark with 35 asset-specific deployment options mapped to 18 distinct NIST SP 800-53 Rev. 5 control identifiers. The Game_Parameters sheet retains legacy notes in cells D4:E5. The attacker budget limits weighted effort, not the number of targeted assets, and the saved Big-M sensitivity results apply only to the tested nominal budget pair.
* **`ssg_computational_results.xlsx`**: Saved benchmark outputs, not original solver logs. The exact link between the saved workbook and the historical run environment has not been established.
  * `Pareto_and_Benchmarks`: Model-based risk scores for tested defender budgets from 0 to 600, heuristic comparisons, and recorded solver fields. `Solve_Time_Sec` measures the MILP solver call, not the full workflow.
  * `Bilevel_Heatmap`: Model-based risk scores across tested defender and attacker budget pairs.
  * `Big_M_Sensitivity`: Objective scores and recorded solver-call times for the tested Big-M values at the nominal budget pair.
  * `Target_Shifting`: Solver-returned normalized effort by asset. These values are not attack probabilities and need not sum to one.
* **Archived figures:** These plots retain legacy labels and differ from the revised manuscript figures. Labels such as “Expected Post-Attack Damage” refer to model-based risk scores, not calibrated losses. “Solution Invariance” should be read only as objective-score agreement to the reported precision for the tested nominal configuration.

---

## 3. System Requirements & Installation

The exact Python and package versions used for the saved historical runs have not been verified. A supported Python-version range has not been established.

### Dependencies and installation

Install the dependencies with `python -m pip install numpy pandas openpyxl "scipy>=1.9" matplotlib`.

The script calls `scipy.optimize.milp`, which uses HiGHS through SciPy. A separate `highspy` installation is not required.

---

## 4. Execution and Replication

To run the benchmark, copy `run_experiments_v40.py` and `cps_stc4.xlsx` into a separate working directory. From that directory, run `python run_experiments_v40.py`.

The script writes `ssg_computational_results.xlsx` and the legacy figure files to the current working directory and can overwrite existing files with those names. Keep the archived workbook unchanged. A fresh run need not reproduce historical runtimes or the same solver-returned allocations.

---

## 5. Reported Benchmark Outputs

- The tested defender budgets range from 0 to 600. The saved MILP risk scores range from 2.109210 to 3.038567.
- At a defender budget of 600, the saved MILP risk score is 2.109210, 24.35% below the implemented CVSS-ranked heuristic and 19.50% below the implemented greedy heuristic.
- At the nominal defender budget of 120 and attacker budget of 50, the saved objective scores for Big-M values of 1.5, 2, 5, 10, 50, 100, 500, and 1000 all round to 2.884420. This agreement does not establish general numerical robustness or identical solutions.

---

## 6. Contact & Authorship

* **Mohammad Amin Tabrizian**  *(First Author)*
  
  School of Industrial Engineering, College of Engineering, University of Tehran, Tehran, Iran  
  Email: `ma.tabrizian@ut.ac.ir`
  
  Department of Industrial Engineering, Sharif University of Technology, Tehran, Iran  
  Email: `ma.tabrizian.04@sharif.edu`

* **Mahya Omidifar**  
  School of Industrial Engineering, College of Engineering, University of Tehran, Tehran, Iran  
  Email: `mahya.omidi.far@ut.ac.ir`

* **Dr. Jalal Delaram** *(Corresponding Author)*  
  Assistant Professor, School of Industrial Engineering, College of Engineering, University of Tehran, Tehran, Iran  
  Email: `delaram@ut.ac.ir`

---

## 7. License

This project is licensed under the terms of the **MIT License**. See the [LICENSE](LICENSE) file for details.
