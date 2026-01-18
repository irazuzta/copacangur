# Solucions Pas a Pas

A continuació es detallen els 12 problemes de la prova.

---

## 1) Les cartes d'en Jan
**Problema:** En Jan té 5 cartes amb nombres naturals. La mitjana és 15. Ordenades, la del mig és 18. Quin és el màxim valor possible per a una carta?

!!! success "Solució: 37"

**Raonament:**

* La suma dels 5 nombres és $5 \times 15 = 75$.
* Siguin els nombres ordenats $x_1 \le x_2 \le x_3 \le x_4 \le x_5$. Sabem que la mitjana és la central, així que $x_3 = 18$.
* Per fer que $x_5$ sigui el més gran possible, hem de fer que la resta ($x_1, x_2, x_4$) siguin el més petits possible.
* Com que són naturals positius, el mínim per a $x_1$ i $x_2$ és 1.
* Com que estan ordenats, el mínim per a $x_4$ ha de ser igual a $x_3$, per tant $x_4 = 18$.
* Suma mínima dels 4 primers: $1 + 1 + 18 + 18 = 38$.
* Valor màxim de l'última carta: $75 - 38 = 37$.

---

## 2) La taula de multiplicar incompleta
**Problema:** Completar una taula de multiplicar amb factors del conjunt $\{2, 3, 4, 5, 6, 7\}$ i trobar el nombre repetit als resultats.

!!! success "Solució: 12"

**Raonament:**

* Tenim una fila amb encapçalament 6. Els resultats són 12 i 42.
    * $6 \times \text{Col}_1 = 12 \Rightarrow \text{Col}_1 = 2$.
    * $6 \times \text{Col}_3 = 42 \Rightarrow \text{Col}_3 = 7$.
* Tenim una columna amb encapçalament 7 (la tercera). A la part inferior hi ha un resultat 21.
    * $\text{Fila}_3 \times 7 = 21 \Rightarrow \text{Fila}_3 = 3$.
* Factors usats fins ara: 6, 2, 7, 3. Falten el 4 i el 5.
* Si la Fila central és 5 i la Columna central és 4, observem que el nombre **12** apareix dues vegades ($6 \times 2$ i $3 \times 4$).

---

## 3) Trossos de corda
**Problema:** Cordes de diferents longituds (8, 10, 12, 15) es tallen en parts iguals (3, 4, 5, 7 trossos respectivament). Quina corda original dona els trossos més llargs?

!!! success "Solució: 8"

**Raonament:**

Calculem la longitud de cada tros:

* Corda de 8 cm en 3 trossos: $8 / 3 \approx 2,66$ cm.
* Corda de 10 cm en 4 trossos: $10 / 4 = 2,5$ cm.
* Corda de 12 cm en 5 trossos: $12 / 5 = 2,4$ cm.
* Corda de 15 cm en 7 trossos: $15 / 7 \approx 2,14$ cm.

El valor més gran és correspon a la corda de 8 cm.

---

## 4) Angles entre tres rectes
**Problema:** Tres rectes es tallen. Tenim arcs de $108^{\circ}$ i $124^{\circ}$. Trobar l'angle gris.

!!! success "Solució: 52"

**Raonament:**

* L'angle suplementari de $124^{\circ}$ és $180^{\circ} - 124^{\circ} = 56^{\circ}$.
* L'angle de $108^{\circ}$ engloba l'angle gris i l'angle de $56^{\circ}$ (pel vèrtex oposat).
* Per tant, Angle Gris + $56^{\circ} = 108^{\circ}$.
* Angle Gris $= 108^{\circ} - 56^{\circ} = 52^{\circ}$.

---

## 5) Descomptes de l'ordinador
**Problema:** Botiga A: Descompte 15% + 90€ extra. Botiga B: Descompte 25%. A la botiga A costa 15€ menys que a la B.

!!! success "Solució: 750"

**Raonament:**

Sigui $x$ el preu base.

$$0,85x - 90 = 0,75x - 15$$

* Passem les $x$ a un costat: $0,85x - 0,75x = 90 - 15$.
* $0,10x = 75$.
* $x = 750$.

---

## 6) El jardí quadrat
**Problema:** Jardí quadrat amb 5 jardineres (4 petites, 1 gran). Àrea total jardineres = 16. Trobar perímetre del jardí.

!!! success "Solució: 32"

**Raonament:**

* Les 4 jardineres petites sumen 8 unitats d'àrea, i la gran 8 unitats (total 16).
* Això implica que el costat del jardí equival a 4 blocs de quadrícula base (on cada bloc té costat 2).
* L'amplada encaixa amb un costat de jardí de 8 metres.
* Perímetre $= 4 \times 8 = 32$.

---

## 7) Construccions de quadradets
**Problema:** Quants quadradets hi ha a la desena construcció? La solució donada és 92.

!!! success "Solució: 92"

**Raonament:**

* El patró segueix la fórmula $n^2 - 8$ (un quadrat de mida $n$ menys 8 peces de les vores).
* Per a la desena ($n=10$):
$$10^2 - 8 = 100 - 8 = 92$$

---

## 8) Múltiple de 2...9
**Problema:** El nombre més petit de 4 xifres múltiple de 2, 3, 4, 5, 6, 7, 8 i 9.

!!! success "Solució: 2520"

**Raonament:**

Fem el mcm dels nombres:
* Potències màximes: $2^3=8$, $3^2=9$, $5$, $7$.
* $\text{mcm} = 8 \times 9 \times 5 \times 7 = 2520$.

---

## 9) Angles del triangle PRS
**Problema:** Triangle PRS on $PQ=PS$, $QS=QR$, angle $P=80^{\circ}$. Trobar angle $R$.

!!! success "Solució: 25"

**Raonament:**

1.  Triangle $PQS$ (isòsceles): $\angle PQS = (180 - 80) / 2 = 50^{\circ}$.
2.  Angle adjacent: $\angle RQS = 180^{\circ} - 50^{\circ} = 130^{\circ}$.
3.  Triangle $SQR$ (isòsceles): Angle $R = (180 - 130) / 2 = 25^{\circ}$.

---

## 10) Els cabells de l'Alba
**Problema:** Inici: 20 cm. Creix 1 cm/setmana, després talla meitat. Quan baixa de 4 cm?

!!! success "Solució: 3"

**Raonament:**

* **Setmana 1:** $(20 + 1) / 2 = 10,5$.
* **Setmana 2:** $(10,5 + 1) / 2 = 5,75$.
* **Setmana 3:** $(5,75 + 1) / 2 = 3,375$.
* 3,375 cm ja és menor que 4 cm.

---

## 11) Àrea del rectangle dividit
**Problema:** Rectangle $ABCD$ dividit en 5 rectangles iguals. Perímetre de cada petit = 20.

!!! success "Solució: 120"

**Raonament:**

* Relació costats: $2x = 3y \rightarrow x = 1,5y$.
* Perímetre: $2x + 2y = 20 \rightarrow x + y = 10$.
* Substituïm: $1,5y + y = 10 \rightarrow y = 4$, llavors $x = 6$.
* Àrea total: $5 \times (6 \times 4) = 120$.

---

## 12) Els rellotges desajustats
**Problema:** Rellotge A endarrereix 3 min/12h. Rellotge B avança 3 min/8h. Coincidència a les 8:00 am.

!!! success "Solució: 480"

**Raonament:**

* A perd 6 min/dia. B guanya 9 min/dia.
* Han de desfasar-se 24h (1440 min) per marcar la mateixa hora AM.
* Dies A: $1440/6 = 240$. Dies B: $1440/9 = 160$.
* $\text{mcm}(240, 160) = 480$.
