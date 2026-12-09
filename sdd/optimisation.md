---
order: 5
title: Optimisation Numérique
---

# Optimisation Numérique

*Dans le problème de [moindre carrée](#) ou encore avec `k-means`, on utilise des méthodes d'optimisation assez générales (approximation ou rapprochement).*

## Point Fixe

### Dichotomie 

On cherche la solution à $f(x) = 0$ où $f(x) = 1 - x + e^{-3x}$. Avec les **dérivées** et le **TVI**, on sais qu'il existe une unique solution. Également, $f(0) = 2 > 0$. Mais avec tout ça (*sans inverse*), **on ne peut pas trouver la valeur exacte de $x^*$**.

Une première approche est l'utilisation d'une [dichotomie](https://fiches.funa.dev/cpes1/info/ch4#dichotomie). On choisis une tolérance $\epsilon$ et on retranche $x_{min}$ ou $x_{max}$ jusque $x_{max} - x _{min} < \epsilon$.

> [!TIP] Rappel dichotimie (maths)
> On calcul $x = \frac{(x_{min} + x_{max})}2$.
> - Si $x$ a le même signe que $f(x)$, on remplace $x_{min}$ par $x$ (**positif**)
> - Si $x$ a un signe opposé à $f(x)$, on remplace $x_{max}$ par $x$ (**négatif**)
> 
> On ajoute l'exposant $^{(h)}$ pour la génération $h$.

On montre par récurrence que $|x^{(h)} - x^\star| \le \frac{x_{max}^{(0)} - x_{min}^{(0)}}{2^{h + 1}}$. *Intuition : on divise l'intrérvalle à chauque tour $h$ en deux.*

**Cette méthode ne fonctionne que si il y a plusieurs minimums).**

### Point fixe

On peut utiliser la méthode du **point fixe** (qui reste faible face à plusieurs minimums) mais qui est plus rapide que la dichotomie.

Le but de l'algorithme est de résoudre $g(x^*) = x^*$. L'algorithme effectue des triangles rectangles à chaque itération jusque les variations soient assez faibles ($|x^{(h)} − x ^{(h−1)}| < \epsilon$)

![[Pasted image 20261209144359.png]]

1️⃣ Comme on peut le voir sur le 4em graphique, il arrive que un point mal choisis fasse complètement dériver l'algorithme (on parle alors de **point fixe répulsif**) et donc trouve une solution différente à $g(x) = x$. 

2️⃣ On peut également regarder la dérivée au voisinage du point fixe recherchée. Si elle n'est pas majorée par 1, alors la pente est trop élevée et donc *la convergence n'est pas garantie...*

## Minimisation
