---
tags:
  - "Algebraic"
  - "CE4"
---

# 7) Construccions de quadradets

!!! abstract " **Competència:** CE4 (Patrons) | **Sentit:** Algebraic"

**Problema:** Observeu la seqüència de figures formades per quadradets. La primera figura té 1 quadradet, la segona en té... (vegeu imatge). Seguint aquest patró, quants quadradets formaran la desena construcció?

![Construccions](../../../imatges/2023/tarda/ex7.jpg){ width="350"}

!!! success "La solució és 92"

**1r raonament:**

* Comptem els quadrats de cada figura: 20, 28, 36...
* Observem que va de 8 en 8.
* Calculem el desé terme (de la progressió aritmètica): 92

**2n raonament:**

* Comptem en cada cas quants quadrats falten respecte un suposat quadrat sencer on no faltés cap quadradet.
    * Fig 1: Els 4 dels extrems i 1 al mig.
    * Fig 2: Els 4 dels extrems i 4 al mig: $2^2=4$.
    * Fig 3: Els 4 dels extrems i 9 al mig: $3^2=9$.
* A la desena construcció li faltarien 4 dels extrems i $10^2=100$, o sigui 104
* Ara només cal calcular quants quadrats serien el quadrat sencer. Si la primera figura és $5\times 5=24$, la desena és $14\times 14 = 196$
* Per tant, $196 - 104 = 92$

**Terme general:**

* A partir de l'argument anterior tenim que el nombre de quadradets en funció de $n$, seria: $(n+4)^2-n^2-4$. Si desenvolupem, ens queda $8n+12$