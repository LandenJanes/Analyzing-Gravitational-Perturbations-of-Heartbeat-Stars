# Analyzing-Gravitational-Perturbations-of-Heartbeat-Stars
NOTE: This project is unfinished; below, a research plan for the project is outlined. Only the first two steps have been completed so far.

This project models a stellar binary system using a polytropic density model for the primary star and analyzes the gravitational perturbation caused by a point-mass companion over many orbit cycles. In doing so, this project determines under what physical conditions tidal forcing from a companion can induce non-negligible oscillations in a star.
First, this project develops a stellar density profile using a polytropic model, and hence the Lane-Emden equation. The Lane-Emden equation is numerically integrated in Python using the fourth-order Runge-Kutta method; this process is defined as a function of arbitrary polytropic index "n" and the small increment in the dimensionless radius "d_zeta".
Next, using this density profile, a 2D slice of the star is constructed. This consists of N radial shells, each containing M mass cells.
