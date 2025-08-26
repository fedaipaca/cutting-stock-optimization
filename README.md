## Overview
Optimizing the cutting of stock rolls to minimize waste. The solution employs two optimization approaches:
1. **Collaborative Agent-Based Optimization**
2. **Hyper Meta-Heuristic Optimization**

The implemented solution uses the `mealpy` library to apply optimization algorithms such as Simulated Annealing (SA), Genetic Algorithm (GA), and Particle Swarm Optimization (PSO). The performance of these methods is evaluated based on waste minimization and computational efficiency.

---
## How to Run the Application

### Running with Test Cases
To run the application with predefined test cases:
1. Ensure the `test_cases.json` file is present in the same directory as the notebook.
2. Uncomment the following line in the code:
   ```python
   run_for_tests()
   ```
3. Modify the `for` loop in the `run_for_tests()` function to select specific test cases:
    ```python
   for test_case in test_cases[4:5]:  # Adjust the range to select desired test cases
   ```

### Running with Custom Inputs
To run the application with custom inputs:

1. Uncomment the following line in the code:
```python
# run_with_custom_inputs()
```
2. Modify the `ROLL_LENGTH` and `DEMAND_LIST` variables in the `run_with_custom_inputs()` function:
```python
ROLL_LENGTH = 1000  # Set the stock roll length
DEMAND_LIST = [106, 187, 914, 106, 33, 18, ...]  # Provide the custom demand list
```

---

## Problem Definition
The problem involves:
- **Stock Roll Length**: The length of the stock rolls available for cutting.
- **Demand List**: A list of lengths that need to be cut from the stock rolls.

### Objective
The goal is to minimize:
1. **Total Waste**: The leftover material after cutting.
2. **Number of Rolls Used**: The total number of stock rolls required to fulfill the demand.

The solution defines an **objective function** that calculates the total waste for a given cutting order. This function is used by the optimization algorithms to evaluate and improve solutions.

---

## Optimization Approaches

### 1. Collaborative Agent-Based Optimization
This approach uses multiple agents running the same optimization algorithm (e.g., Simulated Annealing). Each agent independently searches for the best solution, and their results are compared to identify the optimal cutting order.

- **Key Parameters**:
  - Number of agents: 3
  - Optimization algorithm: Simulated Annealing (`OriginalSA`)

- **Performance Metrics**:
  - Total waste (calculated and fitness-based)
  - Number of rolls used

### 2. Hyper Meta-Heuristic Optimization
This approach combines multiple optimization algorithms to explore the solution space. Each algorithm contributes its unique strengths to find the best solution.

- **Key Parameters**:
  - Algorithms used: Simulated Annealing (`OriginalSA`), Genetic Algorithm (`BaseGA`), Particle Swarm Optimization (`OriginalPSO`)

- **Performance Metrics**:
  - Total waste (calculated and fitness-based)
  - Number of rolls used

---

## Results and Analysis

### Collaborative Agent-Based Optimization
- **Optimizer**: Simulated Annealing (`OriginalSA`)
- **Results**:
  - **Rolls Used**: 85
  - **Total Waste**: 68,840 meters
  - **Computational Efficiency**: Moderate (based on the simplicity of SA and the number of agents)

### Hyper Meta-Heuristic Optimization
- **Optimizers**: 
  - Simulated Annealing (`OriginalSA`)
  - Genetic Algorithm (`BaseGA`)
  - Particle Swarm Optimization (`OriginalPSO`)
- **Results**:
  - **Simulated Annealing**:
    - Rolls Used: 84
    - Total Waste: 63,240 meters
  - **Genetic Algorithm**:
    - Rolls Used: 80
    - Total Waste: 40,840 meters
  - **Particle Swarm Optimization**:
    - Rolls Used: 84
    - Total Waste: 63,240 meters
- **Computational Efficiency**:
  - Genetic Algorithm performed the best in terms of waste minimization.
  - Simulated Annealing and Particle Swarm Optimization showed similar performance but were less efficient than GA.

---

## Best Performing Method
The **Genetic Algorithm (`BaseGA`)** emerged as the best-performing method:
- **Lowest Total Waste**: 40,840 meters
- **Fewest Rolls Used**: 80
- **Computational Efficiency**: High, as it achieved the best results with fewer iterations compared to other methods.

---

## Conclusion
The implemented solution effectively minimizes waste and optimizes the cutting process. The **Hyper Meta-Heuristic Optimization** approach, particularly the **Genetic Algorithm**, provides the best results in terms of waste minimization and computational efficiency. The **Collaborative Agent-Based Optimization** approach is simpler but less effective in this context.

### Hyperparameter Tuning
The results presented in this report were obtained using the default hyperparameters provided by the `mealpy` library for each optimization algorithm. While these defaults yield satisfactory performance, fine-tuning the hyperparameters (e.g., population size, mutation rate, cooling schedule) could potentially lead to even better results in terms of waste minimization and computational efficiency. Future work should explore hyperparameter optimization to further enhance the solution's effectiveness.

### Future Improvements for Collaborative Optimization

For the collaborative approach, a new strategy can be introduced to enhance performance. This strategy involves **sharing the best results among agents after each epoch**. By doing so, the best result from the current epoch can serve as the new baseline for subsequent epochs, allowing agents to focus on refining and improving the shared solution.

#### Implementation Suggestions:
1. **New Optimizer in `mealpy`**:
    - Extend the `mealpy` library by implementing a custom optimizer that supports inter-agent communication and result sharing.
    - Modify existing algorithms to include a mechanism for exchanging and updating the best solution among agents.

2. **Custom Heuristic Implementations**:
    - Develop a custom heuristic that integrates result-sharing logic into the optimization process.
    - Use this heuristic to dynamically adjust search parameters based on the shared best solution, improving convergence speed and solution quality.

This approach has the potential to significantly improve the effectiveness of the **Collaborative Agent-Based Optimization** by leveraging collective intelligence and reducing redundant exploration of suboptimal solutions.

---
