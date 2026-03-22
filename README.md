# Analisi Spettrale e Diagonalizzabilità di Matrici in MATLAB

> Progetto universitario — Voto: 4/4

---

## Panoramica

Il progetto si concentra sull'analisi numerica delle proprietà spettrali di matrici quadrate, reali o complesse. In particolare, vengono sviluppati algoritmi per determinare se una matrice è **diagonalizzabile**, calcolando e confrontando le molteplicità associate a ciascun autovalore.

Il cuore del lavoro risiede in tre funzioni MATLAB che lavorano in sinergia:

1. stima della **molteplicità geometrica** tramite decomposizione LU
2. calcolo della **funzione caratteristica** in forma numericamente stabile
3. stima della **molteplicità algebrica** con un metodo iterativo di Newton modificato

---

## Struttura del progetto

### `multgeo(A, λ, toll)`

Determina la molteplicità geometrica dell'autovalore `λ` contando le righe (quasi) nulle ottenute dalla fattorizzazione LU della matrice `(A − λI)`.

| Parametro | Descrizione |
|-----------|-------------|
| `A` | matrice quadrata reale o complessa |
| `λ` | autovalore di interesse |
| `toll` | soglia di tolleranza numerica |

**Ritorna** `k` — la dimensione del nucleo (autospazio) associato a `λ`.

---

### `myobjective(z, A)`

Valuta la funzione caratteristica `f_A(z) = det(A − zI)` e la quantità ausiliaria:

```
g_A(z) = −f_A(z) / f_A'(z)
```

utile per stabilizzare il metodo iterativo usato in `multalg`.

| Parametro | Descrizione |
|-----------|-------------|
| `z` | punto nel piano complesso |
| `A` | matrice quadrata |

**Ritorna** `f` (valore del determinante) e `g` (rapporto stabile per Newton).

---

### `multalg(A, l0, toll, it, maxit)`

Stima la molteplicità algebrica di un autovalore attraverso un metodo di Newton con ordine di convergenza adattivo. La molteplicità viene dedotta dall'analisi della velocità di convergenza delle iterazioni.

| Parametro | Descrizione |
|-----------|-------------|
| `A` | matrice quadrata |
| `l0` | stima iniziale dell'autovalore |
| `toll` | criterio di arresto |
| `it` | iterazioni minime prima di stimare la molteplicità |
| `maxit` | limite massimo di iterazioni |

**Ritorna:**
- `l` — autovalore convergente
- `m` — molteplicità stimata
- `flag` — `1` se la convergenza è avvenuta, `0` altrimenti

---

## Come testare

Le matrici di test si costruiscono nella forma `A = Q' * J * Q`, dove:
- `Q` è una matrice ortogonale (ad esempio dalla fattorizzazione QR di una matrice casuale)
- `J` è una matrice di Jordan con autovalori e molteplicità scelte

Scenari consigliati per la validazione:

| Scenario | Dettagli |
|----------|----------|
| Autovalori separati | molteplicità 1, facile convergenza |
| Autovalori ravvicinati | stress test della stabilità numerica |
| Alta molteplicità | da 3 a 7, per verificare la stima di `m` |

---

## Fondamenti teorici

- La **molteplicità geometrica** di `λ` è la dimensione del suo autospazio: `dim ker(A − λI) = n − rank(A − λI)`
- La **molteplicità algebrica** è l'ordine con cui `λ` è radice del polinomio caratteristico `f_A(x)`
- Una matrice è **diagonalizzabile** se e solo se per ogni autovalore le due molteplicità coincidono

---

## Requisiti

- MATLAB (versione con supporto per aritmetica complessa e fattorizzazione LU)
- Nessun toolbox aggiuntivo necessario
