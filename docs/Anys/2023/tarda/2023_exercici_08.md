---
tags:
  - "Numèric"
  - "CE4"
---

# 8) Múltiple de 2...9 

!!! abstract " **Competència:** CE4 (Algorítmica) | **Sentit:** Numèric"

**Problema:** Quin és el nombre natural més petit de 4 xifres que és múltiple de 2, 3, 4, 5, 6, 7, 8 i 9 simultàniament?

!!! success "La solució és 2520"

**Raonament:**

Hem de fer el mínim comú múltiple (mcm) de tots els nombres del 2 al 9.
Agafem els factors amb la potència màxima:
* $2^3 = 8$ (inclou el 2, 4 i 8)
* $3^2 = 9$ (inclou el 3 i el 9)
* $5$
* $7$
* El 6 ja està inclòs en $2 \times 3$.

Càlcul: $\text{mcm} = 8 \times 9 \times 5 \times 7 = 72 \times 35 = 2520$.
Com que 2520 té 4 xifres, aquest és el més petit.