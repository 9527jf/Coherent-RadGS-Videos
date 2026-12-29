# Preacquisition risk score

This note gives the component formulas from Supplementary Section S-II and the fixed settings from Table S-I. All five components are on the scale of fractional change in integrated lesion attenuation. They enter the main-text score in quadrature, with cross-covariances neglected.

## Sensitivity used by the noise terms

At detector pixel $p$ in view $v$, the initial precision weight is

$$
w_{\mathrm{2D},v}(p)=\frac{d_s^2}{[I_0 I_{\mathrm{tot},v}(p)]^{-1}+\sigma_{\mathrm{model}}^2}.
$$

Here $d_s=2$ is the detector downsampling factor, $I_0$ is the protocol's nominal incident photon count, and $I_{\mathrm{tot},v}$ is the modeled transmission including scatter. The noise floor enters the score through this weight.

Let $A$ be the whitened attenuation Jacobian and $M_\perp$ the regularized operator that downweights motion, scatter and gain interference. A unit fractional change inside the baseline lesion produces $h_\perp=M_\perp A\mathbf 1_\Omega$. With $D=M_\perp A S_{\mathrm{ext}}$ for the allowed updates outside the lesion and $P_{\mathrm{bg}}$ their penalty, the remaining ray sensitivity and its effective information are

$$
\begin{aligned}
w_{\mathrm{ext}} &= \arg\min_w \left(\lVert h_\perp-Dw\rVert_2^2+w^\top P_{\mathrm{bg}}w\right),\\
h_{\mathrm{ray}} &= h_\perp-Dw_{\mathrm{ext}},\\
\mathcal I_{\mathrm{eff}}^{\mathrm{ray}} &= \lVert h_{\mathrm{ray}}\rVert_2^2+w_{\mathrm{ext}}^\top P_{\mathrm{bg}}w_{\mathrm{ext}}.
\end{aligned}
$$

## Five components

**1. Projection noise.** Propagating the nominal whitened detector noise along the remaining lesion response gives

$$
\sigma_{\mathrm{2D}}^2=\sigma_{\mathrm{2D,nom}}^2\,
\frac{\lVert h_{\mathrm{ray}}\rVert_2^2}{\big(\mathcal I_{\mathrm{eff}}^{\mathrm{ray}}\big)^2}.
$$

**2. Perturbations outside the lesion.** At Gaussian primitive $i$, let $m_{\mathrm{vel},i}$ be local tissue mobility and $g_{\mu,i}^+$ the isotropic gradient toward higher CT attenuation across 16 neighbors. With $\mu_{\mathrm{water}}=0.020\,\mathrm{mm}^{-1}$, the local perturbation scale is

$$
\begin{aligned}
\tilde\mu_i &= \max(\mu_{\mathrm{CT},i},0.0025\,\mathrm{mm}^{-1}),\\
c_{\mathrm{kin},i} &= 0.090+0.28(1-m_{\mathrm{vel},i}),\\
u_{\mathrm{sub},i} &= \max(0.50\,\mathrm{mm},\,0.50\,c_{\mathrm{kin},i}u_{\mathrm{nom}}m_{\mathrm{vel},i}),\\
\kappa_{\mu,i} &= \operatorname{clip}(\mu_{\mathrm{water}}/\tilde\mu_i,0.75,8.0)\,c_{\mathrm{kin},i}/0.090,\\
\sigma_{\mathrm{adv,nom},i} &= 0.50\,u_{\mathrm{sub},i}g_{\mu,i}^+/\tilde\mu_i,\\
\sigma_{\mathrm{marg},i} &= 2\sqrt{(\sigma_{\mathrm{water,nom}}\kappa_{\mu,i})^2+\sigma_{\mathrm{adv,nom},i}^2}.
\end{aligned}
$$

Backproject the lesion response onto exterior primitives, $\ell_{\mathrm{ext}}=\mathbf 1_{\mathrm{ext}}\odot(A^\top h_{\mathrm{ray}})$. The 20-step bilateral smoothing operator $B_{20}$ and its root-mean-square normalization $r_{20}$ account for spatial correlation. Products $\odot$ and quotients $\oslash$ act element by element.

$$
\sigma_{\mathrm{3D}}^2 =
\frac{\left\lVert B_{20}^\top\left[(\sigma_{\mathrm{marg}}\oslash r_{20})\odot\ell_{\mathrm{ext}}\right]\right\rVert_2^2}
{\big(\mathcal I_{\mathrm{eff}}^{\mathrm{ray}}\big)^2}.
$$

**3. Limited-angle depth ambiguity.** For unit view directions $\hat w_v$, form the geometry matrix $G=\sum_v(I_3-\hat w_v\hat w_v^\top)$. Let $\lambda_{\min}(G)$ be its smallest eigenvalue and $[x]_+=\max(x,0)$.

$$
\begin{aligned}
\cot\psi &= \sqrt{\left[\frac{\operatorname{tr}(G)}{3\lambda_{\min}(G)}-1\right]_+},\\
\cot_+\psi &= [\cot\psi-1/\sqrt{3}]_+,\\
\sigma_{\mathrm{tomo}}^2 &=
\left(2\sigma_{\mathrm{water,nom}}\frac{\mu_{\mathrm{water}}}{\bar\mu_\Omega}\right)^2
\frac{h_u\,\cot_+\psi}{d_\Omega}.
\end{aligned}
$$

Here $h_u$ is the median motion-anchor spacing and $\bar\mu_\Omega$ is mass-weighted mean lesion attenuation. The effective diameter $d_\Omega=2\sqrt{3\sigma_\Omega^2}$ includes both the spread of Gaussian centers and their mean within-primitive variance.

**4. Centroid misalignment.** Let $J_{\mathrm{cent}}$ map motion-parameter changes to lesion-centroid displacement. For the whitened nuisance Jacobian $\tilde J_{\mathcal S}$ and its prior precision $\Lambda_{\mathcal S}$, the motion block of the inverse normal matrix gives

$$
\begin{aligned}
H_{\mathcal S}&=\tilde J_{\mathcal S}^\top\tilde J_{\mathcal S}+\Lambda_{\mathcal S},\\
C_u &= \sigma_{\mathrm{2D,nom}}^2[H_{\mathcal S}^{-1}]_{uu},\\
\sigma_{\mathrm{align}} &= \frac{2}{3}\,
\frac{\operatorname{tr}(J_{\mathrm{cent}} C_u J_{\mathrm{cent}}^\top)}{4\sigma_\Omega^2}.
\end{aligned}
$$

The last expression is the fractional misalignment scale. Its square enters the score.

**5. Discretization.** The residual error from representing continuous anatomy with Gaussian primitives has a fixed scale $\sigma_{\mathrm{repr}}=0.012$.

## Fixed settings and risk flag

| Parameter | Fixed value | Meaning |
| --- | ---: | --- |
| $u_{\mathrm{nom}}$ | 6.0 mm | Respiratory motion amplitude |
| $\sigma_{\mathrm{2D,nom}}$ | 1.20 | Standard deviation of the whitened projection residual |
| $\sigma_{\mathrm{water,nom}}$ | 0.017 | Fractional water-equivalent perturbation scale |
| $\sigma_{\mathrm{repr}}$ | 0.012 | Discretization floor |
| $\sigma_{\mathrm{model}}$ | 0.025 | Noise floor in log-projection units |
| $\alpha$ | 0.05 | Two-sided false-positive rate |
| $\beta$ | 0.90 | Detection power |

The nominal minimum detectable change is $A_{\min}=[\Phi^{-1}(1-\alpha/2)+\Phi^{-1}(\beta)]\,\mathrm{SE}_{\mathrm{pred}}$, where $\Phi$ is the standard normal distribution function.

A protocol is flagged if **any one** of the following holds.

| Quantity | Threshold | Interpretation |
| --- | ---: | --- |
| $\mathrm{SE}_{\mathrm{pred}}$ | $>0.095$ | Predicted error exceeds 9.5% of the baseline lesion integral |
| $\sin\theta_{\mathrm{obs}}$ | $<0.25$ | Poor separation of lesion and nuisance signals from the observations alone |
| $\cot\psi$ | $>2.5$ | Limited angular coverage, measured with the full geometry factor |
