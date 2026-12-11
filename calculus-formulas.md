# Calculus Formulas Cheat Sheet

From [MathPath Study](https://mathpath.study/en/formulas/calculus/) — interactive version with worked examples, and a printable PDF on [Internet Archive](https://archive.org/details/mathpath-calculus-formulas-cheat-sheet). Licensed CC BY-SA 4.0.

## Definition of the derivative

$$f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}$$

## Derivative rules

| Rule | Formula |
|---|---|
| Power | $\frac{d}{dx} x^n = n x^{n-1}$ |
| Constant multiple | $\frac{d}{dx} [c f(x)] = c f'(x)$ |
| Sum / difference | $\frac{d}{dx} [f(x) \pm g(x)] = f'(x) \pm g'(x)$ |
| Product | $\frac{d}{dx} [f(x) g(x)] = f'(x) g(x) + f(x) g'(x)$ |
| Quotient | $\frac{d}{dx} \left[\frac{f(x)}{g(x)}\right] = \frac{f'(x) g(x) - f(x) g'(x)}{[g(x)]^2}$ |
| Chain | $\frac{d}{dx} f(g(x)) = f'(g(x)) \, g'(x)$ |

## Common transcendental derivatives

- $\frac{d}{dx} \sin x = \cos x$, $\frac{d}{dx} \cos x = -\sin x$, $\frac{d}{dx} \tan x = \sec^2 x$
- $\frac{d}{dx} e^x = e^x$, $\frac{d}{dx} a^x = a^x \ln a$
- $\frac{d}{dx} \ln x = \frac{1}{x}$, $\frac{d}{dx} \log_a x = \frac{1}{x \ln a}$

## L'Hôpital's rule

If $\lim f(x) / g(x)$ is indeterminate ($0/0$ or $\infty/\infty$), then

$$\lim \frac{f(x)}{g(x)} = \lim \frac{f'(x)}{g'(x)}$$

provided the second limit exists.

## Fundamental Theorem of Calculus

$$\int_a^b f(x)\,dx = F(b) - F(a), \quad \text{where } F'(x) = f(x)$$

$$\frac{d}{dx} \int_a^x f(t)\,dt = f(x)$$

## Integration by parts

$$\int u\,dv = uv - \int v\,du$$

## Volumes of revolution

- Disk: $V = \pi \int_a^b [r(x)]^2\,dx$
- Washer: $V = \pi \int_a^b \left([R(x)]^2 - [r(x)]^2\right)dx$

## Taylor and Maclaurin series

$$f(x) = \sum_{n=0}^{\infty} \frac{f^{(n)}(a)}{n!} (x-a)^n$$

Maclaurin is the case $a = 0$. Common examples:

- $e^x = 1 + x + \frac{x^2}{2!} + \frac{x^3}{3!} + \cdots$
- $\sin x = x - \frac{x^3}{3!} + \frac{x^5}{5!} - \cdots$
- $\cos x = 1 - \frac{x^2}{2!} + \frac{x^4}{4!} - \cdots$

---

Interactive version with derivations and worked examples: https://mathpath.study/en/formulas/calculus/
