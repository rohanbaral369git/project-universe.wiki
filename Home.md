Welcome to the project-universe wiki!
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# Constants
G = 6.67430e-11  # Gravitational constant****, m^3 kg^-1 s^-2
c = 299792458    # Speed of light, m/s
M = 1.989e30     # Mass of the black hole, kg (e.g., solar mass)
Rs = (2 * G * M) / c**2  # Schwarzschild radius, m

# Parameters
num_rays = 50  # Number of light rays
b_range = np.linspace(2.5 * Rs, 10 * Rs, num_rays)  # Impact parameter range
phi = np.linspace(0, 2 * np.pi, 100)  # Azimuthal angle
theta = np.linspace(0, np.pi, 50)  # Polar angle

# Function to calculate the deflection angle (approximate)
def deflection_angle(b):
    return (4 * G * M) / (c**2 * b)

# Function to calculate the trajectory of light in 3D
def light_trajectory_3d(b, phi, theta):
    r = b / np.sin(theta)
    x = r * np.sin(theta) * np.cos(phi)
    y = r * np.sin(theta) * np.sin(phi)
    z = r * np.cos(theta)
    return x, y, z

# Create a 3D plot
fig = plt.figure(figsize=(10, 10))
ax = fig.add_subplot(111, projection='3d')

# Plot the black hole (event horizon)
u, v = np.mgrid[0:2 * np.pi:20j, 0:np.pi:10j]
x_bh = Rs * np.sin(v) * np.cos(u)
y_bh = Rs * np.sin(v) * np.sin(u)
z_bh = Rs * np.cos(v)
ax.plot_surface(x_bh, y_bh, z_bh, color='black', alpha=0.5, label='Black Hole')

# Plot the light rays
for b in b_range:
    for p in phi:
        for t in theta:
            x, y, z = light_trajectory_3d(b, p, t)
            deflection = deflection_angle(b)
            # Apply deflection (simplified)
            x_def = x * np.cos(deflection) - y * np.sin(deflection)
            y_def = x * np.sin(deflection) + y * np.cos(deflection)
            z_def = z# # ## ### * 1. > 
            ax.plot(x_def, y_def, z_def, color='red', alpha=0.2)

# Plot settings
ax.set_xlim([-10 * Rs, 10 * Rs])
ax.set_ylim([-10 * Rs, 10 * Rs])
ax.set_zlim([-10 * Rs, 10 * Rs])
ax.set_xlabel('X (m)')
ax.set_ylabel('Y (m)')
ax.set_zlabel('Z (m)')
ax.set_title('3D Simulation of Light Bending around a Black Hole')
plt.legend()
plt.show()