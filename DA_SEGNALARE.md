# Da segnalare all'autore di FLINT (17/12/2026)

Branch di sole note: non va unito né proposto upstream. Il lavoro da proporre è il branch `feature/plog-and-ytf` (6 commit sopra upstream `5b1b3f5`, release 2.1.1). Qui ci sono i testi pronti per domani: la pull request, due issue e un messaggio breve su Mattermost.

Stato verificato il 17/12: `feature/plog-and-ytf` ricompilato da zero con gfortran 13.3 (`./install.sh build --compilers=gnu`), `ctest` 24/24 superati (4 disabilitati come su upstream), nessun warning nei file modificati. I numeri su M0 vengono dal resoconto di Gemini (verifiche fuori dalla repository, M0 non è stato copiato in FLINT).

Ordine consigliato: prima il messaggio su Mattermost, poi la pull request, poi le due issue. La seconda issue va nella repository di OSLO, non di FLINT.

## 1. Pull request: `feature/plog-and-ytf` → `MarcoGrossi92/FLINT:main`

Titolo: `Chemistry: PLOG reactions, orders on PLOG, YTF.py support for PLOG/orders/fractional stoichiometry`

```markdown
## What

Support for the reaction features used by a large Cantera mechanism (249 species, 3208 reactions: 216 PLOG,
1334 irreversible, explicit and negative orders, fractional stoichiometric coefficients), in both chemistry paths.

- General path: new reaction type `pressure-dependent-Arrhenius` in `chemistry-info.txt` and new table
  `chemistry-Plog.dat` (k(T) on the 1 K grid for every pressure level). Rate as in Cantera 3.x: linear
  interpolation of ln k in ln p between the two neighbouring levels, endpoint clamping outside the levels, sum of
  expressions with the same pressure. Pressure from the ideal gas, p = R T sum(c). `kc <= 0` marks an irreversible
  reaction, as for the fall-off tables. The reaction-count limit of 9999 (I4 format) is removed.
- `Reaction orders` block extended to PLOG reactions (negative orders give zero rate at zero concentration,
  non-reactant orders, explicit 0). Orders on fall-off reactions are still refused (`ios = 2`).
- `utils/YTF.py`: PLOG, explicit orders, exact real fractional stoichiometry (int(n) truncation removed),
  irreversibility read from `reaction.reversible`, default third-body efficiency, chunked `omegadot`, error on
  unsupported reaction types, `-o/--name` options. `pow_order`/`ipow` moved to `FLINT_Lib_Chemistry_data`.
  `utils/mechanism_contract.py` updated and the contract modules regenerated.
- Tests: `chemistry/plog` and `chemistry/ytf` (quick), fixtures written with Cantera by `make_plog.py` and
  `make_ytf.py`. Docs (native format, chemistry generation, kinetics theory) and CHANGELOG updated.

## Verification

- gfortran 13.3, RELEASE: ctest 24/24 (Troyes and TSR-* disabled as on main). DEBUG with -fcheck=all
  -ffpe-trap=invalid,zero,overflow: chemistry tests pass, no warnings in the changed files.
- `chemistry/plog`: max relative error vs Cantera 3.2 <= 1.5e-14 (rates and wdot, inside and outside the pressure
  levels, duplicates, irreversible reactions). `chemistry/ytf`: <= 2e-15 vs Cantera, <= 3e-16 vs general.
- Outside the repository, on the 249-species mechanism: wdot vs Cantera <= 4e-16; constant-volume batch reactor
  (CVODES, rtol 1e-8) at 3000 K/40 bar, 2600 K/5 bar, 2200 K/1.5 bar within the test-batchF tolerances
  (max dT/T 1.5e-5); the compiled routine is 13-14 times faster than the general path.

## Not tested

ifx; the build with USE_CANTERA=ON; the docs build.

## Open points

- ATLAS should write `chemistry-Plog.dat` (format in `docs/user/input/native.md`); here the tables are written by
  `make_plog.py` for the tests only.
- Size: 1 K tables for 3208 reactions between 1000 and 4001 K are about 0.7 GB (about 3.7 GB up to 15000 K).
  The compiled routine still reads the k(T) tables.
```

## 2. Issue su FLINT: taglio a zero delle concentrazioni in `rhs_native`

Titolo: `rhs_native: clipping concentrations at zero slows down CVODE on large mechanisms`

```markdown
`rhs_native` (src/lib/Lib_Chemistry_rhs.f90) evaluates the sources on `max(Z(1:ns), 0)`. Small negative
concentrations (of the order of the absolute tolerance) are normal in a stiff BDF integration and in the
finite-difference Jacobian; with the clipping the right-hand side has a kink at zero, the estimated Jacobian no
longer matches the system and CVODE refactors it much more often.

Observed with a 249-species mechanism, constant-volume batch with persistent CVODES:
- H2/air: 1054 Jacobians and 63.97 s with the clipping, 27 Jacobians and 2.18 s without it;
- one case at 2200 K / 1.5 bar drifts by +13.16 K at rtol = 1e-7 with the clipping, not without it
  (at rtol = 1e-8 both are within the test tolerances).

Also, `F = -1` when T leaves the tables is an unrecoverable failure for CVODE; returning the recoverable flag
(1) would let it retry with a smaller step.

Question before any change: is the clipping needed elsewhere (MOSE, Radau5, real orders on negative values)?
A possible option: evaluate on Z as is and clip only where a non-integer power needs it, or make the clipping
selectable.
```

## 3. Issue su OSLO: CVODE ricreato a ogni chiamata

Repository: OSLO (dipendenza di FLINT, release v1.1.2 in `deps.lock`).

Titolo: `wrap_cvode: CVODE memory created and freed at every call`

```markdown
`wrap_cvode` (src/lib/oslo.f90) creates the SUNDIALS context, the vectors, the linear and nonlinear solvers and
the CVODE memory, integrates from t1 to t2 and frees everything at every call. In a batch reactor advanced in
many output steps, and in a CFD cell-by-cell integration, CVODE restarts each time from order 1 with a new
Jacobian. The maximum number of steps comes from IWORK (10000 in the driver used here).

With a 249-species mechanism a persistent CVODES (created once, FCVodeReInit between calls) was markedly faster.
Would a persistent mode (or a reinit path) fit OSLO's design?
```

## 4. Messaggio breve su Mattermost (in italiano)

```text
Ciao, ho fatto la fork di FLINT e aggiunto quello che serve a M0: reazioni PLOG (216 nel meccanismo, quasi tutte del
fondo), ordini anche negativi sulle PLOG per la cattura, e nel convertitore YAML -> Fortran PLOG, ordini, coefficienti
frazionari e reazioni irreversibili. Test tutti verdi (24/24) e reattore 0D con M0 uguale a Cantera; la via compilata
è 13-14 volte più veloce. Apro la pull request. Due cose da chiederti: chi aggiorna ATLAS per scrivere le tabelle dei
PLOG (il formato è nella documentazione della PR), e due possibili migliorie che ho visto sul codice esistente (taglio
a zero delle concentrazioni in rhs_native e CVODE ricreato a ogni chiamata in OSLO): le apro come issue così decidi tu.
```
