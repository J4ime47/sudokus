# Solving Sudoku Using Simulated Annealing

A computational physics project developed in C by Jaime Jiménez Pérez. The goal is to solve Sudoku puzzles using **Simulated Annealing (SA)**, a stochastic optimisation technique inspired by statistical physics.

The idea is to turn a logic puzzle into an energy minimisation problem, so that a minimum-energy configuration corresponds to a solved Sudoku puzzle.

## Project presentations

- [English presentation (PDF)](slides/sudokus_slides_english.pdf)
- [Spanish presentation (PDF)](slides/sudokus_slides_spanish.pdf)

## 1. Sudoku as an optimisation problem

A Sudoku is a $9\times9$ grid filled with digits from 1 to 9. Given a set of fixed clues, the empty cells must be filled without repeating any digit in a row, column or $3\times3$ subgrid.

### Configuration space

Without any constraints, there are $9^{81}\approx 2\times10^{77}$ possible configurations of a complete grid. However, we can greatly reduce this space by keeping the clues fixed and requiring every subgrid to be valid from the outset.

If $n_b$ is the number of unfixed cells in subgrid $b$, the configuration space considered by the algorithm contains

$$
|\Omega|=\prod_{b=1}^{9}n_b!
$$

configurations, assuming that the clues in each subgrid are valid. This leaves only the requirement that no digits repeat within rows or columns.

### Initial configuration

To construct the initial configuration, we fill the empty cells of each subgrid with the missing digits in ascending order. Each subgrid therefore contains every digit from 1 to 9 exactly once, and the original clues remain unchanged.

### Energy function

We define the energy of a configuration $C_\alpha$ as the total number of repeated entries across its rows and columns:

$$
E(C_\alpha)=\sum_{i=1}^{9}\left[E_r(i)+E_c(i)\right],
$$

where $E_r(i)$ and $E_c(i)$ count the excess occurrences of digits in row $i$ and column $i$, respectively. For example, a digit appearing three times in a row contributes two units of energy.

There is no need to include a term for the subgrids, since the algorithm ensures that they remain valid throughout the simulation.

By construction, $E\geq 0$, and any configuration with $E=0$ is a solution to the Sudoku puzzle.

## 2. Physical basis of Simulated Annealing

In statistical physics, the probability of finding a system in a configuration $C_\alpha$ with energy $E(C_\alpha)$ at temperature $T$ follows the Boltzmann distribution:

$$
P(C_\alpha)=\frac{e^{-\beta E(C_\alpha)}}{Z},
\qquad \beta=\frac{1}{k_B T},
$$

where $k_B$ is the Boltzmann constant and $Z$ is the partition function, which normalises the distribution:

$$
Z=\sum_{C\in\Omega}e^{-\beta E(C)}.
$$

As the temperature decreases (and $\beta$ increases), lower-energy configurations become increasingly probable. The Metropolis algorithm does not require us to calculate $Z$ explicitly, since it cancels out in the ratio of probabilities between configurations.

Unlike a search that accepts only improvements, Simulated Annealing can temporarily accept higher-energy configurations. This helps the algorithm escape local minima and continue exploring the configuration space.

## 3. Algorithm implementation

### Trial moves

At each Monte Carlo step:

1. Randomly select a $3\times3$ subgrid.
2. Select two unfixed cells within that subgrid and swap their values.
3. Calculate the energy difference between the candidate and current configurations:

   $$
   \Delta E=E(C_{\text{candidate}})-E(C_{\text{current}}).
   $$

This swap preserves both the clues and the validity of the subgrids. Furthermore, only the energy contributions of the affected rows and columns can change, allowing $\Delta E$ to be calculated incrementally.

### Metropolis acceptance criterion

A trial move is accepted with probability

$$
P_{\text{acceptance}}=\min(1,e^{-\beta\Delta E}).
$$

- If $\Delta E\leq 0$, the move is always accepted.
- If $\Delta E>0$, the move is accepted with probability $e^{-\beta\Delta E}$.

At high temperatures, more energy-increasing moves are accepted, encouraging exploration. As the system cools, these moves become less probable and the search increasingly favours low-energy configurations.

### Cooling schedule

1. Start at a high temperature (a small value of $\beta$).
2. Perform a number of Monte Carlo steps at constant temperature to allow the system to thermalise.
3. Reduce the temperature by increasing $\beta$.
4. Repeat the process until the energy reaches zero.

The current implementation starts with $\beta=0.01$, performs blocks of 1,000 steps and increases $\beta$ by 0.01 after each block. If the energy remains unchanged for 15 consecutive blocks, the cooling parameter is reset to a high-temperature value to try to escape stagnation, while retaining the current grid.

## 4. Results

The presentation compares three Sudoku puzzles of differing difficulty (easy, medium and extreme) by tracking their energy and the percentage of accepted trial moves.

### Energy evolution

![Energy evolution for three difficulty levels](plots/energy_final_english.png)

In the examples shown, the easy and medium puzzles reach zero energy after approximately 50,000 Monte Carlo steps. The extreme puzzle stagnates near an energy of 2 before an increase in energy allows the search to resume and reach a solution after approximately 125,000 steps.

### Acceptance rate evolution

![Percentage of accepted trial moves for three difficulty levels](plots/acceptance_final_english.png)

The acceptance rate generally decreases during cooling. In the extreme case, an increase in acceptance coincides with the rise in energy, before the search continues towards the solution.

These results correspond to the individual runs shown in the presentation. The number of steps required depends on the puzzle, the random seed and the algorithm parameters.

## 5. Conclusions

- A good understanding of the problem is essential for designing a suitable energy function.
- Solving the puzzle does not require training a model on examples of solved Sudoku puzzles.
- Ensuring that all subgrids are valid from the initial configuration greatly reduces the search space.
- The method can become trapped in local minima if cooling is too fast or there are insufficient thermalisation steps. It does not guarantee a solution within a finite number of steps.

## 6. Future work (2027): convolutional neural networks

Next year, my goal is to integrate **convolutional neural networks (CNNs)** and computer vision techniques with the existing solver.

The idea is to allow a user to submit a screenshot of an unsolved Sudoku and automatically receive the completed puzzle. The system will need to:

1. Detect the Sudoku grid in the image and separate its 81 cells.
2. Use a convolutional neural network to recognise the given digits and distinguish empty cells.
3. Convert the extracted information into a $9\times9$ matrix that the Simulated Annealing algorithm can process.
4. Solve the puzzle and return the completed grid.

This will combine deep learning for image recognition with stochastic optimisation based on statistical physics, removing the need to enter the Sudoku digits manually.

This feature is planned for 2027 and has not yet been implemented.

## Bibliography and acknowledgements

- Alfonso Tarancón, *Física Computacional* (Computational Physics, 2026), Simulated Annealing chapter, Section 13.2.1.
- Special thanks to Marco Fernández da Silva and Alberto Aleta Casas.
