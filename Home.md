Welcome to the wxmpf wiki!
# 1. 多孔介质弹性力学

模型由IB系统和Darcy系统构成，Darcy系统由**拉格朗日形式的Darcy方程**和**多孔弹性材料的本构方程**构成其具体形式为
   
$$
\begin{align*}
\left\{
\begin{array}{l}
\frac{\partial M}{\partial t} + \nabla_{X}\cdot(\rho W) = \rho S, \\
W = -J\mathbb{F}^{-1}\mathbb{K}\mathbb{F}^{-T}\nabla_{X}P, \\
P-P_{0} = M_{b}(b(1-J)+\frac{M}{\rho})f(J)-\kappa_{0}\frac{\rho}{M+\rho\phi_{0}}.
\end{array}
\right.
\end{align*}\tag{1}
$$

对式 (1-3) 关于时间求导，可以得到另一方程组

$$
\begin{align*}
\left\{
\begin{array}{l}
\frac{\partial M}{\partial t} + \nabla_{X}\cdot(\rho W) = \rho S, \\
W = -J\mathbb{F}^{-1}K\mathbb{F}^{-T}\nabla_{X}P, \\
\frac{\partial P}{\partial t}-A(J) \rho \nabla_{\mathbf{X}} \cdot\left(J \mathbb{F}^{-1} \mathbf{K} \mathbb{F}^{-T} \nabla_{\mathbf{X}} P\right)=E(m, J).
\end{array}
\right.
\end{align*}\tag{2}
$$

其中，

$$
\begin{align*}
\left\{
\begin{array}{l}
B(m, J) = -M_{b} f(J) b + M_{b} f^{\prime}(J)\left(b(1-J) + \frac{m}{\rho}\right), \\
C(m) = \frac{\partial}{\partial t}\left(\frac{\kappa_{0} \rho}{m+\rho \phi_{0}}\right), \\
E(m, J) = A(J) \rho S + B(m, J) \frac{\partial J}{\partial t} - C(m).
\end{array}
\right.
\end{align*}\tag{3}
$$

高老师的文章中使用了方程组(2)求解各个变量。

#### 2. 

Darcy系统和IB系统通过 $S^*$ 和 $M$ 两个变量耦合。

1. 将多空弹性材料中的**灌注源项**作为NS方程中的**速度散度**引入IB系统

$$
\begin{align*}
\left\{
\begin{array}{l}
S^* = S - \nabla\cdot \mathbf{W} \\
s^* = \int_{B_{r}}S(\textbf{X},t)\delta(x-\chi(\textbf{X},t))dx
\end{array}
\right.
\end{align*}\tag{4}
$$

2. 将

$$
\begin{align*}
\left\{
\begin{array}{l}
\rho\left(\frac{\partial\textbf{u}}{\partial t} + \textbf{u}\cdot\nabla\textbf{u}\right) + \nabla p - \mu\Delta\textbf{u} = \textbf{f} \\
\nabla\cdot{\textbf{u}} = s^* \\
\int_{B_{r}}\textbf{F}\cdot\textbf{V}d\textbf{X} = -\int_{B_{r}}\mathbb{P} :\nabla\textbf{V}d\textbf{X} \\
\textbf{f}(\textbf{x},t) = \int_{B_{r}}\textbf{F}(\mathbf{X},t)\delta(\mathbf{x}-\chi(\textbf{X},t))d\mathbf{X} \\
\frac{\partial\chi(\textbf{X},t)}{\partial t} = \int_{\Omega}\textbf{u}(\textbf{x},t)\delta(\textbf{x}-\chi(\textbf{X},t))d\textbf{x}
\end{array}
\right.
\end{align*}\tag{5}
$$


### 3.

将方程组 (1) 的非线性项线性化后可看成一个抛物方程，可直接求解出 $M^{\textcolor{red}{n+1}}$ ，继而求解出 $W^{\textcolor{red}{n+1}}$ 和 $P^{\textcolor{red}{n+1}}$。

$$
\begin{align*}
\left\{
\begin{array}{l}
\frac{M^{\textcolor{red}{n+1}}-M^{\textcolor{red}{n}}}{\Delta t}+(\rho W^{\textcolor{red}{n+1}}) = \rho S^{\textcolor{red}{n+1}}\\
W^{\textcolor{red}{n+1}} = -J\mathbb{F}^{-1}\mathbb{K}\mathbb{F}^{-T}\nabla P^{\textcolor{red}{n+1}} \\
P^{\textcolor{red}{n+1}} = P_{0} + M_{b}\left(b(1-J) + \frac{M^{\textcolor{red}{n+1}}}{\rho}\right)f(J) - \kappa_{0}\frac{\rho}{M^{\textcolor{red}{n}}+\rho\phi_{0}}
\end{array}
\right.
\end{align*}\tag{6}
$$


**给定位移**，通过下面的算例验证。

<img src="https://githubimages.pengfeima.cn/images/202310251133577.png" alt="image-20230813153730648" style="zoom:40%;" />

### 4. 

一个时间步长

$$
\begin{align*}
\left\{
\begin{array}{l}
\frac{P^{n+{1}}-P^{n}}{{\Delta t}}-A(J^{n}) \rho \nabla \cdot\left(J^{n} \mathbb{F}^{-1} \mathbb{K} \mathbb{F}^{-T} \nabla P\right) = E(M^n, J^n) \\
W^{n+{1}} = -J^{n}\mathbb{F}^{-1} \mathbb{K} \mathbb{F}^{-T}\nabla_{X}P^{n+{1}} \\
\frac{M^{n+1}-M^{n}}{{\Delta t}} = \rho S^{n+1}-\nabla\cdot\left(\rho \mathbf{W}^{n+1}\right)
\end{array}
\right.
\end{align*}
$$

半个时间步长

$$
\begin{align*}
\left\{
\begin{array}{l}
\frac{P^{n+\frac{1}{2}}-P^{n}}{{\Delta t}{/2}}-A(J^{n}) \rho \nabla \cdot\left(J^{n} \mathbb{F}^{-1} \mathbb{K} \mathbb{F}^{-T} \nabla P\right) = E(M^n, J^n) \\
W^{n+\frac{1}{2}} = -J^{n}\mathbb{F}^{-1} \mathbb{K} \mathbb{F}^{-T}\nabla_{X}P^{n+\frac{1}{2}} \\
M^{n+\frac{1}{2}} = \rho\left(\frac{1}{M_{b} f(J)}\left(P^{n+\frac{1}{2}}-P_{0}+\kappa_{0} \frac{\rho}{M^{n}+\rho \phi_{0}}\right)+b\left(J^{n}-1\right)\right) \\
\frac{M^{n+1}-M^{n+\frac{1}{2}}}{{\Delta t}{/2}} = \rho S^{n+1}-\nabla\cdot\left(\rho \mathbf{W}^{n+\frac{1}{2}}\right)
\end{array}
\right.
\end{align*}
$$



