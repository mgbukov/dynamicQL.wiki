2. change direction of sweeping (is it possible?)
3. Introduce a new method in SA called stochastic steepest descent --> zero temperature updates
4. Run simulations (SA) : Fidelity vs evolution time. Fidelity vs. computation time.
5. Check MB protocol for stability
6. idea: train at positive temperature, then flip sign of temperature and initiate with pre-trained Q
* Marin:
 - change direction of sweeping (is it possible?)
 - Check MB protocol for stability
- idea: train at positive temperature, then flip sign of temperature and initiate with pre-trained Q
* Alex:
 - Run simulations (SA) : Fidelity vs evolution time. Fidelity vs. computation time.
 - Implement a stochastic gradient descent option (annealing at zero temperature)
 - Run codes for following specifications and compute the following quantities:
 - Do the F vs total time T curve
 - Save the optimal protocols and the inst. fidelity vs iteration number within every run
 - actions=[-0.8,0.,0.8]
 - continuous protocol: +- [0,0.1,0.2,0.5,1.0,2.0,4.0,8.0] 
 - psi_i=GS(hx=-1), psi_f=GS(hx=+1)
 - hx\in[-4,4] [the initial field is pre-quenched to -4.0]
 - Time slices: np.linspace(0.25,2.5,10). Running 2E4 episodes (Marin)
 - Compute EA order parameter 
 - Perform t-SNE plots of obtained bang-bang spin configurations (could be Potts spin too) 
