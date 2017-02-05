# Feb 2017

<details><summary>5 Feb 2017: Running MB system simulations </summary><p>
- Comparison for different chain size and running with the symmetry sectors
</p></details>


# Jan 2017

<details><summary>24 Jan 2017: Group discussion</summary><p>
- established two phase transitions in the control problem believed to be generic: from an overconstrained phase to a 
<details><summary>24 Jan 2017: Group discussion</summary><p>
- established two phase transitions in the control problem believed to be generic: from an overconstrained phase to a glassy phase at $T_\ast$, and from the glassy phase to an underconstrained phase at $T_{min}$. Both have simple interpretation on Bloch sphere.
- fixed a tentative look for the plots of the 2LS part of paper
- in the appendix go: scaling for even and odd effects, dynamical phase transition in ramp time, entropy, comparison to LZ (no CD driving), continuous protocols, inst fidelity, etc.
</p></details>

<details><summary>12 Jan 2017: Group discussion</summary><p>
- What order parameter to compute exactly (fluctuations in h_i^t) 
- Kink and phase transition
- Entropy and fidelity histograms would be helpful
</p></details>

<details><summary>10 Jan 2017: Running jobs on the scc of SA + data analysis</summary><p>
- Analyzing data for SGD (should have everything we need). Plots on dropbox
- Recording available data in excel-like sheet on dropbox (using Numbers)
</p></details>

<details><summary>8 Jan 2017: Running jobs on the scc of SGD </summary><p>
- Running jobs for dt=0.01 and 0.005 for bang-bang8 and continuous protocols.
- Running jobs with fixing number of time steps for varying Tmax.
</p></details>

<details><summary>7 Jan 2017: Setting up Quspin on scc </summary><p>
- Conda install not working, need to clone repo and use python setup.py install.
</p></details>

<details><summary>6 Jan 2017: Continuous protocol plots </summary><p>
- Discussion with Marin.
- Producing plots/ running jobs on the scc
</p></details>


<details><summary>5 Jan 2017: Stochastic gradient descent/continuous protocol </summary><p>
- Discussion with Marin. 
- Running continuous protocol and checking vs. bang-bang protocols
</p></details>

<details><summary>3 Jan 2017: Stochastic gradient descent results </summary><p>
 - Compiled stochastic gradient ascent data
 - Fidelity vs time plots
 - Fluctuations in fidelity
 - Computation time (time needed to converge) vs evolution time
 - Edward-Anderson order parameter
 - vi-SNE plots
 - Finished reviewing/commenting draft
</p></details>

<details><summary>2 Jan 2017: Running simulated annealing for obtaining bunch or comparisons</summary><p>
 - First running zero-temperature with various evolution times
 - Saving protocols and all internal info for later use (computing order parameters and different metrics, etc.) 
 - Quenching from T=0.04 with different number of quenches
 - Preparing slides
 - Implemented gradient stochastic descent (zero-temperature annealing, stops automatically when local minima is reached)
 - Made the code easy to use from the command line and added multiple utility functions to code
 - (Alex) Reviewing draft
 - (Alex) Running jobs on local cluster (!)
</p></details>

# Dec 2016

<details><summary>29 Dec 2016: tex-ing paper -- drafting spin glass transition </summary></p></details>

<details><summary>27 Dec 2016: tex-ing paper -- drafting 2LS </summary></p></details>

<details><summary>26 Dec 2016: tex-ing paper -- drafting intro </summary></p></details>

<details><summary>15 Dec 2016: Simulated annealing set-up so it can be compared one to one with reinforcement learning.</summary><p></details>

<details><summary>14 Dec 2016: started drafting paper </summary></p></details>

<details><summary>9 Dec 2016: discussion with Pankaj, drawing figs for paper to tell the story </summary></p></details>

<details><summary>7 Dec 2016: discussion with Pankaj, Dries and Toli </summary><p>

1. The problem has a phase transition to a glass in time at T': think of protocol as a spin configuration (Ising --> Potts for bang --> cont). Check this using the annealer at zero temperature by mapping out the Edwards-Anderson order parameter. <br />

2. Dries: map out the fidelity DOS, and define a temperature (this is the RL and annealing temp!). This temperature can be negative (deep consequences for the learning problem). <br /> 

3. Toli: keep the norm of the total magnetic field fixed (--> rescale coeff of S^z by \sqrt{1+h^2(t)}). Expecting the continuous protocol to give better fidelities than the bang-bang one. <br />

4. Pankaj: optimisation problem is a glass -- if the reward is given at the end of the protocol, the effective model should be a random-energy model; if rewards are given at each step, the `energies' (i.e. fidelities) are correlated [no random-energy model] but it's still a glass. <br /> 

5. Pankaj: should use the fidelity DOS, an estimate of which is updated online, to choose the annealer/RL agent's exploration temperature. <br />

6. Toli: as a many-body example take the spin model and ramp thru a critical point and without a critical point. Map out best fidelity as a function of L and T. Compare annealer, RL agent and counter-diabatic (?) protocols. 
</p></details>

<details><summary>6 Dec 2016: analysed RL data </summary><p>
1. wrote automated plot functions <br />
2. created plots and Bloch sphere movies for bang-bang and continuous protocols <br /> 
</p></details>

<details><summary>5 Dec 2016: produced RL data </summary><p>
</p></details>

<details><summary>2 Dec 2016: Introduced a new simulated annealed option </summary><p>
1. Simulated annealing can now be constrained to follow the same set of actions as the reinforcement learning method <br />
2. This is an option that can be changed, so SA also is unconstrained.
3. Added a note on simulated annealing on the dropbox <br />  
</p></details>


# Nov 2016

<details><summary>28 Nov 2016: optimising exploration </summary><p>
1. tried out different exploration-exploitation schemes <br />
2. reducing Sent and Energy doesn't work (used only 20 t-steps for L=4 with symmetries) <br /> 
3. wrote a data evaluation code to read in the data files and updated existing code
</p></details>

<details><summary>27 Nov 2016: adding automatic protocol analyser plot_data.py </summary><p>
1. plots fidelity, energy difference (above inst GS), energy fluctuations (in inst H(t)), entanglement entropy (for L>1), and diagonal entropy in basis of target state <br />
2. producing simulation for vector on Bloch sphere (requires "sudo port install ffmpeg") <br /> 
</p></details>

<details><summary>26 Nov 2016: exploring different learning strategies with replays </summary><p>
1. alternating episodes following the softmax Q and best encountered policies improves policy fast in the beginning but still has problems after replays are turned off
</p></details>

<details><summary>21 Nov 2016: Simulated annealing results for multiple set of parameters in annealing_2LS </summary><p>
1. It appears the 2LS problem might just be convex (just do stochastic gradient descent, no need for annealing) <br />
2. New optional parameter: Number of times the fidelity is evaluated. This fixes the computational complexity so one can compare different methods.<br />
3. prepared RL code for cythonisation. 
</p></details>

<details><summary>20 Nov 2016: updated learning algorithm in branch RL_2LS </summary><p>
1. improved GD in h, and traces update <br />
2. introduced search_sorted in function find_tile to improve speed [binary search ~log(N), argmin -- ~N].
</p></details>

<details><summary>19 Nov 2016: discussed code optimisation with Phil </summary><p>
1. cleared up the code in RL_2LS from junk <br />
2. introduced softmax exploration
3. restricting actions depending on state; eliminated 'wandering off the grid' 
</p></details>

<details><summary>18 Nov 2016: fixed paper params; use spin operators instead of Pauli </summary><p>
1. params are: h_i=-1=-h_f, h(t)\in[-2,2] <br />
2. introduced different branches for annealing and RL <br />
3. simulated annealing matches RL
</p></details>

<details><summary>16 Nov 2016: opened up new branch; added velocity to state </summary><p>
1. ramp velocity programmed in a tabular manner <br />
2. exploration slowed down due to increase of RL state space
</p></details>

<details><summary>13 Nov 2016: Setting up wiki </summary><p>
</p></details>
