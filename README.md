# DAA-ASSIGNMENT-4-LAB
# ✈️ Airline Crew Scheduling — Backtracking & NP-Hard Problem Solving

This repository contains the complete implementation of the **Airline Crew Scheduling** assignment using **Backtracking (Constraint Satisfaction)**.  
The project models a real-world NP-hard scheduling problem and includes:

- Full backtracking implementation  
- Constraint satisfaction  
- Profiling (time, memory, recursion depth)  
- Visualization (Gantt chart + scaling graphs)  
- Complexity analysis  
- Summary and documentation  
- Graphs and tables required for Task 3  

---

# 📘 **Assignment Overview**

Airline Crew Scheduling involves assigning flights to available crew members while respecting operational constraints.

This assignment focuses on a simplified version of the problem but preserves the **NP-hard nature** of real-world scheduling.

---

# 📌 **Task 1: Backtracking-Based Crew Scheduling**

### ✔ Problem Definition

Assign a set of flights to available crew members while satisfying:

- **No overlapping flights**
- **Minimum rest time** between flights (e.g., 1 hour)
- *(Optional)* Minimize cost or maximize fairness

### ✔ Input Example

```python
flights = [
    ('F1', 9, 11),
    ('F2', 10, 12),
    ('F3', 13, 15),
    ('F4', 16, 18)
]

crew_members = ['C1', 'C2', 'C3']


📌 Algorithmic Strategy: Backtracking (Constraint Satisfaction)
The algorithm:

Assign each flight to one of the crew members

Check constraints:

Overlapping flights

Required rest time

If invalid → reject this branch

If no crew can take a flight → backtrack

Continue until all solutions are found

This ensures complete correctness, but at the cost of exponential runtime.

📌 Time & Space Complexity
Complexity Type	Value	Reason
Time Complexity	O(k × 2ⁿ)	Each flight can branch into multiple assignments, generating an exponential search tree
Space Complexity	O(n)	Recursion depth = number of flights
Scalability	Low	Backtracking becomes infeasible for large flight sets
📌 Task 2: Experimental Profiling & Visualization
✔ What we profiled:

Time taken for inputs of different sizes (flights 4 → 10)

Memory usage using memory_profiler

Number of recursive calls

Trade-offs graph

Gantt chart visualization

✔ Included Graphs:

Execution Time vs Number of Flights

Memory Usage vs Number of Flights

Recursive Calls vs Flights

Trade-Offs Graph (Accuracy vs Time)

Gantt Chart for Crew Assignments

📌 Complexity Graph (Time vs Space)

This graph shows theoretical complexity on a log scale:

Time Complexity: O(2ⁿ)

Space Complexity: O(n)

Used to visualize exponential vs linear scaling.

📌 Task 3: Final Summary & Documentation
✔ Combined Summary Table
Element	Description
Problem	Airline Crew Scheduling
Strategy	Backtracking (Constraint Satisfaction)
Time Complexity	O(k × 2ⁿ)
Domain	Resource Allocation in Aviation
Notes	Infeasible for large datasets; requires optimization techniques
✔ Time & Space Complexity Table
Metric	Complexity	Explanation
Time Complexity	O(k × 2ⁿ)	Exponential growth due to branching combinations
Space Complexity	O(n)	Recursion uses one frame per flight
Scalability	Low	Not suitable for n > 12
Feasibility	Small datasets only	Useful for teaching NP-hard concepts
✔ Summary of Insights
Strengths

Guaranteed correctness

Conceptually simple

Transparent decision-making

Great for understanding NP-hard constraint problems

Limitations

Exponential time cost

High recursive call count

Memory grows with recursion depth

Not usable in real-world airline scheduling

Practical Relevance

Real airlines use:

ILP (Integer Linear Programming)

Constraint Programming (CP-SAT)

Metaheuristics (GA, Tabu Search)

Commercial optimization engines

Backtracking teaches the core difficulty behind these industrial solutions.

✔ Trade-offs Graph Summary
Method	Accuracy	Speed	Notes
Backtracking	⭐⭐⭐⭐⭐ (Exact)	❌ Slow	Exponential time
Greedy	⭐⭐	⭐⭐⭐⭐⭐	Fast but inaccurate
ILP / CP-SAT	⭐⭐⭐⭐⭐	⭐⭐⭐	Highly scalable & optimal
Genetic Algorithm	⭐⭐⭐⭐	⭐⭐⭐	Good for large datasets

Graph included in the notebook.
