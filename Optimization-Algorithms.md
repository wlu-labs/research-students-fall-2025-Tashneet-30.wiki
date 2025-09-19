# 🔹 Optimization Algorithms  

We use **metaheuristic swarm intelligence algorithms** to solve the multi-objective scheduling problem.  

---

## 🦌 Red Deer Algorithm (RDA)  
- Inspired by **mating and fighting behavior** of Scottish red deer.  
- Phases:  
  1. **Roaring phase** → explore search space.  
  2. **Fighting phase** → stronger solutions dominate.  
  3. **Harem & mating** → new offspring solutions.  
- Balances **exploration (searching broadly)** and **exploitation (focusing on best candidates)**.  

---

## 🐦 Particle Swarm Optimization (PSO)  
- Inspired by **flocking/swarming behavior** of birds/fish.  
- Each solution = “particle” influenced by:  
  - Its personal best (pbest).  
  - The global best (gbest).  
- Faster convergence but risk of **local optima**.  

---

## ⚖️ RDA vs PSO in EV Scheduling  
- **Decision Variables:** Charging/discharging rate (ρt) for each EV at each time slot.  
- **Objective Functions:**  
  - Minimize charging cost.  
  - Minimize grid losses.  
  - Maximize SoC satisfaction.  

- **RDA:** Strong exploration + exploitation → avoids local minima.  
- **PSO:** Faster convergence but weaker global exploration.  
