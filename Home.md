Welcome to the humble abode that is the ProtienSim wiki!

I decided to make a simulator for protiens mostly out curiosity of how molecular dynamics works. I think that doing is a more compelling way of learning than that of simply reading/note-taking. 

I'll be semi-periodically adding to this as the project progresses so there's not much content at the moment. For now, I'll attached a general outline for the simulator I've made to help keep me on track and aware of future overlapping implementations:

1. Define the System: Start by defining the initial state of the chemical system, including the positions and types of particles (atoms) that make up the protein and any surrounding molecules or solvents. You can use external tools or libraries to import or generate the initial structure.
2. Implement Interaction Potentials: Implement interaction potentials that describe the forces between atomic groups. This includes bonded interactions (bonds, angles, torsions) and non-bonded interactions (van der Waals and electrostatic forces). Consider force field parameters
Newton's Laws of Motion: Utilize Newton's laws of motion to compute the forces acting on each particle based on the interaction potentials and their positions. This involves calculating the forces between atom pairs and applying them to predict the motion of each atom.
2.5 Integration Algorithms: Choose an integration algorithm, such as the Verlet integration method or others, to numerically solve the equations of motion and update the positions and velocities of the particles over time. Properly select the integration time step based on the expected interactions and system dynamics.
3. Simulation Steps: Implement the main loop of the molecular dynamics simulation. It involves initializing the system, computing forces, predicting particle motions using the integration algorithm, and periodically writing the simulation data to disk.
