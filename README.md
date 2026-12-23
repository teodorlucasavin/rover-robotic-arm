# Braț robotic v5.1

![Brațul în mișcare](poze/animatie.gif)

Braț cu 5 axe și gripper, făcut în Fusion. Are 4 motoare NEMA17 cu reductoare planetare printate 3D, 2 servouri MG996R și degete fin ray.

| Motor | Ce mișcă | Transmisie | Cursă în CAD |
|---|---|---|---|
| 1, NEMA17 | baza | 25:1, 2 trepte | −180° până la 180° |
| 2, NEMA17 | umărul | 125:1, 3 trepte | 0° până la 140° |
| 3, NEMA17 | cotul | 125:1, 3 trepte | −80° până la 90° |
| 4, NEMA17 | încheietura | 25:1, 2 trepte | −130° până la 130° |
| Servo 1, MG996R | rotirea gripperului | 36 la 30 de dinți | −108° până la 108° |
| Servo 2, MG996R | degetele | pinion de 22 de dinți și 2 rack-uri | 1 până la 51 mm între degete |

Fiecare treaptă de reductor este 5:1: sun de 12 dinți, planete de 18, ring gear de 48. La umăr, 0° înseamnă brațul 2 orizontal. La cot și încheietură, 0° înseamnă drept.

## Animația în Fusion

Scriptul importă CAD-ul, face 49 de articulații și 43 de legături între ele, apoi le verifică. Când miști un braț, se învârt și axul motorului, sun-urile, planetele și carrierele lui. Merge în Fusion pe Windows și pe Mac, versiunea din noiembrie 2025 sau mai nouă.

1. Descarcă folderul `Animatie_brat_v5`.
2. În Fusion: **Utilities > Add-Ins > Scripts and Add-Ins**, apoi **+** și alegi folderul.
3. Selectezi `Animatie_brat_v5` și apeși **Run**. Importul durează câteva minute.
4. La final salvezi documentul cu **Ctrl+S**. Articulațiile rămân în el.

Dacă rulezi scriptul din nou cu documentul salvat deschis, pornește direct demonstrația.

**Ca să miști un singur motor:** în browser, la Joints, click dreapta pe una dintre articulațiile de mai jos, apoi **Drive Joints**. Valorile pornesc de la poziția din CAD.

`1_BAZA_motor_1` · `2_UMAR_motor_2` · `3_COT_motor_3` · `4_INCHEIETURA_motor_4` · `5_ROTIRE_servo_1` · `6_DEGETE_servo_2`

**Ca să schimbi demonstrația:** editezi lista `DEMONSTRATIE` de la începutul scriptului. Unghiurile sunt cele reale, în grade, ca în tabelul de sus.

**Ca să păstrezi o mișcare în document:** Assemble > Motion Study și alegi aceleași 6 articulații.

## Unghiuri sigure

Fiecare motor are opritor în CAD, dar unele combinații tot lovesc brațul sau masa. În zonele de mai jos nu se atinge nimic. În ambele, cotul plus încheietura, fără semn, trebuie să rămână sub 195°.

| Zonă | Umăr | Cot | Încheietură |
|---|---|---|---|
| Brațul mai sus | 40° până la 140° | −80° până la 80° | −130° până la 130° |
| Brațul mai jos | 10° până la 130° | −10° până la 90° | −120° până la 120° |

## Ce e aici

| Folder | Conținut |
|---|---|
| `Animatie_brat_v5` | scriptul de Fusion și CAD-ul pe care îl importă |
| `cad` | brațul complet, STEP într-o arhivă |
| `print` | piesele de printat, STL; `_x4` înseamnă 4 bucăți |
| `poze` | animația, ca GIF și MP4 |

În CAD nu sunt șuruburi și piulițe, doar găurile și locașurile lor.
