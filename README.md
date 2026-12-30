# Analyzing-Gravitational-Perturbations-of-Heartbeat-Stars
NOTE: This project is unfinished; below, a research plan for the project is outlined. Only the first two steps have been completed so far.

This project models a stellar binary system using a polytropic density model for the primary star and analyzes the gravitational perturbation caused by a point-mass companion over many orbit cycles. In doing so, this project determines under what physical conditions tidal forcing from a companion can induce non-negligible oscillations in a star.
First, this project develops a stellar density profile using a polytropic model, and hence the Lane-Emden equation. The Lane-Emden equation is numerically integrated in Python using the fourth-order Runge-Kutta method; this process is defined as a function of arbitrary polytropic index "n" and the small increment in the dimensionless radius "d_zeta".

Next, using this density profile, a 2D slice of the star is constructed. This consists of N radial shells, each containing M mass cells. The dimensionless coordinates are converted back into their dimensional forms, and the mass of each shell is calculated. Doing this requires two parameters for the star (besides the polytropic index used in the density model): the central density and radius of the star. In the code shown, I chose the parameters for the Sun and used n = 3, but these are arbitrary and can be changed. Concentric shells are used between each radius point (there are millions) and the mass of each shell is calculated. Using this, the total mass of the star can be approximated. However, millions of radial points are far too many for the project to handle later, so instead N evenly spaced shells are defined throughout the radius of the star. This becomes the decreased set of radii. For each radius, the mass (using the full set calculated above) is summed and the gravitational potential due to the mass below, treated as a point at the center of the star, is calculated and stored.

The next steps have yet to be completed:
3. Introduce a companion star, a point mass that causes an additional gravitational potential.
4. Vary these stars over a binary Keplerian orbit.
5. Calculate the relative gravitational potential perturbation in the primary star caused by the companion.
6. Analyze the spherical harmonics over many orbits (and by adjusting parameters) determine under what conditions tidally excited oscillations might occur in the primary star.
