---
tags:
  - "Numèric"
  - "CE2"
---

# 12) Els rellotges desajustats 

!!! abstract " **Competència:** CE2 (Raonament) | **Sentit:** Numèric"

**Problema:** Tenim dos rellotges desajustats. El rellotge A s'endarrereix 3 minuts cada 12 hores, mentre que el rellotge B s'avança 3 minuts cada 8 hores. Si avui a les 8:00 del matí els hem posat a l'hora correcta, quants dies han de passar perquè tornin a marcar exactament la mateixa hora i que aquesta sigui la correcta?

!!! success "La solució és 480"

**Raonament (cicle de 24 hores):**

Perquè un rellotge torni a marcar l'hora correcta (24h), ha de tenir un desfasament acumulat de exactament 1.440 minuts ($24 \times 60$).

1.  **Rellotge A:** * S'endarrereix 3 minuts cada 12h, que són **6 minuts al dia**.
    * Dies per completar un cicle de 24h: $1440 / 6 = \mathbf{240}$ **dies**.
2.  **Rellotge B:** * S'avança 3 minuts cada 8h. Com que un dia té tres franges de 8h, s'avança **9 minuts al dia**.
    * Dies per completar un cicle de 24h: $1440 / 9 = \mathbf{160}$ **dies**.

**Càlcul final:**

Busquem el primer moment en què tots dos hagin completat cicles enters de 24 hores. Això es calcula amb el mínim comú múltiple dels dies de cada un:

* Múltiples de 240: 240, **480**, 720...
* Múltiples de 160: 160, 320, **480**, 640...

El $\text{mcm}(240, 160) = 480$. Per tant, han de passar **480 dies**.