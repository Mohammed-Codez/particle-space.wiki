# Atom

![A brown atom surrounded by other colorful atoms](https://github.com/Mohammed-Codez/particle-space/blob/main/wiki/Atom%20img-3.png)

An atom is the smallest possible particle that can appear in this simulation. They are the building blocks ot many celestial bodies like dust, meteors, asteroids, moons, planets, and stars. Each and every atom follows basic Newtonian laws that creates the aforementioned bodies. Below will show how they are made and their functionality.

## Anatomy

An atom is created with the preceding parameters:

- x position
- y position
- mass
- x velocity
- y velocity
- color

As well as their acceleration in both the x ad y axis, although they won't be a parameter.

**NOTE:** The origin point is at the center of the window, and the y-axis goes downward the more its value.

An atom moves their velocity per second using delta time, although they may move slower if the framerate is small considering the fact that they use a constant framerate of 60 fps. An atom also had their velocity change by their acceleration.

To create an atom, you have to modify the source code. A possible mouse action maybe added in the future.

## Functionality

An atom is attracted by another atom by the following formula:

$$
F = \frac{GMm}{r^2}
$$

where $F$ is the force applied between the two objects, $G$ is the universal gravitational constant, $M$ is the host atom, $m$ is the secondary atom, and $r$ is the distance between the two atoms. We apply the force on the two atoms, but confusion will be summoned because it requires more lengthy code and more math.

Since we know that the force of an object is equal to the product of their mass and their acceleration, we just put the right-hand side of the equation to the left-hand side of the gravitational force equation, which gives us this:

$$
Ma = \frac{GMm}{r^2}
$$

Now since we know that $M$ is the main atom, we can divide $M$ on both sides of the equation to go from $Ma = \frac{GMm}{r^2}$ to $a = \frac{Gm}{r^2}$. Now, most of you aren't math/physics nerds, so to put simply, the final equation is like saying:

> An atom accelerates by a certain constant for gravity, multiplied by the other atoms mass, then finally divided by the distance of the main and other atom squared

## Different Bodies

Different bodies can be formed by using atoms as building blocks, and they can range from dust particles to literal stars. The amount of atoms and their masses will be shown below:

- **dust particles** — 1-3 atoms with any mass
- **meteors** — 4-10 atoms with any mass
- **asteroids** — 11-24 atoms with low-medium to medium mass at the center
- **moons** — 25-150 atoms with medium to medium-heavy mass at the center
- **planets** — 200-500 atoms with medium-heavy to heavy mass at the center. Performance issues may occur on less advanced, more slower devices
- **stars** — 500-1500 atoms with heavy mass at the center. Performance issues may occur on less advanced, more slower devices

We know that the heavier the atom, the more attracted and the more attractive the atom is. Of course, if a star were to be made of light atoms, it won't be a star because the gravitational force won't be strong enough to pull all the stars atoms towards it. In order for a star to be a star, the atoms need to have a heavy mass to become a star, although the heavier the mass, the more particles will shoot out.