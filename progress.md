# Dec 2016

<details><summary>2 Dec 2016: Introduced a new simulated annealed options </summary><p>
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
