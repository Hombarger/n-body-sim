# n-body-sim

This project will provide a N-body gravitational simulation between various major planetary bodies in order to replicate the solar system. It will use three numerical approximations that being the Euler, Euler-Cromer and velocity Verlet. The calculations will be performed using SI units.

# requirements

the requirements for this simulation are listed in 'requirements.txt'

dependencies are installed by opening a terminal in the directory and running:

python -m pip install -r requirements.txt

#Running the simulation:

1.run python main.py
2.you will be prompted to select which bodies you wish to implement i.e Sun, Earth, Jupiter
3.you will be prompted to select the numerical method i.e verlet
4.you will be prompted to select the duration of your program i.e 10 years
5. you will be prompted to select the time step i.e 1 hour

the parameters for this simulation can be adjusted using the arguments:

Bodies - this controls the bodies considered in the simulation
Method - contains the numerical approximations
Years - duration of run in years
dt - Time step in hours
saver-every - the step numbers between samples

# Graphs

Once you run a simulation, use python plots.py to generate a graph

#Data

The values produced from each simulation and graph are saved in a separate directory for each marked 'data' and 'figures' respectively
