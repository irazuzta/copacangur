---
tags:
  - "Estocàstic"
  - "CE2"
---

# 1) Les cartes d'en Jan 

!!! abstract " **Competència:** CE2 (Raonament) | **Sentit:** Estocàstic"

**Problema:** En Jan té 5 cartes amb nombres naturals. La mitjana és 15. Ordenades, la del mig és 18. Quin és el màxim valor possible per a una carta?

!!! success "La solució és 37"

**Raonament inicial:**
    
* La mitjana de cinc nombres és $\dfrac{x_1+x_2+x_3+x_4+x_5}{5}=15$.
* Podem multiplicar per 5 i ens queda que la suma dels 5 nombres és $x_1+x_2+x_3+x_4+x_5=5 \times 15 = 75$.
* Siguin els nombres ordenats $x_1 \le x_2 \le x_3 \le x_4 \le x_5$. Sabem que la mitjana (la central) és 18, així que $x_3 = 18$. És important notar que no ens diuen que els nombres han de ser diferents.
* Per fer que $x_5$ sigui el més gran possible, hem de fer que la resta ($x_1, x_2, x_4$) siguin el més petits possible.

**Càlcul final:**

* Suma mínima dels 4 primers: $1 + 1 + 18 + 18 = 38$.
* Valor màxim de l'última carta: $75 - 38 = 37$.