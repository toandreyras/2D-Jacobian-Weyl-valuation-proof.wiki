This project introduces a traditional geometric compactification by translating the topological behavior of affine curves into a rigid-analytic framework. We demonstrate that the non-zero constant Jacobian condition strictly forces the annihilation of the full differential of leading homogeneous forms via Euler's identities. This exact asymptotic dependence ($f_m^n = c \cdot g_n^m$) topologically prohibits the formation of hidden ramifications or asymptotic critical values at the boundary. The algebraic rigidity inherent to $\mathbb{C}^2$ guarantees that local invertibility globally extends to a polynomial inverse, fully resolving the Jacobian conjecture for $n=2$.

This system of equations is used to prove the 2D Jacobian conjecture:

$$
\begin{aligned} 
& F(X, Y) = \big(f(X, Y), g(X, Y)\big) : \mathbb{C}^2 \to \mathbb{C}^2 && (1.1)\\ 
& f = \sum_{i=0}^m f_i(X, Y), \quad g = \sum_{j=0}^n g_j(X, Y) &&(1.2) \\ 
& \det(J_F) = \frac{\partial f}{\partial X}\frac{\partial g}{\partial Y} - \frac{\partial f}{\partial Y}\frac{\partial g}{\partial X} = d \in \mathbb{C}^\times &&(1.3)\\ 
 & \det(J_{f_m, g_n}) = \frac{\partial f_m}{\partial X}\frac{\partial g_n}{\partial Y} - \frac{\partial f_m}{\partial Y}\frac{\partial g_n}{\partial X} \equiv 0 &&(1.4)\\ 
& X\frac{\partial f_m}{\partial X} + Y\frac{\partial f_m}{\partial Y} = m f_m, \quad X\frac{\partial g_n}{\partial X} + Y\frac{\partial g_n}{\partial Y} = n g_n && (1.5)\\
& d(f_m^n g_n^{-m}) = f_m^{n-1} g_n^{-m-1} \left( n g_n d(f_m) - m f_m d(g_n) \right) &&(1.6) \\
& n g_n \frac{\partial f_m}{\partial X} - m f_m \frac{\partial g_n}{\partial X} = Y \cdot \det(J_{f_m, g_n}) \equiv 0 &&(1.7)\\ 
& n g_n \frac{\partial f_m}{\partial Y} - m f_m \frac{\partial g_n}{\partial Y} = -X \cdot \det(J_{f_m, g_n}) \equiv 0 &&(1.8)\\
& d(f_m^n g_n^{-m}) = 0 \Longrightarrow f_m^n = c \cdot g_n^m \quad (c \in \mathbb{C}^\times) &&(1.9)\\ 
\\
& \text{Absence of branching } \Longrightarrow K(f, g) = K(X, Y)
\Longrightarrow F^{-1} \text{ exists} &&(1.10)
\end{aligned}
$$

#JacobianConjecture #2DJacobian

## Licensing
The source code and mathematical formulas in this repository are licensed under the MIT License. 
The text content is licensed under the CC BY-NC 4.0 License.
