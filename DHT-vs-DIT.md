# Introduction

Il existe des amplificateurs possédant un taux de distorsion harmonique totale (DHT) très faible (disons 0.001%) et qui pourtant sonnent moins bien que ceux présentant des valeurs beaucoup plus élevées (1%).

Paradoxal direz-vous! Et vous aurez raison.

# Explications
## Qu'est-ce que la DHT?
La DHT (distorsion harmonique totale) traduit la capacité qu'a un ampli à respecter scrupuleusement les signaux d'entrée lors de l'amplification. Il ne doit ni en rajouter ni en enlever. En d'autres termes, et pour faire simple, si l'entrée est constituée d'un signal de fréquence f, la sortie doit être constituée d'un signal de fréquence f mais amplifié. Si la sortie présente des traces de fréquences 2f, 3f, etc..., alors on dit qu'il y a distorsion harmonique car 2f, 3f,... sont des harmoniques de f. Dans ce cas, l'amplificateur a généré en plus du signal de fréquence f, des signaux indésirables de fréquence double (harmonique 2), triple (harmonique 3), etc... La distorsion harmonique total est le rapport en % de la somme quadratique des amplitudes de tous ces signaux à l'amplitude du fondamental. Typiquement, le spectre de la réponse d'un ampli a l'allure suivante :

![spectre](https://github.com/user-attachments/assets/10bddccb-80d3-4dce-b5e5-939682326ffb)
Les raies verticales représentent les harmoniques. En abscisse, on trouve la fréquence, et en ordonnée l'amplitude des signaux.

## Comment un ampli peut-il générer des harmoniques?
Les constructeurs décidèrent donc de faire la chasse aux harmoniques.

Le moyen parfaitement adapté à cette quête était la CONTRE-REACTION.

Cet outil très connu des électroniciens est un asservissement de l'entrée de l'amplificateur sur la sortie. Il s'agit d'un système bouclé qui agit comme une régulation. On prélève une fraction du signal de sortie que l'on réinjecte en opposition de phase sur l'entrée de façon à minimiser les harmoniques indésirables.

## La contre-réaction, comment ça marche?
L'amplificateur peut se représenter de la façon suivante :

![la_rub1](https://github.com/user-attachments/assets/2a05b470-1322-4a11-a7f7-746b55cbe560)

Ve : tension d'entrée

Vs : tension de sortie

A : gain en tension de l'ampli

$\beta$ : facteur de contre-réaction

Le triangle représente l'amplificateur et le carré la contre-réaction.

On voit que : $Vs = A \cdot (Ve – \beta \cdot Vs)$ d'où $\displaystyle \frac{Vs}{Ve} = \frac{A}{(1+A \cdot \beta)}$

Le nouveau gain est donc $\frac{A}{(1+A \cdot \beta)}$. Le gain d'origine de l'ampli (celui sans contre-réaction – on dit aussi en boucle ouverte) est donc divisé par le terme $1+A \cdot \beta$. En général A. b est assez élevé en tout cas par rapport à 1 et on peut donc approximer la formule précédente par $\frac{Vs}{Ve} = \frac{1}{\beta}$. $1 \over \beta$ est une valeur constante et donc linéaire. On démontre, mais je ne le ferai pas ici et je renvoie à l’excellent livre de Michel Girard « Amplificateurs de puissance » §5.2.2.2 page 267, que le taux de distorsion harmonique est divisé par $1+A \cdot \beta$ pour un ampli contre-réactionné. En général A=100000 et $\beta = 0.1$, donc $1+ A \cdot \beta = 10001$. Ce qui signifie que la distorsion harmonique totale est divisée par 10000, d’où les chiffres « fabuleux » de l’époque (DHT < 0.0001%).

Seulement voilà, ces « super-amplis » ne sonnaient pas terribles et en tout cas moins bien que certaines réalisations plus artisanales présentant des DHT de l’ordre du %.







 