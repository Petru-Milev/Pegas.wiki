# Physical Background  

Energy of a system in an electric field can be written as: 

$$E(\vec{F}) = E(0) - \mu\vec{F} - \frac{1}{2} \alpha \vec{F} \vec{F} - \frac{1}{6} \vec{F}\vec{F}\vec{F} - ... $$
Where $\vec{F}$ is an external electric field, $E(0)$ is the energy of the unperturbed system, $\mu$ is the dipole moment, $\alpha$ is the dipole polarizability tensor, and $\beta$ is the first hyperpolarizability tensor. <br> <br>

IR intensity of a certain vibrational mode is given by the following formula 

$$I \sim [(\frac{\delta \mu_x}{\delta Q_n})^2 + (\frac{\delta \mu_y}{\delta Q_n})^2 + (\frac{\delta \mu_z}{\delta Q_n})^2]$$ 

Where $(\frac{\delta \mu_x}{\delta Q_n})$ is the variation of $i$ component of dipole moment with respect to variation of normal mode n. IR intensities will be given in km/mol. 

# Calculation of Derivatives 

All derivatives are calculated with Rutishauser-Romberg (RR) procedure with a logarithmic step. 

$$f^{(1)}\approx\delta^{(1),k} = \frac{f(2^kh) - f(-2^kh)}{2^{k+1}h}$$

$$f^{(2)}\approx\delta{(2),k} = \frac{f(2^kh) + f(-2^kh) - 2f(0)}{(2^{k}h)^2}$$

Where $f^i$ is derivative of order $i$, $h$ is the step, $k$ is related to the distance of the initial point from $x=0$. <br>
The numerical values of derivative can be improved with the following iterative formula. 
$$P^{p,k} = \frac{4^{p}P^{p-1,k} - P^{p-1,k+1}}{4^p-1}$$
Where $p$ is the number of romberg iteration and $P^{0,k}$ is defined by the derivatives above. 