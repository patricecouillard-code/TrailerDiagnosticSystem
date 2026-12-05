# Document Technique et de Conception
## Testeur/Diagnostiqueur Universel Véhicule ↔ Remorque

**Version :** 33.0 — **4 décembre 2026** (Chantier 16 : jauge à 3 × LM2901N sur la carte de façade v3)
**État de référence :** dépôt `patricecouillard-code/trailerDiagnosticSystem`, état poussé par Pat le 4 déc. 2026 (commits `1628284` « Chantier 16 – PCB façade » et « Façade v3 – Gerbers + perçage »). Projet principal : 670 composants (667 montés, 2 non montés R201 / R202, D201 hors nomenclature), 32 pages, **ERC 0 / 0** (4 déc.) ; carte principale 4 couches 300,3 × 276,2 mm, **DRC 0 / 0** (routage du 14 nov., commit `0dcfba6` ; **cuivre inchangé** par le Chantier 16, seules des valeurs changent). Projet Façade : 81 composants (27 partagés + 54 propres), pages 33-35, **ERC 0 / 0** ; carte de façade **v3** 280 × 185 mm, **DRC 0 / 0** (4 déc.). Boîtier : modèle Fusion `Boitier_Prototype` (2-4 déc.).

> **Numérotation des références :** n° de page × 100 + rang (réannotation du 7 nov.). Les versions 22 à 30 et les chantiers 1 à 11 utilisent les anciennes références : `Reannotation_v1.xlsx` fait le lien (Annexe B).

### Ce que la v33 intègre (depuis la v32.1 du 4 déc.)

- **Chantier 16 — jauge du pack :** le **LM3914N** (obsolète chez TI, 0-70 °C seulement) est remplacé par **3 × LM2901N + TL431AILP sur la carte de façade**, agrandie de 30 mm vers l'arrière (**280 × 185 mm**, 2 entretoises de plus H8 / H9). Carte principale : **aucun changement de cuivre** — R205 18 kΩ → **47 kΩ**, R201 / R202 **non montées**, U202 = **socle DIP-18 vide + pont Aries 18-600-10** (patte 5 → patte 1). Liaison par le câble J3201 existant (patte 17 = `Facade_Signal_Jauge`). Façade v3 routée, DRC 0 / 0, STEP contrôlé dans Fusion (0 interférence), Gerbers + ODB++ v3 ; plaque : 2 trous Ø3,4 de plus et trait de sérigraphie bande / voltmètre descendu à Y 49 (§6.1.6, §8, §9.2, §9.4).
- **Nomenclatures :** `TrailerDiagnosticSystem_BOM.xlsx` mise à jour ; **nouvelle `Facade/Facade_BOM.xlsx`** (pièces soudées sur la carte de façade) ; `Correspondance_References_Facade.xlsx` et `Pieces_Hors_Carte.xlsx` mises à jour (Annexe A).
- **Demande de soumission v3** (`Demande_Soumission_PCB_v3.xlsx`, `Facade_v3-odb.zip`) (§9.4).

### Ce que la v32 intégrait (depuis la v31.1 du 8 nov.)

- **v32.1 (4 déc.) — résistances de charge :** les 7 résistances TE à boîtier alu (HSA25 / HSA50) ne tenaient pas dans le boîtier ; remplacées par des **Caddock MP9100** (TO-247, 100 W, boîtier isolé) vissées sur la paroi arrière au-dessus des TO-220 ; **R2709 passe de 4,7 Ω à 5 Ω** (4,7 Ω introuvable en MP9100). Champs mis à jour dans le schéma et le PCB (borniers inchangés, cuivre inchangé).
- **Chantier 12 → 14 — boîtier :** valises et boîtiers du commerce abandonnés ; **boîtier en plaques d'aluminium** dessiné dans Fusion, **dissipateur Fischer SK 56** sur la paroi arrière, 15 TO-220 vissés à travers la paroi, pack 3S sur une **trappe** sous le fond (§8).
- **Chantier 13 — carte principale :** une seule carte **4 couches, 300,3 × 276,2 mm**, cuivre extérieur 2 oz, placement en cellules, routage terminé, DRC 0 / 0 (§9.1).
- **Chantier 14 et report du 2 déc. — carte de façade v2 :** placement aligné sur la façade Fusion du 29 nov., reroutage, DRC 0 / 0, Gerbers et ODB++ (§9.2 ; remplacée par la v3 du Chantier 16).
- **Chantier 15 — câbles externes :** VEHICLE, TRAILER et pinces de batterie ; numérotation des lames 7 broches corrigée (§3.3, §3.4).
- **Pièces hors carte changées :** fusibles **Littelfuse 314** + porte-fusibles **Schurter FUS** (2 déc.) ; prise de recharge **Switchcraft L721AU** et chargeur **Power Portable** (27 nov.) ; supports de voyant **HLMP-0103** (9 nov.).
- **Lot de nomenclature du 3 déc. :** fabricant et MPN pour **toutes** les pièces ; R105 / R107 en ½ W ; R311 = 1,8 kΩ ¼ W ; Micro-Fit dorés dans les deux projets (Annexe A).

> **Légende**
> - `✅ VÉRIFIÉ KICAD` : extrait directement des fichiers KiCad.
> - `🔵 PROPOSÉ` : en attente d'une décision de Pat.
> - `⏳` : attend une pièce, une mesure ou un achat.

> **Documents de chantier** (base de connaissances du projet) : `Chantier_1` à `Chantier_16`, `Revue_Complete_2026-10-13`, `Revue_Simulation_2026-11-06`, `Reprise_Boitier_2026-11-29`, `Boitier_Pack_Trappe`, `Bande_Arriere_Disposition`, `Facade_Modifs_A_Reporter_KiCad`, `Demande_Soumission_PCB`, `Lot_MPN_2026-12-03`, `Export_STEP_Carte_principale`, `Version_2_0_Idees`. Ils gardent le détail et l'historique ; ce document en garde la synthèse, à jour. **En cas de contradiction, la v33 a préséance sur les chantiers antérieurs au 4 déc. (Chantier 16 inclus).**

---

## 📐 RÈGLES DE CONCEPTION (à appliquer en tout temps)

> Ces règles ont préséance sur toute autre considération (coût, esthétique, simplicité), sauf mention contraire explicite dans la règle elle-même.

**R1 — 100 % analogique.** Aucun microcontrôleur, aucun composant programmable, aucun firmware. *Exceptions documentées : modules fermés sans logique de décision — module voltmètre/ampèremètre de façade, convertisseur isolé PS201, BMS201 (protection matérielle, sans microcontrôleur).*

**R2 — Robustesse avant élégance.** Entre deux solutions, on retient la plus fiable, sauf si l'option la plus simple n'entraîne aucun compromis de fiabilité.

**R3 — Test d'utilité.** Si une composante ou une fonction n'est pas utile, on l'oublie.

**R4 — Qualité des pièces.** Pièces de qualité, robustes, sauf coût exorbitant. On retient la meilleure pièce même si elle est temporairement hors stock ; rien n'est commandé avant la fin de la conception. **Température : on retient toujours la plage de fonctionnement (operating), jamais la plage de stockage.** Toute référence de pièce est vérifiée chez un distributeur (statut actif, stock, prix) **avant** de concevoir autour (leçon du Chantier 16). Prix en $ CA.

**R5 — Montage traversant partout.** Exception unique, deux exemplaires : **LM74610** (U203 et U401), qui n'existe qu'en boîtier SMD.

**R6 — Type d'étiquette toujours précisé** : **locale** (sa feuille seulement), **globale** (tout le projet), **hiérarchique** (patte sur le rectangle parent). **Un seul nom par réseau** ; aucune exclusion ERC acceptée comme solution.

**R7 — Socket turned-pin** pour les circuits intégrés DIP (LM2901N : 14 sur la carte principale, 3 sur la façade). Le socle DIP-18 de U202 reçoit le pont du Chantier 16. Exceptions : TO-220 et LM74610.

**R8 — Revalidation par calcul réel** de toute valeur fixée par une plage indicative (courant nominal, P = I²R, marge), avant fabrication.

**R9 — Aucune fonction de sécurité ne repose sur une étiquette globale ou hiérarchique.** Toute liaison qui participe à une protection (coupure, alarme, surchauffe, blocage) est un **vrai fil** ou une **étiquette locale** (les deux bouts sur la même feuille). *Origine : incident du 19 sept. (drain du transistor de surchauffe BRAKE isolé par le retrait d'une étiquette, sans erreur ERC).* Schéma conforme : protections du Chantier 9 (D202, Q207, R220) par fils ; `Bus_CutOff_Gate`, `Injection_Fault` en étiquettes locales.

**R10 — Triple protection.** L'appareil protège en tout temps **le véhicule** (aucune injection de courant), **lui-même** (inversion, surtension, court-circuit, transitoires) et **la remorque** (jamais plus que ce que fournit un véhicule, ~14,4-14,8 V, y compris sur la ligne de charge de la batterie des roulottes).

**Préfixe des potentiomètres :** `R` (décision finale de Pat, 7 nov.).

**Convention des valeurs et des champs :** `kΩ` / `Ω` / `MΩ` sans espace, `k` minuscule, point décimal (ex. `4.7kΩ`). Valeur électrique dans **Value** ; **Fabricant** et **MPN** remplis pour toutes les pièces (3 déc.) ; **Description** en français avec la plage de fonctionnement quand elle compte ; un seul champ d'étiquette, **Etiquette** (sans accent). Ces champs sont cachés et ne touchent pas le cuivre.

**Règles de travail KiCad (leçons de nov.-déc.) :**
- Les fichiers que KiCad ouvre sont à la racine de `…\TrailerDiagnosticSystem(Claude)\` ; le **dépôt GitHub est le sous-dossier `TrailerDiagnosticSystem\`** : Claude y copie les fichiers modifiés et dit à Pat quand faire Commit + Push.
- Ne jamais cliquer « Apply, Save Schematic & Continue » dans la fenêtre de nomenclature (elle ajoute à toutes les pièces les champs de la liste `fields_ordered`).
- Après une modification de champs dans le schéma : **Tools → Update PCB from Schematic** (seule la case « Update footprint fields from symbols » cochée), sinon le DRC signale `footprint_symbol_field_mismatch`.
- Message « Recover Unsaved Changes » à chaque ouverture : causé par un dossier `.history` bloqué ; le renommer (réglé le 2 déc.).
- Vérifier la place réelle dans le boîtier (Fusion, par script) **avant** de dessiner un ajout sur une carte (leçon du Chantier 16).

---

## 💡 SUGGESTIONS ET IDÉES (registre)

| Idée | Proposée par | Statut |
|---|---|---|
| Confirmation lumineuse de la position des interrupteurs MODE et SOURCE | Pat | ❌ Refusée |
| Jauge de batterie 10 segments | Pat | ✅ 3 × LM2901N + TL431 sur la carte de façade, bargraph D201 (§6.1.6, Chantier 16) |
| Support/pied pour poser le testeur à angle | Pat | ⏳ Non repris dans le boîtier alu ; 4 pieds plats (§8) |
| Buzzer actif, buzzer sur défaut de masse | Pat | ✅ BZ3101 (§6.6) |
| Socket turned-pin | Pat | ✅ R7 |
| Chaîne de mesure TRAILER indépendante | Pat | ✅ |
| 4 feuilles par canal (Canal / Vehicule / Trailer / Bloc_Test) | Pat | ✅ |
| Revalidation par calcul réel | Pat | ✅ R8 |
| PTC dédiée côté VEHICLE | Claude | ❌ Refusée (R3) |
| Mesure de la résistance des aimants à ~1 A (au lieu de simuler un freinage) | Claude | ✅ §7.5 |
| RL fixe ~1 A sur les canaux d'éclairage | Claude / Pat | ✅ §10.1 |
| Sélecteur rotatif pour le voltmètre, cadran regroupé VEHICLE / TRAILER | Pat | ✅ SW101 (§7.4) |
| BRAKE = 12 V auxiliaire, AUX = frein électrique | Pat | ✅ §3.3 |
| Étireur d'impulsions sur AUX (contrôleurs PWM) | Claude | ✅ §7.5.2 |
| Étireur pour les clignotants LEFT/RIGHT | Claude | ❌ Refusé (8 nov.) : l'alternance vert / violet montre le rythme du clignotant (livret) |
| Faire clignoter LEFT/RIGHT en mode TRAILER | Pat | ❌ Écarté (8 nov.) : 12 V continu ; l'ampèremètre détecte l'ampoule grillée parmi plusieurs (livret) |
| Protection thermique AUX côté TRAILER | Pat | ✅ TH2801 |
| Capteur PNP + diode d'écrêtage MUR1520G (mesure TRAILER) | Claude | ✅ §7.2.3 |
| Bloc « BATT. EXT. » | Pat | ✅ §6.1.3 |
| Pince au châssis + comparateur à fenêtre (mesure de masse) | Claude / Pat | ✅ §6.5 |
| Ventilateur dans le boîtier | Pat | ❌ Écarté — dissipateur SK 56 passif (§8) |
| Thermostat de coupure générale (« option A ») | Claude | ❌ Abandonné le 11 nov. (aurait demandé de couper aussi les charges VEHICLE ; aucun changement au schéma) |
| Câbles fixes sortant du boîtier | Claude | ❌ Refusé par Pat |
| Carte de façade séparable, 3 câbles IDC par zone | Pat | ✅ §9.2 |
| Même DEL RGB 5 mm pour les 14 voyants (grosseur et aspect uniformes) | Pat | ✅ §7.0 |
| DEL « COLD » : recharge bloquée sous ~15 °C | Pat | ✅ §6.1.4 |
| Fusibles accessibles de l'extérieur | Pat | ✅ Schurter FUS sur la bande arrière (§8) |
| Pack retirable par une trappe sous le fond | Pat | ✅ §8 |
| Livret d'instructions | Pat | 📌 `Livret_Instructions.docx` / `Livret_Technique.docx` ; notes en Annexe C |
| Résistances de mouillage pour les boutons | Claude | ❌ Exclues définitivement (Pat, contacts dorés) |
| Coupure d'entrée 24 V | Claude | 📌 Option réservée (JP201), conçue plus tard (§6.1.5) |
| Coins ronds, plaques encastrées | Pat | 📌 Reportés à la version 2.0 (`Version_2_0_Idees`) |
| Jauge : carte fille dans le socle de U202, ou bloc sur la carte principale | Claude | ❌ Écartés (Chantier 16 : couloir des faisceaux 12 AWG ; carte principale pleine) |

---

## 1. Objectif du projet

Appareil portable de diagnostic du circuit électrique d'attelage, dans deux directions :

- **Mode VEHICLE** : branché sur la prise du véhicule, l'appareil **simule une remorque** et vérifie que le véhicule envoie chaque signal (position, clignotants, recul, 12 V auxiliaire, frein électrique).
- **Mode TRAILER** : branché sur la prise de la remorque, l'appareil **simule le véhicule**. Il vérifie le câblage et les feux, la résistance des électroaimants de frein, les ouverts, les courts-circuits et les mauvaises masses.

Prises nord-américaines 4, 5 et 7 broches (câbles de test 7 broches + adaptateurs du commerce pour 4 et 5 broches). Pile interne rechargeable ou batterie 12 V externe. Usage et rangement : **garage québécois**, −30 à +40 °C, humidité, condensation, chocs.

---

## 2. Exigences fonctionnelles

| # | Exigence | Détail |
|---|----------|--------|
| F1 | Sélecteur de mode | SW501, 3 positions TRAILER / OFF / VEHICLE ; vérification de cohérence du câble branché (§6.4) |
| F2 | Connecteurs supportés | 7 broches (RV blade) par les câbles de test ; 4 et 5 broches par adaptateurs du commerce ; deux embases Ecomate sur la bande arrière du dessus (§3.4) |
| F3 | Alimentation double | Pack interne 3S **et** batterie 12 V externe (pinces) |
| F4 | Basculement d'alimentation | Sans coupure au branchement (diode idéale U203/Q201) |
| F5 | Protection du véhicule | Aucune injection de courant vers le véhicule ; isolement par optocoupleurs |
| F6 | Auto-protection | Inversion, surtension, surintensité, court-circuit, transitoires |
| F7 | Détection de défaut | Ouvert / normal / court, par canal |
| F8 | Interface | DEL RGB par canal (§5.0), 8 voyants d'alarme, buzzer, jauge du pack, voltmètre/ampèremètre |
| F9 | Environnement | Boîtier aluminium ; **IP54** visé (pluie battante de toutes les directions, pas d'immersion — Pat, 9 nov.) ; fonctionnement −30 à +40 °C (§8) |
| F10 | Conception analogique | R1 |
| F11 | Robustesse | R2 |

---

## 3. Brochages

### 3.1 Prise plate 4 broches

| Broche | Couleur | Fonction |
|---|---|---|
| 1 | Blanc | Masse |
| 2 | Brun | Position / plaque |
| 3 | Jaune | Clignotant / stop gauche |
| 4 | Vert | Clignotant / stop droit |

### 3.2 Prise plate 5 broches

Comme la 4 broches, plus un 5ᵉ fil dont la fonction varie selon le fabricant. **Adaptateurs du commerce** (CURT 57240, 57250 / 57251, 57185 / 57184) ; le 5ᵉ fil est le **recul** (Chantier 15).

### 3.3 Prise 7 broches (RV blade, SAE J2863 / J560) et canaux de l'appareil — ✅ corrigé (Chantier 15)

Numéros = chiffres moulés sur les fiches 7 lames (norme RV blade). **La v31 utilisait une autre numérotation : elle est remplacée par celle-ci.**

| Lame | Couleur | Fonction | **Canal** |
|---|---|---|---|
| 1 | Blanc | Masse | GND |
| 2 | Bleu | Frein électrique | **AUX** (sérigraphie « FREIN ÉLECT. ») |
| 3 | Brun | Position | TAIL |
| 4 | Noir | 12 V auxiliaire | **BRAKE** (sérigraphie « 12V AUX ») |
| 5 | Jaune | Gauche (+ stop) | LEFT |
| 6 | Vert | Droit (+ stop) | RIGHT |
| 7 (centre) | Violet | Recul | BACKUP |

> Il n'existe **pas** de lame « stop » séparée : le stop passe par les lames gauche et droite. Le nom de canal **BRAKE** est conservé dans KiCad, mais il porte le **12 V auxiliaire**.

### 3.4 Prises de test VEHICLE / TRAILER et câbles ✅ VÉRIFIÉ KICAD (Chantier 15)

**Amphenol Ecomate C16-3, taille 2, 12 contacts + PE**, baïonnette ¼ tour, IP65 branché, −40 à +125 °C, ≥ 500 cycles. **4 gros contacts Ø 2,5 mm (21 A) : 1, 2, 3 et PE** ; 9 petits Ø 1,6 mm (11 A) : 4 à 12. Montées sur la **bande arrière du dessus du boîtier** (§8) : bride 50 × 50, 4 × Ø4,2 à 40 mm, découpe Ø43,2, **rondelles d'étanchéité sous les 4 vis** (exigence du catalogue) ; boîtier PA66 **noir**.

| Réf. | Rôle | Pièce | Sur la carte |
|---|---|---|---|
| J103 | Embase VEHICLE (mâle) | Ecomate **C016 10C012 000 2** ; fiche de câble femelle **C016 10E012 005 2** (câble Ø 19-21 mm) | Non |
| J104 | Embase TRAILER (femelle) | Ecomate **C016 10G012 000 2** ; fiche de câble mâle **C016 10I012 005 2** | Non |
| J101 / J102 | Arrivée du faisceau de J103 / J104 sur le PCB | Molex **Mega-Fit 2×5** 0768290010 | Oui |

**Contacts à sertir (1,5-2,5 mm²) :** gros VN 01 025 0010 (mâle) / VN 02 025 0010 (femelle) ; petits VN 01 016 0005 / VN 02 016 0005 — suffixe **(2) doré pour 8 et 9** (détection, pince), (1) argenté pour les autres. *(La référence « VN01 016 0004 2 » de la v31 n'existe pas.)*

**Brochage commun** (contact n de l'Ecomate = brin n du faisceau = patte n de J101/J102) :

| Contact | Réseau VEHICLE (J101 / J103) | Réseau TRAILER (J102 / J104) | Lame 7 broches (câble) |
|---|---|---|---|
| 1 | `GND` | `GND` | 1 (blanc) |
| 2 | `Vehic_Fil_Tail` | `Trailer_Fil_Tail` | 3 (brun) |
| 3 | `Vehic_Fil_Brake` | `Trailer_Fil_Brake` | 4 (noir, 12 V aux.) |
| 4 | `Vehic_Fil_Left` | `Trailer_Fil_Left` | 5 (jaune) |
| 5 | `Vehic_Fil_Right` | `Trailer_Fil_Right` | 6 (vert) |
| 6 | `Vehic_Fil_Backup` | `Trailer_Fil_Backup` | 7 (violet, centre) |
| 7 | `Vehic_Fil_Aux` | `Trailer_Fil_Aux` | 2 (bleu, frein élect.) |
| 8 | `Vehic_Detect` | `Trailer_Detect` | — (pont vers le contact 1 dans la fiche) |
| 9 | `Vehic_Pince` | `Trailer_Pince` | — (fil de pince au châssis, sortie en Y) |
| 10 | `GND` | `GND` | 1 (blanc) |
| 11, 12 | non connecté | non connecté | libres |
| PE | `GND` | `GND` | 1 (blanc) ; contact plus long, se connecte en premier |

Sur la page racine, les étiquettes de ces réseaux sont **locales** et rejoignent les feuilles de canal par des pattes de feuille (étiquettes **hiérarchiques** dans les sous-feuilles). Masse sur 3 contacts (1, 10, PE).

**Câbles (Chantier 15, décisions du 15 nov.) :**
- 3 câbles à fabriquer : **VEHICLE** (fiche Ecomate femelle → fiche 7 lames mâle), **TRAILER** (fiche Ecomate mâle → prise 7 lames femelle), **pinces de batterie** (§3.5).
- Câble **SOOW 14/10, Ø ≈ 19,6 mm** (le 22 mm n'entre pas dans la fiche), 10,5 A par brin à 30 °C ; **0,9 m** ; fil de pince au châssis **1 m** après le Y. Les 3 brins de masse sont réunis sur une queue 10 AWG sertie dans la fiche 7 lames.
- ⏳ À trouver : prise 7 lames femelle de bout de câble, fiche 7 lames mâle (Pollak 12-702, CURT 58140), pince au châssis, manchon en Y, bouchons Ecomate (J103 : C016 00U000 001 2 ; J104 : série C016 00V000, modèle à confirmer — non décidé).

### 3.5 Prise de batterie externe et câble des pinces

**P201** (bande arrière du dessus, hors carte) : **Weipu SP21, 2 broches** — prise de panneau **SP2112/P2-1C** (broches mâles, écrou arrière M21 × 1, panneau ≤ 3 mm ; découpe Ø21 à deux méplats, 19,8 mm entre eux), 30 A par contact, IP68 branché, −40 à +85 °C. Capuchon à lanière fourni (sans capuchon obligatoire, décision du 7 nov.). Câblage : P201.1 → F201 → J202 ; P201.2 → J202 (`Batt_Neg`).

**Câble des pinces :** fiche Weipu **SP2110/S2II-1N(U)** (2 contacts dorés à souder, câble 7-12 mm, IP68) ; **SJOOW 12/2** (vérifier Ø ≤ 12 mm et −40 °C ; repli SOOW 14/2) ; contact 1 → pince rouge (+), contact 2 → pince noire (−) ; 2 pinces à mâchoires cuivre ≥ 50 A. Longueur à déterminer.

---

## 4. Architecture générale

Un **interrupteur MODE** (SW501) arme physiquement l'un des deux ports. Il n'y a pas de cerveau central : les blocs communiquent par niveaux de tension et de courant.

```
 Pack 3S (BMS201, F202) ─┐                                        ┌─▶ 6 × VEHICLE (charge RL + shunt + LM2901N + PC817)
 Batt. ext. (P201, F201) ┴▶ SW201 SOURCE ▶ JP201 ▶ U203/Q201 ▶ R208 ┤
                                                    (diode idéale)  ├─▶ V12_PostShunt : U201 (V_Ref 5 V), PS201, R204 (anodes de D201), alarmes
                                                                    └─▶ Q202 (coupure TRAILER) ▶ V12_Rail ▶ SW501 ▶ Trailer_V_Arm ▶ 6 × TRAILER (PTC + IRF4905 + mesure)
   Mode_Coherence ─┐  Detection_De_Masse ─┐  Alimentation (surtension, court-bus) ─┐  Limite_Pack_Int ─▶ Q202
                   └──────────────────────┴──▶ Alarmes_Buzzer ◀────────────────────┘
   Voltmètre : SW101 (10 positions) ─▶ J206 ─▶ module de façade ; courant par le shunt R209
   Jauge : diviseur R205/R203/R206 (Batt_Interne_Pos) ─▶ pont U202 ─▶ J3201.17 ─▶ 3 × LM2901N + TL431 (façade) ─▶ D201
   Façade : J3201 (haut) · J3203 (centre) · J3202 (bas) ─▶ carte de façade (projet Façade)
```

### 4.1 Hiérarchie et pages ✅ VÉRIFIÉ KICAD

| Page | Feuille | Fichier | Contenu |
|---|---|---|---|
| 1 | racine | `TrailerDiagnosticSystem.kicad_sch` | J101-J104, SW101, R101-R110 |
| 2 | Alimentation | `Alimentation.kicad_sch` | source, diode idéale, shunts, coupure TRAILER, alarmes d'alimentation, diviseur de jauge et pont U202, PS201 |
| 3 | Limite_Pack_Int | `Limite_Pack_Int.kicad_sch` | bloc « BATT. EXT. » |
| 4 | Recharge_Pack | `Recharge_Pack.kicad_sch` | recharge du pack (thermostat à froid, DEL COLD) |
| 5 | Mode_Coherence | `Mode_Coherence.kicad_sch` | SW501 (MODE), J501, vérification de cohérence |
| 6-9 | Canal_Tail, Vehicule_Tail, Trailer_Tail, Bloc_Test_Tail | `…_Tail.kicad_sch` | canal TAIL (hiérarchie, lecture VEHICLE, source TRAILER, affichage) |
| 10-13 | …_Brake | `…_Brake.kicad_sch` | canal BRAKE (12 V aux.) |
| 14-17 | …_Left | `…_Left.kicad_sch` | canal LEFT |
| 18-21 | …_Right | `…_Right.kicad_sch` | canal RIGHT |
| 22-25 | …_Backup | `…_Backup.kicad_sch` | canal BACKUP |
| 26-29 | …_Aux | `…_Aux.kicad_sch` | canal AUX (frein électrique) |
| 30 | Detection_De_Masse | `Detection_De_Masse.kicad_sch` | pince au châssis, comparateur à fenêtre |
| 31 | Alarmes_Buzzer | `Alarmes_Buzzer.kicad_sch` | hub d'alarmes, buzzer |
| 32 | Connecteurs_Facade | `Connecteurs_Facade.kicad_sch` | J3201, J3202, J3203 (IDC vers la façade) |
| 33 | Top_Zone (projet Façade, feuille A3) | `Facade/Top_Zone.kicad_sch` | SW101, SW501 pôle B, D201, J3201, J3301-J3303, **bloc jauge** (U3301-U3304, R3301-R3332, C3301-C3304) |
| 34 | Center_Zone (projet Façade) | `Facade/Center_Zone.kicad_sch` | 6 DEL de canal, SW801…SW2801, J3203, J3401-J3406 |
| 35 | Bottom_Zone (projet Façade) | `Facade/Bottom_Zone.kicad_sch` | 8 voyants d'alarme, BZ3101, J3202, R3501-R3505 |

Dans chaque canal, l'ordre des pages est toujours Canal → Vehicule → Trailer → Bloc_Test.

---

## 5. Fonctionnement par mode

### 5.0 Code couleur des DEL de canal

Une DEL RGB par canal (Kingbright WP154A4SEJ3VBDZGW/CA, anode commune sur `V_Ref`) ; chaque couleur est commandée tout-ou-rien par un 2N7000.

| État | Couleur | Signification |
|---|---|---|
| Prêt | **Bleu** | Mode TRAILER, bouton relâché |
| Normal | **Vert** | Courant dans la plage attendue |
| Ouvert | **Violet** (R + B) | Canal actif sans courant |
| Court-circuit | **Rouge** | Priorité d'affichage absolue |

**Même brillance (~250 mcd) pour toutes les couleurs** : rouge 4,5 mA (680 Ω), vert 4,5 mA (470 Ω), bleu 12 mA (150 Ω). Réglage final au banc.

### 5.1 Mode VEHICLE (port passif)

1. Chaque canal est chargé par une **résistance fixe** (12 Ω / 100 W Caddock MP9100, ~1 A, sur les 5 canaux d'éclairage ; 5 Ω / 100 W sur AUX) pour que le véhicule détecte une remorque.
2. Un **shunt + LM2901N** mesure le courant ; le résultat passe par **2 PC817** (isolement, F5) vers le Bloc_Test.
3. La masse du véhicule est vérifiée par la pince au châssis (§6.5).

L'appareil ne fournit **jamais** de tension sur le port VEHICLE.

### 5.2 Mode TRAILER (port actif, boutons à action maintenue)

1. Plusieurs canaux peuvent être actifs en même temps.
2. Chaque canal alimente la remorque par une **PTC** et un **IRF4905** côté haut (pleine tension moins ~1 V d'écrêtage sur les canaux d'éclairage).
3. Deux comparateurs (ouvert, court) pilotent la DEL ; la PTC coupe sur un court.
4. Masse de la remorque vérifiée par la pince (§6.5).

> **Pile interne :** au-delà de ~12 A (test complet d'une remorque à ampoules), le bloc « BATT. EXT. » coupe le côté TRAILER et allume le voyant ambre D301 : passer sur batterie externe. Sur pile, les ampoules éclairent moins (≈ 10 V à 8 A, ≈ 9 V à 12 A) ; c'est normal.

> **Procédure — BRAKE (12 V aux.) en TRAILER :** n'enfoncer le bouton que brièvement. Il alimente la ligne de charge de la batterie de la remorque ; une batterie déchargée tire plusieurs ampères (limités par la PTC F1201). Une remorque sans batterie affiche probablement « ouvert » (violet) : c'est normal.

---

## 6. Alimentation et protections

### 6.1 Étage d'alimentation (page 2, `Alimentation`) ✅ VÉRIFIÉ KICAD

#### 6.1.1 Chaîne de puissance

| Tronçon | Pièces et pattes | Étiquette (R6) |
|---|---|---|
| Batterie externe | P201.1 → F201 (15 A) → J202.1/.3 → J201.2/.6 → SW201.1 | `Batt_Externe_Pos` (locale) |
| Pack interne | BT201-BT203 → BMS201 → BMS201.P+ → F202 (25 A) → J203.1/.3 | `Batt_Interne_Pos` (hiérarchique vers `Limite_Pack_Int` et `Recharge_Pack`) |
| Shunt du pack | `Batt_Interne_Pos` → R207 (0,05 Ω, 30 W) → J201.3/.7 → SW201.3 | `Batt_Interne_Shunt` (hiérarchique) |
| Sélection SOURCE | SW201.2 → J201.1/.5 → JP201.1 ; R212.2 | `V_Source_Choisie` (locale) |
| Cavalier 24 V | JP201.2 → Q201.3 (S) / U203.4 (ANODE) | `V_Source_Protegee` (locale) |
| Diode idéale | U203 (LM74610) + Q201 (IRLZ44N) → Q201.2 (D) / U203.8 (CATHODE) | `V12_Bus_Raw` (locale) |
| Shunt de bus | `V12_Bus_Raw` → R208 (0,03 Ω, 30 W) | — |
| **Rail permanent** | R208.2 → U201, PS201, R204, R101, alarmes | `V12_PostShunt` (hiérarchique, et locale à la racine) |
| **Coupure TRAILER** | Q202 (IRF4905) S = `V12_PostShunt`, D = `V12_Rail` | `V12_Rail` (hiérarchique) |
| MODE | `V12_Rail` → J501.1/.3 → SW501.2 → SW501.3 → J501.2/.4 → F801, F1201, F1601, F2001, F2401, F2801 | `Trailer_V_Arm` (globale) |
| Retour | Négatif des deux sources → R209 (shunt 50 A / 75 mV) → `GND` | `Batt_Neg` (hiérarchique) |

**Commande de Q202 :** grille par R210 (1 kΩ) depuis Q203.3 (D) ; R211 (10 kΩ) et DZ201 (1N5242B) entre grille et source. Q203 (2N7000) est commandé par `Bus_CutOff_Gate` (Q203.2), tiré haut par R213 (100 kΩ) depuis `Court_Bus_N`. Trois choses tirent `Bus_CutOff_Gate` au bas et coupent `V12_Rail` : le défaut de court-circuit du bus (Q205 tire `Court_Bus_N`), la **surtension** (Q207) et le bloc **« BATT. EXT. »** (Q304).

**Une coupure de Q202 garde alimenté** tout ce qui est sur `V12_PostShunt` : affichage, alarmes, jauge, voltmètre.

| Réf. | Pièce | Rôle |
|---|---|---|
| BT201-BT203 | Molicel **INR-18650-P28A** | Pack 3S1P. Charge 0 à 60 °C ; décharge −40 à 60 °C |
| BMS201 | Batteryspace **CU-J881** (PCM-L04S30-566, produit #7758, Li-3S, 34,25 $ US) | 30 A continu en décharge, 20 A en charge, port commun ; équilibrage 84 mA ; surcharge 4,25 V ; décharge profonde 2,50 V (10-30 ms) ; surintensité 120-160 A ; **fonctionnement −40 à +85 °C** ; coupure en décharge à 60 ± 5 °C. Matériel seulement (R1). ⚠ TME annonce le PCM-L04S30-566 en 14,8 V (4S) : **confirmer la version 3S auprès de Batteryspace avant commande** |
| F201 | Littelfuse **0314015.MXP** (15 A) | Céramique 3AB rapide 6,3 × 32 mm, 250 V c.a. / 125 V c.c., −55 à +125 °C. Branche EXT, hors carte, entre P201 et J202 |
| F202 | Littelfuse **0314025.MXP** (25 A) | Idem, 25 A ; coupure 400 A à 125 V c.c., 1000 A à 75 V c.c. Branche INT, hors carte |
| Porte-fusibles (×2) | **Schurter FUS 0031.9163** | De panneau, IP67, cosses **à souder** (12 AWG, fer puissant), 32 A (UL/CSA), −40 à +85 °C ; découpe Ø19,5 / méplat 18,7 ; ≈ 58 mm sous la plaque. Sur la bande arrière, accessibles de l'extérieur |
| R207 | Caddock **MP930-0.050-1%** (0,05 Ω, 30 W, TO-220-2) | Shunt du pack (bloc « BATT. EXT. ») — vissé au dissipateur |
| R208 | Caddock **MP930-0.030-5%** (0,03 Ω, 30 W, TO-220-2) | Shunt de bus (court-circuit) — vissé au dissipateur |
| SW201 | **Cole Hersee 5592** (DPDT ON-OFF-ON, 25 A à 12 V CC) | SOURCE : EXT / OFF / INT. Pôle B : SW201.5 (`Batt_Interne_Pos`) → SW201.6 (`V_Int_Actif`) ; SW201.4 non connecté |
| JP201 | Cavalier, pont de fil 12 AWG (14 A) | Place réservée à la protection 24 V (§6.1.5) |
| U203 / Q201 / C205 | LM74610QDGKRQ1 / IRLZ44N / TDK FG24X7R1H225KRT06 (2,2 µF X7R) | Diode idéale. C205.1 → U203.7, C205.2 → U203.1, **par fils** |
| D202 | Littelfuse **1.5KE20A** (DO-201) | TVS d'entrée, K sur `V12_Bus_Raw` (B12) |
| U201 | onsemi **MC7805BTG** (−40 à +125 °C jonction) | 5 V → `V_Ref` (155-205 mA, ~1,5-1,9 W ; + ≈ 6 mA pour la jauge de façade depuis le Chantier 16) → **vissé au dissipateur avec isolant** |
| PS201 | Traco **TMR 2-1211WIN** (−40 à +90 °C) | Alimentation isolée du module voltmètre (`VM_5V_Iso`, `VM_0V_Iso`) ; C206 / C207 = 10 µF entrée / sortie |
| R209 | Shunt 50 A / 75 mV (fourni avec le module) | Boulonné, hors carte ; R209.1 `Batt_Neg`, R209.4 `GND`, Kelvin R209.2/.3. Avec le module de rechange 100 A : `100A/75mV` (valeur seulement) |
| J201 | Mega-Fit 2×4 (0768290008) | Faisceau de SW201 (12 AWG, 2 contacts en parallèle par fil de puissance) |
| J202 / J203 / J204 | Mega-Fit 2×2 (0768290004) | Batterie externe / pack / shunt R209 (colonnes 1-3 et 2-4 en parallèle) |
| J205 | Micro-Fit 3.0 1×2 **dorée 43650-0216** | Prise Kelvin du shunt (`VM_Shunt_Batt`, `VM_Shunt_Gnd`) |
| J206 | Micro-Fit 3.0 1×5 **dorée 43650-0516** | Module voltmètre (§7.4) |

> ⛔ `VM_5V_Iso` et `VM_0V_Iso` ne doivent **jamais** toucher `GND`. Le négatif du chargeur va sur `Batt_Neg` (P− du BMS), **pas** sur `GND` : le courant de charge ne traverse pas R209.

**Déclassement Mega-Fit (fiche Molex PS-172063, R8) :** 12 AWG → 20 A par contact (8 circuits), 22 A (4 circuits). Pire cas 25 A sur un fil doublé ≈ 12,5 A par contact. **Fils et cosses 12 AWG obligatoires.**

**Câblage du BMS :** B1 de la carte = BMS201.C2 (jonction BT203/BT202), B2 = BMS201.C1 (BT202/BT201), B3 = B+ ; sur cette carte P+ = B+ (le + du pack va directement à F202). Le pack se branche par un **connecteur intermédiaire Mega-Fit 2 × 3 fil-à-fil** (fiche libre 105411-0106 + réceptacle 171692-0106 ; P+ et P− en 12 AWG sur 2 contacts chacun, TH401 sur 2) ; J203 et J402 restent sur la carte (§8).

#### 6.1.2 Alarmes construites dans `Alimentation`

| Fonction | Pièces | Fonctionnement |
|---|---|---|
| **Inversion de polarité** (passive) | D203 (voyant rouge) + R212 (2,2 kΩ) | Si `V_Source_Choisie` est négative, le courant passe de `GND` par D203 (A → K) et R212. Aucune coupure : la diode idéale bloque déjà. Pas de buzzer |
| **Surtension** | U204 (LM2901N), R217 / R218 (100 kΩ / 10 kΩ) → `Surtension_Sense` (U204.5) ; seuil R216 (pot 10 kΩ) sur U204.4 ; hystérésis **R220 = 1 MΩ** (U204.2 ↔ U204.5) ; tirage R221 (4,7 kΩ) | `Surtension_Fault` (U204.2) → Q207 tire `Bus_CutOff_Gate` (coupe le côté TRAILER) → voyant D3101 + buzzer. **Coupe à 15,0 V, relâche à 14,5 V** (simulé : 15,1 / 14,6 V). Protège la remorque (R10) |
| **Court-circuit du bus** | Q204 (2N3906) sur la chute de R208 : E = `V12_Bus_Raw`, base par R214 (4,7 kΩ) ; **C209 = 2,2 µF base-émetteur** (≈ 10 ms) ; Q205 (2N7000), R215 (100 kΩ) ; Q206 ; tirages R219, R222 (4,7 kΩ) | Q205 tire `Court_Bus_N` → coupure de Q202 ; Q206 lève `Court_Bus_Fault` → voyant D3102 + buzzer. **Mémoire** : D204 (`Court_Bus_Fault` → grille de Q205) + C208 (100 nF) ; réarmement par SW201 sur OFF |

> **Revue du 6 nov. (C209) :** sans C209, l'appel des filaments froids et les rebonds de SW201 déclenchaient l'alarme court-bus. Compromis accepté : un court franc est coupé en 7 à 30 ms au lieu de 0,07 ms (énergie dans R208 ~0,5 J, Q202 ~0,4 J, F201 ~18 A²s : tout dans les limites). Limite connue : 6 × 21 W + 10 × 5 W allumés d'un coup (13,7 A) déclenchent encore — au-delà de l'usage prévu.

#### 6.1.3 Bloc « BATT. EXT. » (page 3, `Limite_Pack_Int`) ✅ VÉRIFIÉ KICAD

- **But :** sur pile interne, si le courant dépasse ce que le pack peut fournir, couper le côté TRAILER, mémoriser et allumer le **voyant ambre D301 « EXT BATT REQUIRED »**.
- **Mesure :** Q301 (2N3906) sur la chute de R207 (`Mesure_Courant_Pack` par R305) ; seuil **~12 A** fixé par R301 (1,5 kΩ) et **R304** (pot 1 kΩ en diviseur, pattes 2 et 3 non pontées), réglable jusqu'à ~20 A.
- **Délai** : R302 / R303 (100 kΩ) et C301 (4,7 µF WIMA MKS4) → ~0,3 à 1,2 s selon le courant.
- **Bascule mémorisée** Q302 (2N3904) / Q303 (2N3906), alimentée par `V_Int_Actif` (pôle B de SW201) ; R306, R307, R308, R309.
- **Anti-déclenchement à la mise sous tension (revue du 6 nov.) : C302 (10 nF) base de Q302 → GND, C303 (10 nF) base-émetteur de Q303** (KEMET C315C103K5R5TA, −55 à +125 °C).
- **Sortie** `Batt_Ext_Requise` : **R311 (1,8 kΩ ¼ W)** → `Facade_DEL_Batt_Ext` (anode commune de D301) ; R310 (10 kΩ) → grille de Q304 (R312 100 kΩ au repos) → Q304 tire `Bus_CutOff_Gate`.
- **Réarmement :** SW201 sur OFF ou EXT. En EXT, le bloc est inactif.

| Réglage / courant (simulé) | Résultat |
|---|---|
| R304 au plus sensible, 11,4 A | rien |
| 12,3 A | déclenche en 1,16 s |
| 15,3 A | déclenche en 0,29 s |
| R304 à l'autre bout, 19 A | rien |

#### 6.1.4 Recharge du pack (page 4, `Recharge_Pack`) ✅ VÉRIFIÉ KICAD

**Contrainte :** une cellule Li-ion ne doit pas être chargée sous 0 °C (dépôt de lithium). L'appareil vit au garage.

**Principe :** chargeur 3S externe ; thermostat **TH401 normalement ouvert** (Cantherm **CS701515Y**, se ferme à 15 ± 5 °C en montant, 15 A sous 12 V CC) **en série** dans la ligne + de recharge, en amont d'une diode idéale. Voyant bleu **« COLD »** en parallèle sur le thermostat.

| Réseau | Pattes | Étiquette (R6) |
|---|---|---|
| `Recharge_Pos` | J401.1, J402.1, J402.3, TH401.1, R402.1 | locale |
| `Recharge_Therm` | TH401.2, D401.1 (K), J402.4, J402.6, U401.4 (ANODE), Q401.3 (S), R401.2 | locale |
| `Recharge_DEL_A` | D401.2 (A), J402.5, R402.2 | locale |
| `Batt_Neg` | J401.2, J402.2, R401.1 | hiérarchique |
| `Batt_Interne_Pos` | Q401.2 (D), U401.8 (CATHODE) | hiérarchique |
| (sans nom) | Q401.1 (G), U401.2, U401.6 ; C401 ↔ U401.7 / U401.1 | — |

| Réf. | Pièce | Rôle |
|---|---|---|
| J401 | **Switchcraft L721AU** (27 nov.) — jack 2,1 mm de panneau, **étanche même débranché (IP68)**, fût fileté 5/16-32 NEF de 7,1 mm avec méplat anti-rotation, écrou et rondelle à l'avant, cosses à souder, contacts argentés, 5 A / 24 V CC, **−55 à +85 °C** (dessin Switchcraft rév. A) ; découpe Ø8,00 avec méplat à 7,37 ; serrage 3-4 lb-po | Prise de recharge, bande arrière, **sans capuchon**. **J401.1 = CENTER PIN (+)**, **J401.2 = SLEEVE (−)**, cosse SLEEVE SHUNT non branchée. Remplace l'EN3P2MX (trop grosse pour le fil du chargeur) |
| J402 | Micro-Fit 3.0 1×6 **dorée 43650-0616** | 1 = + chargeur · 2 = − chargeur · 3-4 = TH401 · 5 = D401 (A) · 6 = D401 (K) |
| TH401 | Cantherm CS701515Y | Thermostat de pack (collé au pack) |
| D401 | Kingbright RGB, **puce bleue seule**, support HLMP-0103 | Voyant COLD, au-dessus de J401 |
| R402 | 330 Ω | Série de D401 (≈ 11,9 mA, même brillance que les autres voyants) |
| R401 | **470 Ω 1 W** Vishay PR01000104700JR500 (AEC-Q200, max +155 °C) | Rappel de `Recharge_Therm` vers `Batt_Neg` |
| U401 / Q401 / C401 | LM74610 / IRLZ44N / FG24X7R1H225KRT06 | Diode idéale (bloque l'inversion et le retour du pack vers J401) |
| — | **Chargeur intelligent Power Portable 11,1 V** (AA Portable Power / Batteryspace) : 12,6 V CC, 1,8 A, UL, câble ≈ 1,5 m, **fiche mâle 5,5 × 2,1 × 12 mm** branchée directement dans J401 | Externe. ⏳ Avant commande : confirmer la fin de charge CC/CV (coupure à 12,6 V) et la **fiche à centre positif**. *(Tenergy 01340 écarté le 27 nov. : il se termine par des pinces crocodile.)* |

**Calcul :** pack froid (TH401 ouvert) : D401 ≈ 11,9 mA, `Recharge_Therm` ≈ 5,6 V, sous la tension du pack → U401/Q401 bloquent, **charge nulle**. Pack tiède (TH401 fermé) : D401 éteinte, charge normale ; R401 = 12,6² / 470 ≈ 0,34 W (34 % de 1 W).

#### 6.1.5 Protection 24 V — option réservée (décision de Pat, 6 nov.)

**État actuel :** au-delà de ~19 V, D202 (1.5KE20A) conduit et F201 saute ; D202 probablement à remplacer ; PS201 non garanti. La surtension (§6.1.2) coupe déjà le côté TRAILER à 15 V : la remorque est protégée.

**Réservé :** JP201 sépare `V_Source_Choisie` de `V_Source_Protegee`. **Ébauche à concevoir plus tard :** IRF4905 (S sur `V_Source_Choisie`, D sur `V_Source_Protegee`, vissé au dissipateur avec isolant), 2N3906 (E = entrée, C = grille), zener 1N5245B grille-source, zener 1N5246B (seuil ≈ 17 V), 3 × 10 kΩ ; ≈ 8-10 $ CA. Monter l'option = souder ces pièces et retirer JP201. ⏳ La v31 demandait de réserver la place sur le PCB près de JP201 ; le Chantier 13 n'en garde pas de trace : à vérifier sur la carte routée avant de concevoir l'option (sinon : petite carte fille ou révision de la carte).

#### 6.1.6 Jauge du pack (Chantier 16, 4 déc.) ✅ VÉRIFIÉ KICAD

Le **LM3914N** (obsolète chez TI, aucun remplaçant analogique, 0 à +70 °C seulement) est **remplacé par 3 × LM2901N + TL431AILP sur la carte de façade** (bloc de la feuille Top_Zone, carte agrandie vers l'arrière). **Aucun changement de cuivre sur la carte principale**, aucun nouveau câble.

**Carte principale (valeurs seulement) :**
- `Signal_Jauge` (locale, U202.5) : diviseur **R205 = 47 kΩ** (MFR-25FBF52-47K) / R203 = 10 kΩ / **R206** (pot 1 kΩ) depuis `Batt_Interne_Pos` → **1,7 à 2,3 V** dans la plage utile, ≤ 2,84 V à 15 V (sous la limite d'entrée du LM2901N alimenté en 5 V : Vcc − 1,5 V = 3,5 V). **R206 règle le segment 10 entre 12,13 et 13,11 V.**
- **R201, R202 : non montées (DNP).**
- **U202 = socle DIP-18 vide + pont Aries 18-600-10** (fiche DIP-18 à pattes fourchues, fil soudé **patte 5 → patte 1**, ≈ 6 mm de haut) : `Signal_Jauge` sort par **`Facade_Signal_Jauge`** (globale ; U202.1 ↔ J3201.17, ex-`Facade_Jauge_1`). U202.10-18 → J3201.18-26 (`Facade_Jauge_2` … `_10`, globales) : **non branchées côté façade** (réserve).
- Anodes de D201 : `Facade_VLed_Jauge` (J3201.16) par R204 (68 Ω, 5 W) depuis `V12_PostShunt`, inchangé ; C204 (100 nF).

**Carte de façade (Top_Zone, 40 pièces traversantes) :**

| Pièces | Valeur / pièce | Rôle |
|---|---|---|
| U3304 | TI **TL431AILP** (TO-92, −40 à +85 °C) | Référence **2,495 V** (`Jauge_Ref`, K et REF ensemble, A à `GND`) |
| R3301 | 1 kΩ | Polarisation depuis `V_Ref` (2,3-2,7 mA, TL431 1,3-1,7 mA) |
| R3302 ; R3303-R3311 ; R3312 | 196 Ω ; 9 × 66,5 Ω ; 1,69 kΩ (Yageo MFR-25FBF52, 1 %) | Échelle ≈ 1,0 mA : `Jauge_Ref` → `Jauge_Seuil_10` → … → `Jauge_Seuil_1` → `GND` |
| U3301 A-D, U3302 A-D, U3303 A-B | 3 × TI **LM2901N** sur socles DIP-14 (R7), Vcc = `V_Ref` | Segments 1 à 10 : entrée − = `Facade_Signal_Jauge`, entrée + = `Jauge_Seuil_k` ; U3303 C, D libres (+ à `GND`, − à `Jauge_Ref`) |
| R3313-R3322 | 1 MΩ | Hystérésis, sortie k → entrée + |
| R3323-R3332 | 1 kΩ | Série, sortie k → `Facade_Jauge_k` (locale) → cathode D201.(10 + k) ; collecteur ouvert tiré par `Facade_VLed_Jauge` (permis jusqu'à 36 V) |
| C3301 ; C3302-C3304 | 2,2 µF (TDK FG24X7R1H225KRT06) ; 100 nF (SR205C104KAR) | Filtre de `Facade_Signal_Jauge` ; découplage des LM2901N |
| D201 | OptoSupply **OSX10201-GYR1** (5 verts, 3 jaunes, 2 rouges ; −30 à +70 °C) | Bargraph, vertical, vert en haut, derrière la fenêtre du voltmètre |

> TL431 (LP) : fiche TI = 1 K, 2 A, 3 REF ; symbole du projet = 1 REF, 3 K. K et REF vont tous deux sur `Jauge_Ref` : l'inversion 1 ↔ 3 ne change rien.

**Résultats (calcul nodal, R206 au milieu) :**
- Seuils : segment k ≈ **9,3 + 0,36 (k − 1) V** (9,32 → 12,58 V) ; effet de `V12_PostShunt` (9-14,4 V) : ≤ 0,1 V sur le segment 1, ≤ 0,01 V sur le segment 10.
- Hystérésis : 5 à 50 mV de pack, plus forte en bas de l'échelle.
- Courant par segment : 4,0-6,2 mA à 9 V, 5,7-9,0 mA à 12 V, 7,2-11,3 mA à 14,4 V (OSX10201 : 25 mA max ; LM2901N : ≥ 6 mA garanti).
- Consommation à l'arrêt du diviseur (57,5 kΩ) : **≈ 0,22 mA** au lieu de 0,44 mA (point 16).

**Limites assumées :** pont un peu artisanal (la version propre serait de retoucher le cuivre du principal) ; signal analogique continu dans le câble plat (filtré par C3301 ; chute de masse < 1 mV pour un pas de ≈ 66 mV). ⏳ Au banc : scintillement aux seuils, luminosité.

**Étiquettes de la feuille `Alimentation` :**
- **locales** : `Batt_Externe_Pos`, `V_Source_Choisie`, `V_Source_Protegee`, `V12_Bus_Raw`, `Court_Bus_N`, `Surtension_Sense`, `Signal_Jauge`, `VM_Shunt_Batt`, `VM_Shunt_Gnd`, `VM_5V_Iso`, `VM_0V_Iso` ;
- **hiérarchiques** : `Batt_Interne_Pos`, `Batt_Interne_Shunt`, `Batt_Neg`, `V_Int_Actif`, `Bus_CutOff_Gate`, `V12_PostShunt`, `V12_Rail`, `Court_Bus_Fault`, `Surtension_Fault` ;
- **globales** : `V_Ref`, `GND`, `Facade_DEL_Inversion`, `Facade_VLed_Jauge`, `Facade_Signal_Jauge`, `Facade_Jauge_2` … `Facade_Jauge_10` (réserve), `Facade_VM_Mesure`.

> **PWR_FLAG sur `GND` près de R209 — ne pas supprimer.**

### 6.2 Protection par canal

1. **Isolement de direction** par le câblage ; côté VEHICLE, diviseur + **2 PC817** par canal.
2. **PTC** (TRAILER) : **MF-R800** (TAIL, F801), **MF-R700** (LEFT, RIGHT, BACKUP), **MF-R300** (BRAKE), **MF-R160** (AUX).
3. **TVS P6KE39A** par canal, cathode sur `Trailer_Fil_x`.
4. **Shunt + LM2901N** par canal.
5. **Aucune injection possible vers le véhicule** : MOSFET de charge IRLZ44N **côté bas**, grille sur `Injection_Fault` (locale) ; l'ancienne alarme d'injection a été retirée (B6).

### 6.3 Interrupteur MODE (page 5) ✅ VÉRIFIÉ KICAD

**SW501 = Cole Hersee 5592**, DPDT **ON-OFF-ON** : TRAILER / OFF / VEHICLE. La position centrale garantit la coupure avant l'établissement.
- **Pôle A (puissance)** : SW501.2 (`V12_Rail`) ↔ SW501.3 (`Trailer_V_Arm`), par le faisceau J501 (Mega-Fit 2×2 : 1+3 = `V12_Rail`, 2+4 = `Trailer_V_Arm`). SW501.1 non connecté.
- **Pôle B (signal)** : SW501.4 = `GND`, SW501.5 = `Mode_Trailer`, SW501.6 = `V_Ref` (par J3201 et J3301 de la façade). R506 (10 kΩ) tire `Mode_Trailer` au bas : la position OFF a le même état logique que VEHICLE.
- **Inverseur** Q502 (2N7000) : grille = `Mode_Trailer`, drain = `Mode_Vehic` (R505, 10 kΩ, vers `V_Ref`). `Mode_Trailer` et `Mode_Vehic` sont **globales**.

> **Réserve gratuite (contacts argent du pôle B) :** si un contact incertain apparaît à l'usage, remplacer **R506 (10 kΩ) par 2,2 kΩ** (même empreinte, ~2,3 mA au lieu de ~1 mA, meilleur nettoyage du contact). Aucun changement maintenant.

### 6.4 Vérification de cohérence (page 5) ✅ VÉRIFIÉ KICAD

**But :** voyant D3103 + buzzer si MODE = VEHICLE avec un câble dans le port TRAILER, ou MODE = TRAILER avec un câble dans le port VEHICLE. Une erreur de MODE n'endommage rien (ports mâle / femelle distincts).

**Principe :** chaque câble relie le contact 8 (détection) à la masse dans sa fiche. Sans câble, `Vehic_Detect` et `Trailer_Detect` sont tirées à `V_Ref` (R509, R502 ; 10 kΩ).

| Branche | Pièces | Alarme si |
|---|---|---|
| TRAILER | Q501 (2N3904, base par R503 depuis `Trailer_Detect`) tient `Trailer_Incoh` au bas ; R501 (4,7 kΩ) tire `Trailer_Incoh` vers `V_Ref` ; D501 (K sur `Mode_Vehic`) la tient au bas en mode TRAILER ; D502 → `Alerte_Incoherence` | Câble au port TRAILER (Q501 bloqué) **et** MODE = VEHICLE ou OFF |
| VEHICLE | Q503 (2N3904, base par R508 depuis `Vehic_Detect`) tient le nœud au bas ; R507 (4,7 kΩ) l'alimente depuis `Mode_Trailer` ; D503 → `Alerte_Incoherence` | Câble au port VEHICLE (Q503 bloqué) **et** MODE = TRAILER |

`Alerte_Incoherence` (hiérarchique) : D502.1 (K), D503.1 (K), R504 (100 kΩ vers `GND`). Simulé : alarme dans les deux sens.

### 6.5 Mesure de masse (page 30, `Detection_De_Masse`) ✅ VÉRIFIÉ KICAD

- Une **pince au châssis** (fil en Y de chaque câble de test) arrive sur `Vehic_Pince` (J101.9) ou `Trailer_Pince` (J102.9).
- On mesure la chute **pince ↔ `GND`** : positive en TRAILER (mauvaise masse de remorque), négative en VEHICLE (mauvaise masse du véhicule). Le signal est décalé autour de ~2,5 V, puis comparé à une **fenêtre** symétrique.
- **Seuil visé : 0,5 V** (R3001 ≈ 3,2 kΩ), réglable jusqu'à ~1,5 V ; simulé à 1 V. Pince non branchée : 0 V (rappels 10 kΩ), pas d'alarme.

| Réseau | Pattes |
|---|---|
| `Vehic_Pince` (hiér.) | R3002.1, R3003.1 |
| `Trailer_Pince` (hiér.) | R3004.1, R3005.1 |
| `Masse_Sense` (locale) | R3003.2, R3005.2, R3006.2, R3007.1, C3001.1, U3001.4 (−), U3001.7 (+) |
| `Seuil_Haut` (locale) | R3008.2, R3001.2, R3001.3, U3001.5 (+) |
| `Seuil_Bas` (locale) | R3001.1, R3009.1, U3001.6 (−), U3001.9 (+) |
| `Fenetre_Ok` (locale) | U3001.1, U3001.2, R3010.2, U3001.8 (−) |
| `Masse_Fault` (hiér.) | U3001.14, R3011.2 — **haut = défaut** |
| non connecté | U3001.13 |

| Réf. | Valeur | Rôle |
|---|---|---|
| R3002, R3004 | 10 kΩ | Rappel d'entrée |
| R3003, R3005 | 330 kΩ | Série d'entrée |
| R3006 / R3007 | 62 kΩ (1 %) / 100 kΩ | Décalage (gain ≈ 0,094) |
| C3001 | 100 nF X7R | Filtre |
| R3008, R3009 | 82 kΩ | Chaîne des seuils |
| R3001 | Bourns 3296W 10 kΩ (rhéostat, 2 + 3 pontées) | Largeur de la fenêtre |
| R3010, R3011 | 10 kΩ | Tirages `Fenetre_Ok` / `Masse_Fault` |
| U3001 | LM2901N | 4/5/2 seuil haut ; 6/7/1 seuil bas ; 8/9/14 inverseur ; 10/11/13 inutilisée |

### 6.6 Hub d'alarmes (page 31, `Alarmes_Buzzer`) ✅ VÉRIFIÉ KICAD

Toutes les entrées sont **actives hautes** (grilles de 2N7000).

| Alarme | Entrée (hiérarchique) | Commande | Voyant (sur la façade) | Buzzer | Coupure |
|---|---|---|---|---|---|
| Surtension | `Surtension_Fault` | Q3101 → R3101 (680 Ω) | D3101 rouge | ✅ (D3106) | Côté TRAILER (Q207) |
| Court-circuit du bus | `Court_Bus_Fault` | Q3102 → R3102 | D3102 rouge | ✅ (D3107) | Côté TRAILER, **mémorisé** jusqu'à SW201 = OFF |
| Incohérence de mode | `Alerte_Incoherence` | Q3103 → R3103 | D3103 rouge | ✅ (D3108) | Aucune |
| Masse dégradée | `Masse_Fault` | Q3104 → R3104 | D3104 rouge | ✅ (D3105) | Aucune |
| Inversion de polarité | — (passive, §6.1.2) | — | D203 rouge | ❌ | Bloquée par la diode idéale |
| Pile interne trop sollicitée | — (`Limite_Pack_Int`) | Q303 → R311 | D301 ambre | ❌ | Côté TRAILER, mémorisé |
| Surchauffe charge 12 V aux. (BRAKE) | — (`Vehicule_Brake`) | Q1102 → R1111 | D1101 ambre | ❌ | Bloque Q1101 (Q1103) |
| Surchauffe charge frein élect. (AUX) | — (`Vehicule_Aux`) | Q2702 → R2715 | D2701 ambre | ❌ | Bloque Q2701 (Q2703) |
| Pack faible | — | U3301 (façade, §6.1.6) | Segments rouges de D201 | ❌ | Aucune |

- **Porte OU du buzzer :** D3105-D3108 (1N4148) → `Alarme_Actif` (locale), rappel **R3105 = 470 kΩ** (B1) → grille de Q3105 ; Q3105 tire `Facade_Buzzer` (BZ3101.2) au bas. BZ3101.1 = `V_Ref`.
- **BZ3101** : Same Sky **CMI-1295IC-0585T** (actif 5 V, 30 mA, 85 dB, Ø12 × 9,5 mm, −40 à +85 °C), sur la carte de façade.
- Voyants rouges : puce rouge seule (patte 1 = R), G et B non connectées ; anode commune = `V_Ref`.

---

## 7. Interface utilisateur et canaux

### 7.0 Façade (planche I, positions mises à jour le 29 nov.)

**Plaque de façade : aluminium 2,0 mm** (5052 ou 6061 ; Pat, 14 nov.), 12 vis M3 à tête bombée (+ 2 vis des entretoises H8 / H9 de la carte de façade, Chantier 16). Elle porte deux zones : la **planche I** (devant, côté usager) et la **bande arrière** (prises et fusibles, §8).

**Planche I** (290 × 175 mm ; repère : coin haut-gauche, y vers le bas ; positions après les déplacements Fusion du 29 nov.) :
- **Haut** (4 centres alignés à y 31,8) : SW201 SOURCE (31,4) et SW501 MODE (69,4), leviers à capuchon caoutchouc ; **fenêtre** du module voltmètre/ampèremètre + bargraph D201 vertical (71 × 34 mm, centre 145,9) ; sélecteur SW101 (238,4), cadran VEHICLE (arc bleu) / TRAILER (arc orange).
- **Centre « TESTS »** : 6 canaux à x 32,5 / 77,5 / 122,5 / 167,5 / 212,5 / 257,5 — DEL RGB (y 89) au-dessus du bouton (y 108) ; « 12V AUX » sous BRAKE, « FREIN ÉLECT. » sous AUX.
- **Bas « ALARMES »** (y 149,5) : rouges GROUND (D3104), REVERSE POLARITY (D203), INCOHÉRENCE (D3103), SHORT CIRCUIT (D3102), OVER VOLTAGE (D3101) ; ambre OVERHEAT 12V AUX (D1101), OVERHEAT FREIN ÉL. (D2701), EXT BATT REQUIRED (D301) ; buzzer BZ3101 (x 255).
- **Sérigraphie de la plaque :** 3 traits 0,5 mm de X −135 à 135 (Fusion) — séparation bande / voltmètre à **Y 49** (descendu de Y 52 le 4 déc. : les têtes des vis H8 / H9 le couvraient), « TESTS » (Y ≈ −32,8) et « ALARMES » (Y ≈ −98,1).
- Détail des déplacements et conversions planche I ↔ Fusion ↔ KiCad : `Facade_Modifs_A_Reporter_KiCad.md`.

**Voyants :** la **même DEL RGB 5 mm** Kingbright WP154A4SEJ3VBDZGW/CA (anode commune, lentille blanche diffusante) pour les 14 voyants et D401 ; brochage (fiche DSAN1168) **1 = R, 2 = anode, 3 = B, 4 = G** ; symbole `Device:LED_RABG` ; ambre = puces rouge + verte, **une résistance par puce** ; empreinte `LED_THT:LED_D5.0mm-4_RGB_Staggered_Pins`. **Support : Broadcom HLMP-0103** (9 nov.) — clip noir, DEL poussée par l'arrière (DEL soudées sur la carte de façade), trou Ø6,45-6,63 mm, panneau 1,52-2,67 mm (la plaque de 2 mm convient sans lamage) ; 15 + 2 de rechange. Petit filet de **silicone RTV à cuisson neutre** (§8) autour de la collerette, côté intérieur, sans toucher la DEL.

**Boutons SW801, SW1201, SW1601, SW2001, SW2401, SW2801 : EAO 82-4153.2000** — Ø16, **inox** affleurant, action maintenue, inverseur à rupture brusque, **contacts dorés**, IP65/IP67, −30 à +70 °C ; trou Ø16, filet M16 × 1, 33,5 mm derrière la plaque. Patte 2 (commun) → `Facade_Btn_x` ; patte 1 (enfoncé) → `V_Ref` ; patte 3 (relâché) → `GND`. Pas de résistance de mouillage (décision de Pat).

### 7.1 Étiquettes des canaux

| Canal | Lame 7 broches | Fil VEHICLE | Fil TRAILER | Bouton | DEL R / G / B |
|---|---|---|---|---|---|
| TAIL (position) | 3 (brun) | `Vehic_Fil_Tail` | `Trailer_Fil_Tail` | `Facade_Btn_Tail` | `Facade_Tail_R` / `_G` / `_B` |
| BRAKE (12 V aux.) | 4 (noir) | `Vehic_Fil_Brake` | `Trailer_Fil_Brake` | `Facade_Btn_Brake` | `Facade_Brake_R` / … |
| LEFT | 5 (jaune) | `Vehic_Fil_Left` | `Trailer_Fil_Left` | `Facade_Btn_Left` | `Facade_Left_R` / … |
| RIGHT | 6 (vert) | `Vehic_Fil_Right` | `Trailer_Fil_Right` | `Facade_Btn_Right` | `Facade_Right_R` / … |
| BACKUP | 7 (violet) | `Vehic_Fil_Backup` | `Trailer_Fil_Backup` | `Facade_Btn_Backup` | `Facade_Backup_R` / … |
| AUX (frein élect.) | 2 (bleu) | `Vehic_Fil_Aux` | `Trailer_Fil_Aux` | `Facade_Btn_Aux` | `Facade_Aux_R` / … |

**Règles de nommage :** côté en premier (`Vehic_` / `Trailer_`) ; signaux vers la façade en `Facade_*` (globales) ; `Mode_Trailer` / `Mode_Vehic` gardent `Mode_` en tête. **Les étiquettes locales des feuilles de canal n'ont pas de suffixe de canal** (la feuille le donne : `Injection_Fault`, `Court_Sense`, `I_Present`, `Ouvert_Ou_Bleu`…) ; les hiérarchiques et globales le gardent (`Vehic_Ouvert_Tail`, `Trailer_Court_Tail`…). Globales du projet : `GND`, `V_Ref`, `Mode_Trailer`, `Mode_Vehic`, `Trailer_V_Arm` et tous les `Facade_*`.

Les signaux de bouton (`Facade_Btn_x`) et `Facade_VM_Mesure` **ne passent pas par la hiérarchie** : étiquettes globales seulement (un seul nom par réseau).

### 7.2 Canal TAIL — modèle des canaux d'éclairage ✅ VÉRIFIÉ KICAD

**Structure :** VEHICLE (lecture, page 7), TRAILER (source, page 8), Bloc_Test (affichage, page 9). 5 comparateurs par canal, donc 2 LM2901N.

#### 7.2.1 Signaux (TAIL)

| Signal | Type | Rôle |
|---|---|---|
| `Vehic_Fil_Tail`, `Trailer_Fil_Tail` | Hiérarchique | Vers les prises |
| `Vehic_Ouvert_Tail`, `Vehic_Court_Tail` | Hiérarchique | VEHICLE → Bloc_Test (sorties des PC817) |
| `Trailer_Ouvert_Tail`, `Trailer_Court_Tail` | Hiérarchique | TRAILER → Bloc_Test |
| `Facade_Btn_Tail`, `Facade_Tail_R` / `_G` / `_B` | Globale | Bouton et DEL (façade) |
| `Injection_Fault`, `Injection_Drain`, `Vehic_Shunt_Haut`, `Seuil_Injection`, `Seuil_Ouvert`, `Seuil_Court` | Locale (Vehicule_Tail) | Nœuds VEHICLE |
| `I_Present`, `Court_Sense` | Locale (Trailer_Tail) | Mesures TRAILER |
| `Vehic_Ouvert_Actif`, `Vehic_Court_Actif`, `Trailer_Ouvert_Actif`, `Trailer_Court_Actif`, `Ouvert`, `Court`, `Bleu`, `Ouvert_Ou_Bleu`, `Not_Btn`, `Fault_Actif`, `Vert_Enable` | Locale (Bloc_Test_Tail) | Portes logiques |

#### 7.2.2 VEHICLE (TAIL)

**Puissance :** `Vehic_Fil_Tail` → R701 (12 Ω, Caddock MP9100-12.0-1 %, vissée sur la paroi du dissipateur, reliée au bornier Phoenix par fil 200 °C) → `Injection_Drain` → Q701 (IRLZ44N) D → S → `Vehic_Shunt_Haut` → R702 (0,2 Ω / 5 W, Yageo SQP500JB-0R2) → `GND`. Grille de Q701 = `Injection_Fault`.

**Mesure :** U701 (LM2901N).
- Injection : R708 / R709 (100 kΩ / 10 kΩ) sur `Vehic_Fil_Tail` → U701.5 (+) ; seuil R710 sur U701.4 (−) ; sortie U701.2 = `Injection_Fault` (tirage R703, 4,7 kΩ). La sortie monte quand le véhicule alimente la ligne, ce qui enclenche la charge.
- Ouvert : `Vehic_Shunt_Haut` → U701.6 ; seuil R711 (U701.7) ; sortie U701.1 → OC702.2 (cathode) ; tirage R704.
- Court : `Vehic_Shunt_Haut` → U701.11 ; seuil R712 (U701.10) ; sortie U701.13 → OC701.2 ; tirage R705.
- OC701 / OC702 (PC817) : anodes par R706 / R707 (1 kΩ) ; collecteurs (patte 4) → `Vehic_Court_Tail` / `Vehic_Ouvert_Tail`.

#### 7.2.3 TRAILER (TAIL)

**Puissance :** `Trailer_V_Arm` → F801 (MF-R800) → Q802 (IRF4905, S → D) → R809 (12 Ω / 2 W, Vishay PR02) ∥ D801 (MUR1520G) → `Trailer_Fil_Tail`. D802 (P6KE39A) sur `Trailer_Fil_Tail`.

**Commande :** `Facade_Btn_Tail` → Q801 (2N7000) G ; Q801 D → R802 (1 kΩ) → grille de Q802. R803 (10 kΩ) et DZ801 (1N5242B, K côté source) entre grille et source. R801 (10 kΩ) tire `Facade_Btn_Tail` au bas.

**Mesure :**
- **Ouvert, par le courant :** Q803 (2N3906) mesure la chute dans R809 ; base par R806 (1 kΩ) vers `Trailer_Fil_Tail`. Dès ~50 mA, Q803 conduit : collecteur → R807 (10 kΩ) → `I_Present` → R804 (2,7 kΩ) → `GND` (≈ 1,9 à 2,9 V). D801 écrête la chute à ~0,8-1 V à fort courant.
- **Court, par la tension :** `Trailer_Fil_Tail` → R808 (39 kΩ) → `Court_Sense` → R805 (10 kΩ) → `GND` (÷ 4,9).
- **Comparateurs :** U801.6 ← `I_Present`, U801.7 ← R810 ≈ 1,0 V ; U801.10 ← `Court_Sense`, U801.11 ← R811 ≈ 0,6 V. Sorties U801.1 (`Trailer_Ouvert_Tail`) et U801.13 (`Trailer_Court_Tail`), tirages R812 / R813. Toutes les entrées restent sous 3 V.

> Coûts acceptés : ~1 V de chute vers la remorque ; jusqu'à ~5 W dans D801 à 5 A → **vissée au dissipateur, avec isolant** (languette = cathode). ⏳ Au banc : avec une ampoule DEL (~100 mA), `I_Present` doit rester > 1,5 V (repli : 2 diodes en série).

#### 7.2.4 Bloc_Test (logique d'affichage)

Portes à diodes 1N4148 (ET : nœud tiré haut, cathode côté entrée ; OU : nœud tiré bas, anode côté entrée), 6 × 2N7000, rappels de niveau 1 = **100 kΩ**, niveau 2 = **470 kΩ** (B1). Pour TAIL :
- étage 1 : `Vehic_Ouvert_Actif`, `Vehic_Court_Actif`, `Trailer_Ouvert_Actif`, `Trailer_Court_Actif` (ET avec `Mode_Vehic` / `Mode_Trailer` et le bouton) → `Ouvert`, `Court` ; `Bleu` = TRAILER **et** bouton relâché (`Not_Btn` par Q903) ;
- **rouge** : Q906, grille = OU de `Court` et `Ouvert` (D921, D922) → R914 (680 Ω) → `Facade_Tail_R` ;
- **bleu** : Q901, grille = `Ouvert_Ou_Bleu` (OU de `Ouvert` et `Bleu`, D917, D918), forcée au bas par Q902 sur `Court` (priorité du rouge) → R910 (150 Ω) → `Facade_Tail_B` ;
- **vert** : Q904, grille = `Vert_Enable` (rappel R915 vers `V_Ref`), forcée au bas par Q905 sur `Fault_Actif` → R912 (470 Ω) → `Facade_Tail_G` ;
- violet (ouvert) = rouge + bleu ; DEL D924 sur la carte de façade.
- **D914** (K → `Facade_Btn_Tail`, A → `Trailer_Court_Actif`) : bloque l'affichage « court » bouton relâché (`Trailer_Fil_Tail` est alors à 0 V).

Corrections du Chantier 9 appliquées sur les 6 Bloc_Test (B1-B5) ; simulé : bon / ouvert (violet) / court (rouge) en TRAILER, inactif (violet) / actif (vert) en VEHICLE.

### 7.3 Correspondance des références par canal ✅ VÉRIFIÉ KICAD

| Rôle | TAIL | BRAKE | LEFT | RIGHT | BACKUP | AUX |
|---|---|---|---|---|---|---|
| RL (charge VEHICLE) | R701 | R1102 | R1501 | R1901 | R2302 | R2709 |
| Shunt VEHICLE | R702 | R1101 | R1502 | R1902 | R2301 | R2701 |
| LM2901N VEHICLE | U701 | U1101 | U1501 | U1901 | U2301 | U2701 |
| MOSFET injection IRLZ44N (côté bas) | Q701 | Q1101 | Q1501 | Q1901 | Q2301 | Q2701 |
| Optocoupleurs (ouvert / court) | OC702/OC701 | OC1102/OC1101 | OC1502/OC1501 | OC1902/OC1901 | OC2301/OC2302 | OC2701/OC2702 |
| LM2901N TRAILER | U801 | U1201 | U1601 | U2001 | U2401 | U2801 |
| MOSFET sortie TRAILER IRF4905 | Q802 | Q1202 | Q1602 | Q2002 | Q2402 | Q2802 |
| Commande de grille 2N7000 | Q801 | Q1201 | Q1601 | Q2001 | Q2401 | Q2801 |
| Grille 1 kΩ / G-S 10 kΩ | R802/R803 | R1202/R1203 | R1602/R1603 | R2002/R2003 | R2402/R2403 | R2802/R2803 |
| Zener G-S 1N5242B | DZ801 | DZ1201 | DZ1601 | DZ2001 | DZ2401 | DZ2801 |
| Shunt / charge TRAILER | R809 | R1209 | R1609 | R2009 | R2409 | R2804 |
| Diode d'écrêtage MUR1520G | D801 | D1201 | D1601 | D2001 | D2401 | — |
| Capteur PNP 2N3906 | Q803 | Q1203 | Q1603 | Q2003 | Q2403 | — |
| Base / collecteur / masse | R806/R807/R804 | R1206/R1207/R1204 | R1606/R1607/R1604 | R2006/R2007/R2004 | R2406/R2407/R2404 | — |
| Diviseur 39 k / 10 k | R808/R805 | R1208/R1205 | R1608/R1605 | R2008/R2005 | R2408/R2405 | R2805/R2806 |
| TVS P6KE39A | D802 | D1202 | D1602 | D2002 | D2402 | D2801 |
| Polyfuse | F801 | F1201 | F1601 | F2001 | F2401 | F2801 |
| Bouton (EAO 82-4153.2000) | SW801 | SW1201 | SW1601 | SW2001 | SW2401 | SW2801 |
| Diode Bloc_Test (court × bouton) | D914 | D1318 | D1716 | D2116 | D2516 | D2916 |
| DEL RGB (Kingbright, sur la carte de façade) | D924 | D1324 | D1724 | D2124 | D2524 | D2924 |
| Résistances R 680 Ω / G 470 Ω / B 150 Ω | R914/R912/R910 | R1314/R1313/R1310 | R1712/R1713/R1714 | R2113/R2114/R2115 | R2513/R2514/R2515 | R2913/R2914/R2915 |

Valeurs communes aux 5 canaux d'éclairage : RL = 12 Ω / 100 W (Caddock MP9100-12.0-1 %) ; shunt VEHICLE = 0,2 Ω / 5 W (Yageo SQP500JB-0R2) ; shunt TRAILER = **12 Ω / 2 W** (Vishay PR02000201209JR500). AUX : §7.5. Correspondance complète références ↔ emplacements sur les cartes : `Correspondance_References_PCB.xlsx` / `Correspondance_References_Facade.xlsx`.

**Protection thermique BRAKE** (page 11) : TH1101 (Cantherm **CS709525Y**, 95 °C, NC, contre le dissipateur) et R1107 (100 kΩ) forment `Surchauffe` ; Q1103 tire `Injection_Fault` au bas (bloque Q1101) ; Q1102 tire `Facade_DEL_Surchauffe_Brake` par R1111 (100 Ω) → voyant ambre D1101.

### 7.4 Voltmètre / ampèremètre de façade ✅ VÉRIFIÉ KICAD

**Module de référence (Pat, 14 nov.) : DROK B019R8JZ2O** (Chantier 3) — 4 chiffres, 0-100 V dès 0 V, 50 A, résolution 0,01 A, courant ±, **alimentation séparée isolée** (PS201), shunt 50 A / 75 mV inclus (R209), entrée 400 kΩ ; découpe 45,5 × 26 mm, corps 48 × 29 × 20 mm. Plus offert sur Amazon : Pat cherchera un équivalent 50 A à l'achat. **Rechange si aucun 50 A :** DROK 0-100 V / 0-100 A (alimentation 3,8-30 V isolée, shunt 100 A / 75 mV) → R209 = `100A/75mV` (valeur seulement), signal des petits courants divisé par 2. **Acheter 2 modules** (1 de rechange). Monté **derrière la fenêtre** de la plaque (décalque `Decalque_Fenetre_Voltmetre.png`). Aucun module de marque ne descend sous −10 °C : lenteur ou imprécision au froid acceptées (R3).

**SW101 = Lorlin CKS1503** (1 pôle, 12 positions, non court-circuitant, contacts dorés, IP66/67, −30 à +85 °C ; corps Ø27,5, 21,1 mm derrière la face ; bouton moleté, axe 6 mm), cadran **regroupé VEHICLE / TRAILER**. Chaque entrée passe par **1 kΩ ½ W** (R101-R110, Yageo MFR-50FTE52-1K, DIN0309 ; protection F5 ; 12,6 mA max en défaut, ~0,16 W).

| Pos. | Cadran | Résistance | Source | Étiquette (globale, vers J3201) |
|---|---|---|---|---|
| 1 | BATT | R101 | `V12_PostShunt` (lit la batterie même côté TRAILER coupé) | `Facade_VM_Sel_Batt` |
| 2 | TAIL | R102 | `Vehic_Fil_Tail` | `Facade_VM_Sel_Vehic_Tail` |
| 3 | BRAKE | R103 | `Vehic_Fil_Brake` (12 V aux. du véhicule) | `Facade_VM_Sel_Vehic_Brake` |
| 4 | LEFT | R108 | `Vehic_Fil_Left` | `Facade_VM_Sel_Vehic_Left` |
| 5 | RIGHT | R109 | `Vehic_Fil_Right` | `Facade_VM_Sel_Vehic_Right` |
| 6 | BACKUP | R110 | `Vehic_Fil_Backup` | `Facade_VM_Sel_Vehic_Backup` |
| 7 | AUX VEH | R104 | `Vehic_Fil_Aux` | `Facade_VM_Sel_Vehic_Aux` |
| 8 | GND VEH | R105 | `Vehic_Pince` (chute de masse du véhicule) | `Facade_VM_Sel_Vehic_Pince` |
| 9 | AUX TRL | R106 | `Trailer_Fil_Aux` (tension sur les aimants, §7.5.4) | `Facade_VM_Sel_Trailer_Aux` |
| 10 | GND TRL | R107 | `Trailer_Pince` (chute de masse de la remorque) | `Facade_VM_Sel_Trailer_Pince` |
| 11-12 | — | — | non connecté | — |
| 13 | commun | — | → J206.3 | `Facade_VM_Mesure` |

**J206 (module) :** 1 `VM_5V_Iso` · 2 `VM_0V_Iso` · 3 `Facade_VM_Mesure` · 4 `VM_Shunt_Batt` · 5 `VM_Shunt_Gnd`. Couleurs des fils et côté du shunt du commun à confirmer **à la réception du module** ; vérifier aussi l'**affichage d'une tension négative** (pince en VEHICLE).

**Règles de lecture :**
- 0 V en position 3 (BRAKE), contact mis, sur une prise 7 broches = défaut entre la batterie du véhicule et la prise (un 0 V seul n'est pas un défaut : 4/5 broches ou relais de charge).
- Courant d'un canal = lecture bouton enfoncé − lecture de base I₀ sans bouton (I₀ ≈ 0,1-0,3 A).
- En mode VEHICLE, l'affichage du courant n'a pas de sens.

### 7.5 Canal AUX — frein électrique ✅ VÉRIFIÉ KICAD

#### 7.5.1 Principes

- **VEHICLE :** le contrôleur de freins doit voir une remorque « connectée ». On lui présente **5 Ω** (4,7 Ω jusqu'au 4 déc.), dans la fenêtre « connecté » de tous les contrôleurs documentés (§7.5.5). Charge protégée en température ; impulsions PWM lissées par un étireur.
- **TRAILER :** on **ne simule pas un freinage** : on mesure la **résistance des électroaimants à ~1 A** (ouvert / normal / court sur la DEL, valeur en ohms par le voltmètre). Le 3 essieux est testable ; l'usure mécanique reste hors de portée.

#### 7.5.2 `Vehicule_Aux` (page 27)

**Puissance :** `Vehic_Fil_Aux` → R2709 (5 Ω / 100 W, Caddock MP9100-5.00-1 %, vissée sur la paroi du dissipateur ; ≈ 2,9 A et 41,5 W à 14,4 V) → Q2701 (IRLZ44N, côté bas) → R2701 (0,05 Ω / 5 W, Ohmite 15FR050E) → `GND`. Grille de Q2701 = `Injection_Fault` ; injection par R2702 / R2704 (100 kΩ / 10 kΩ) et R2712 ; tirage R2706.

**Protection thermique :** TH2701 (CS709525Y, contre le dissipateur) + R2716 (100 kΩ) ; Q2703 tire `Injection_Fault` au bas (bloque Q2701) ; Q2702 tire `Facade_DEL_Surchauffe_Aux` par R2715 (100 Ω) → voyant ambre D2701.

**Étireur d'impulsions :** sortie « ouvert » U2701.1 → `Etire` : R2707 (330 kΩ, vers `V_Ref`) et C2701 (4,7 µF / 63 V, WIMA MKS4) → U2701.9 ; R2703 / R2705 (10 kΩ / 10 kΩ) fixent 2,5 V sur U2701.8 ; U2701.14 → `Opto_Ouvert` (OC2701.2). Maintien ≈ 0,69 × 330 kΩ × 4,7 µF ≈ **1,07 s** : couvre tout PWM ≥ 2 Hz et les impulsions de détection (Ram : 1 ms, 3×/s). Effet connu : le voyant AUX reste vert ~1,5 s après la mise sous tension en VEHICLE.

**Court :** U2701.13 → OC2702.2 ; tirage R2708 ; seuils R2713 (ouvert), R2714 (court).

#### 7.5.3 `Trailer_Aux` (page 28) + `Bloc_Test_Aux` (page 29)

**Puissance :** `Trailer_V_Arm` → F2801 (MF-R160) → Q2802 (IRF4905, S → D) → **TH2801** (CS709525Y, contre le dissipateur) → R2804 (12 Ω / 100 W, Caddock MP9100-12.0-1 %) → `Trailer_Fil_Aux`. D2801 (P6KE39A) sur `Trailer_Fil_Aux`.

**Commande :** `Facade_Btn_Aux` → Q2801 (2N7000) ; R2802 (1 kΩ) → grille de Q2802 ; R2803 (10 kΩ) et DZ2801 entre grille et source ; R2801 tire le bouton au bas.

**Mesure (un seul diviseur) :** `Trailer_Fil_Aux` → R2805 (39 kΩ) → `Trailer_Mesure` → R2806 (10 kΩ) → `GND` (÷ 4,9).
- Ouvert : U2801.7 (+) ← mesure ; U2801.6 (−) ← R2807 (≈ 1,25 V).
- Court : U2801.10 (−) ← mesure ; U2801.11 (+) ← R2808, alimenté par R2809 (100 kΩ) depuis `V_Ref` (plage 0 à 0,45 V ; ≈ 0,045 V).

| Situation | `Trailer_Fil_Aux` | Mesure |
|---|---|---|
| Ouvert | 9 à 13,8 V | 1,84 à 2,82 V |
| Normal (0,5 à 4 Ω) | 0,36 à 3,45 V | 0,073 à 0,70 V |
| Court (< ~0,1 Ω) | < 0,11 V | < 0,023 V |

Courant de test 0,72 à 1,15 A ; R2804 dissipe ~12 W (15,9 W en court, limité par F2801 et TH2801). **D2916** (K → `Facade_Btn_Aux`, A → `Trailer_Court_Actif`) : le « court » n'est signalé que bouton enfoncé.

#### 7.5.4 Procédure « un aimant manquant »

1. Mode TRAILER, aucun bouton : lire **I₀**.
2. Enfoncer AUX, SW101 en position 9 (AUX TRL) : lire **V** et **I**.
3. **R = V / (I − I₀)**.

| Essieux | Aimants | R attendue (aimant ≈ 3-4 Ω) | Avec **un aimant coupé** |
|---|---|---|---|
| 1 | 2 | 1,5-2,0 Ω | 3,0-4,0 Ω (+100 %) |
| 2 | 4 | 0,75-1,0 Ω | 1,0-1,33 Ω (+33 %) |
| 3 | 6 | 0,50-0,67 Ω | 0,60-0,80 Ω (+20 %) |

> La meilleure référence est **la même remorque mesurée en bon état**. Un écart > ~15 % sur 3 essieux mérite une inspection. La résistance du faisceau s'ajoute à la mesure.

#### 7.5.5 Détection par les contrôleurs de freins

| Contrôleur | Détection | Charge suffisante |
|---|---|---|
| Après-marché (Tekonsha, Curt…) | Faible courant | Une lampe-témoin suffit |
| Ram (intégré) | Impulsion 12 V, 1 ms, 3×/s ; PWM 250 Hz | 2-6 Ω = connecté ; ≤ 1,5 Ω = court |
| GM (intégré) | Impulsion | Seuil non publié |
| Ford (intégré) | Continuité ligne ↔ masse | Seuil non publié |

⏳ R2709 = 5 Ω (dans la fenêtre 2-6 Ω du Ram) reste à **valider sur le terrain** (GM, Ford, Ram, après-marché).

### 7.6 Anomalies trouvées hors ERC — toutes corrigées

> **Leçon : un ERC à 0/0 ne prouve pas qu'un étage fonctionne.** Ces défauts ont été trouvés par extraction des réseaux et simulation.

| # | Anomalie | Corrigée |
|---|---|---|
| A1 | Cathode des PC817 sur `V_Ref` au lieu de la sortie du comparateur | 4-9 oct. (6 canaux) |
| A2 | MOSFET d'injection côté haut à grille 5 V (suiveur de source) | 1-9 oct. (6 canaux) |
| A6 | Sortie TRAILER N-canal à grille 5 V (remorque à ~2-3 V) → IRF4905 côté haut | 6-9 oct. (6 canaux) |
| A7 | Coupure du bus N-canal côté haut ; régulateur 5 V après la coupure (l'appareil ne démarrait pas) | 11 oct. (Q202 IRF4905, `V12_PostShunt`) |
| A8 | Condensateur de pompe de la diode idéale relié par des bus | 11 oct. (fils) |
| A9 / B7 | Vérification de cohérence inopérante ; courant non limité en VEHICLE | 17 oct. (nouveau circuit, §6.4) |
| B1 | Niveaux logiques écrasés par des rappels de 4,7 kΩ | 17 oct. (100 kΩ / 470 kΩ) |
| B2 | Entrées tenues par 10 kΩ ; boutons et MODE sans inverseur | 17 oct. (boutons SPDT, inverseur Q502) |
| B3-B5 | Bleu impossible ; grilles à la masse ; BRAKE non piloté | 17 oct. |
| B6 | Alarme d'injection permanente | 16 oct. (retirée) |
| B8 | Fausse alarme court-bus quand le bloc BATT. EXT. coupe | 16 oct. (R213 = 100 kΩ) |
| B9 | Branche d'inversion dissipant 1,25 W | 16 oct. (retirée ; D203 + R212 seuls) |
| B10 | Pompe de charge électrolytique | 16 oct. (céramique X7R) |
| B11 | Régulateur 5 V à 1,5-1,9 W | U201 vissé au dissipateur (§8) |
| B12 | Pas de TVS d'entrée | 16 oct. (D202) |
| B13 | Surtension sans coupure | 16 oct. (Q207, R220) |
| S1 | « BATT. EXT. » déclenché à chaque mise sous tension sur INT (simulation du 6 nov.) | 6 nov. (C302, C303) |
| S2 | Fausses alarmes court-bus (filaments froids, rebonds de SW201) | 6 nov. (C209) |

---

## 8. Boîtier, thermique et étanchéité

> Remplace entièrement le §8 de la v31 (boîtier polycarbonate Ensto, puis valise Nanuk : abandonnés). Source : modèle Fusion `Boitier_Prototype` ; détail dans `Reprise_Boitier_2026-11-29`, `Boitier_Pack_Trappe` (⚠ ses sections vis / pieds / trappe sont remplacées par l'assemblage v2 ci-dessous), `Bande_Arriere_Disposition`, `Chantier_13_Conception_PCB` §0-2, `Chantier_16_Facade_Driver_DEL` §4 et §10. Repère Fusion : origine au centre, X vers la droite, Y vers l'arrière, Z vers le haut.

### 8.1 Construction (prototype, décisions du 11-14 nov. et du 29 nov. au 4 déc.)

- **Boîtier fait de plaques d'aluminium**, dessiné par Pat dans Fusion (tout par script). Dimensions extérieures **≈ 327 × 293 mm**, plaque de façade à **Z 112** (H_Int = 107) ; parois et fond 3 mm, **façade 2 mm**, cornières 10 × 10 × 3.
- **Bac collé** (fond, parois, cornière du bas, cornières verticales) ; **cornière du haut et façade démontables** ; démontage par le haut seulement.
- **Façade : 12 vis M3 à tête bombée** (une tête fraisée laisserait 0,35 mm de matière) aux positions (±154 ; ±137), (±51,3 ; ±137), (±154 ; ±45,7).
- **Cornière du haut : 16 vis à Z 102,5** — avant et côtés (12, visibles) : **M3 × 6 fraisées DIN 965**, à fleur ; arrière (4) : tête bombée, posées de l'intérieur.
- **Carte principale** sur 9 entretoises **M3 × 30** (dessous de carte à Z 33 ; pièces jusqu'à Z ≈ 53) ; **carte de façade** (v3, 280 × 185 mm, Fusion X ±140, Y −126,5 à 58,5) **accrochée sous 9 entretoises M3 × 12**, 12 mm sous la plaque (Z 96,4 à 97,9) — **H8 (−5 ; 54) et H9 (55 ; 54) ajoutées le 4 déc.**, trous Ø3,4 dans la plaque. Bloc jauge sur le dessus de la carte (X ≈ −90 à 41, Y ≈ 24 à 57) ; plus haute pièce = TL431, **4,7 mm sous la plaque** ; **0 interférence** (contrôle Fusion `Verifier_Facade_C16`, 340 corps) ; bord arrière à 7,5 mm des Ecomate, 17,8 mm de la SP2112, 18,4 mm des porte-fusibles. ≥ 15 mm libres entre le bord gauche de la carte principale et la paroi (pouce pour débarrer les prises).
- **4 pieds** (±154 ; ±122).
- **Pack 3S sur une trappe sous le fond** : trou du fond 139,5 × 70 mm ; **Plateau_Pack** alu 3 mm (4 vis M3 fraisées posées par-dessous) ; sangles, cale du BMS, plaque isolante ; **trappe tenue par 6 vis fraisées** (−139,5 / −61,6 / 10,5 ; −136 et −54), avec joint ; sérigraphie rouge « Batterie » sous la trappe. Le pack sort avec la trappe en débranchant le **connecteur intermédiaire Mega-Fit 2 × 3** (§6.1.1) ; jeu ≈ 5,5 mm sous les pattes de la carte.
- Repère des trous et des pièces : tableau « Fait le 30 nov. » de `Reprise_Boitier_2026-11-29` (+ H8 / H9 ci-dessus).

### 8.2 Bande arrière du dessus (prises et fusibles)

Pièces montées sur la plaque, sur l'axe Y 91 (marges de 28,5 mm), câbles qui partent à l'opposé de l'usager :

| Pièce | Fusion X (mm) | Découpe dans la plaque |
|---|---|---|
| J401 recharge — Switchcraft L721AU (+ voyant COLD D401 au-dessus, Y 98,55) | −128,60 (Y 85,5) | D Ø8,00 / méplat 7,37 ; COLD Ø6,4 |
| F201 FUSE EXT 15 A — Schurter FUS 0031.9163 | −93,11 | Ø19,5 / méplat 18,7 (méplat vers l'arrière) |
| F202 FUSE INT 25 A — Schurter FUS 0031.9163 | −57,11 | Ø19,5 / méplat 18,7 |
| P201 EXT. BATT. — Weipu SP2112/P2-1C | −11,49 | Ø21 à deux méplats (19,8) |
| J104 TRAILER — Ecomate femelle | 48,01 | Ø43,2 + 4 × Ø4,2 à 40 |
| J103 VEHICLE — Ecomate mâle | 110,01 | Ø43,2 + 4 × Ø4,2 à 40 |

Sérigraphie : fonction au-dessus, valeur en dessous (Arial gras 2,2 mm ; TRAILER orange, VEHICLE bleu). Dégagements vérifiés sous la bande (30 nov.) : Ecomate 43-45 mm, SP2112 50,5 mm, porte-fusibles 15,6 mm au-dessus de la plus haute pièce de la carte. ⏳ Longueur des faisceaux de P201 et des fusibles ; câblage de D401 vers J402 (fils volants).

### 8.3 Thermique

**Bilan :**
- **Mode VEHICLE** — seule vraie source de chaleur (charges alimentées par le véhicule ; recalcul à 14,4 V) : RL d'éclairage 17,3 W chacune, R2709 41,5 W (5 Ω). ~35 W (BRAKE + TAIL) → ~69 W (+ détresse + recul) → **131 W pire cas** (usage anormal).
- **Mode TRAILER** — pertes seulement (MUR1520G ~1 W/A, R207, R208, IRF4905) : **~20-30 W max**.

**Décision (Pat, 11 nov.) : dissipateur à ailettes passif ; option A (thermostat général) abandonnée ; aucun changement au schéma.** TH1101 / TH2701 coupent BRAKE et AUX (≈ 61 W) à 95 °C ; il reste ≤ 4 × 17,3 ≈ 69 W, sous la capacité visée du dissipateur (≈ 0,7 K/W → ≈ 88 °C à 40 °C ambiant) : le système se limite seul. Pas de ventilateur.

- **Dissipateur Fischer SK 56, 100 mm**, sur la **paroi arrière** : X ±150 (300 mm), Y 146,5 à 186,5, Z 6,5 à 106,5. Pâte thermique entre la paroi et la semelle.
- **15 TO-220 de la rangée chaude** (bord arrière de la carte principale, Z 50,6) vissés **à travers la paroi pleine jusque dans la semelle** : vis 4-40 × ½ po des kits **Boyd 4880**, paroi Ø3,2, semelle taraudée Ø2,26 × 8,5 ; **bande Sil-Pad 400 unique** (13 pièces, de Q202 à Q2802) + rondelles épaulées ; R207 / R208 (Caddock, languette isolée) sur pâte. Les languettes des IRF4905 (drain) et des MUR1520G (cathode) sont sous tension : **isolant obligatoire**. Accès : tournevis coudé à cliquet + embout Phillips n° 1.
- **Résistances de charge (décision du 4 déc.) : 7 × Caddock MP9100** (TO-247, 100 W à 25 °C de boîtier, nulle à 175 °C, boîtier céramique isolé ; ≈ 57 W permis à 90 °C de paroi pour 41,5 W au pire) — R701, R1102, R1501, R1901, R2302, R2804 en 12 Ω, R2709 en 5 Ω. **Vissées à plat sur la paroi arrière, au-dessus de la rangée des TO-220** (bande libre Z 53,3 à 99), pattes vers le haut (vers le bas : rangée des TO-220 ; sur le côté : pas la place), avec les **3 thermostats** à côté de leur résistance (TH1101 près de R1102, TH2701 près de R2709, TH2801 près de R2804) ; 9,4 mm entre pièces, pattes à 4,7 mm sous la cornière du haut (pliées vers l'avant pour souder). Aperçu Fusion : composant `Apercu_MP9100` (script `Apercu_MP9100`, 3 déc.). Pâte thermique, vis 4-40 + rondelle plate (pas d'isolant : céramique isolée). **Isolant polyimide (Kapton) ou Nomex ≥ 200 °C derrière les pattes** (Pat, 4 déc.) pour qu'elles ne touchent jamais la paroi ni la cornière. **Fils silicone ou PTFE 200 °C** vers les borniers (20 fils). L'option « équerre » avec les TE HSA25 / HSA50 a été écartée : 400 mm de résistances pour 301 mm de paroi, tablette sous la bande arrière à ≈ 3 mm des Ecomate et des fusibles, fils de P201 et des fusibles au-dessus de pièces chaudes, accès aux vis des TO-220 bloqué.
- ⏳ Vérifier au montage que le tournevis coudé passe encore sous les MP9100 pour les vis des TO-220.
- Carte de façade (et son bloc jauge) et pack éloignés du dissipateur (le BMS coupe à 60 °C).

### 8.4 Étanchéité (IP54, pluie battante) et ouvertures

| Pièce | Retenu |
|---|---|
| Fenêtre du module voltmètre + bargraph D201 | Fenêtre jointe au silicone ; décalque `Decalque_Fenetre_Voltmetre.png` |
| BZ3101 | Membrane ou écran derrière les trous (grille Ø14) |
| SW201 / SW501 (Cole Hersee 5592, non étanches d'origine) | Capuchon caoutchouc vissé + joint torique sous l'écrou |
| 15 voyants (HLMP-0103) | Filet de silicone neutre côté intérieur |
| Boutons EAO 82, SW101 Lorlin | Déjà IP65-IP67 |
| P201 (Weipu) | IP68 branché ; capuchon à lanière facultatif |
| J401 (L721AU) | Étanche même débranchée (IP68 selon le dessin) ; sans capuchon |
| F201 / F202 (Schurter FUS) | IP67 |
| J103 / J104 (Ecomate) | IP65 branchés ; **rondelles d'étanchéité sous les 4 vis** ; usure ≥ 500 cycles acceptée ; bouchons non décidés |
| Façade, trappe | Joints sur les cornières / le cadre de la trappe |

- **Aucun capuchon obligatoire sur les prises** (décision de Pat, 7 nov. : au garage, un capuchon se perd ou se brise).
- **Produit d'étanchéité (Pat, 9 nov.) : silicone RTV à cuisson NEUTRE** (alcoxy ou oxime), non corrosif pour l'électronique, −40 à +150 °C au moins (ex. à vérifier : DOWSIL 3140 / 3145). **Interdits : silicone acétique** (corrode le cuivre) **et colle chaude** (cassante sous 0 °C). Jamais sur les pièces à démonter.
- Vis traversantes de la trappe : produit scelle-filets (série 5xx), longueur juste suffisante.
- **Pas d'évent sur le prototype** (Pat, 3 déc.) : un boîtier IP54 n'est pas hermétique, l'air humide s'échappe de lui-même ; on en ajoutera un seulement si de la condensation apparaît à l'usage. Évent à membrane (M12, PTFE) noté pour la production en série (`Version_2_0_Idees` §3).

### 8.5 Tenue au froid (−30 °C)

| Pièce | Plage de fonctionnement | Verdict |
|---|---|---|
| 17 × **LM2901N** (TI ; 14 carte principale + 3 façade) | −40 à +125 °C | ✅ Prendre `LM2901N` (TI) et non `LM2901N/NOPB` (−40 à +85 °C) |
| U3304 **TL431AILP** | −40 à +85 °C | ✅ |
| U202 | Pont passif (Aries 18-600-10) depuis le Chantier 16 | ✅ (le LM3914N, 0 à +70 °C, n'est plus utilisé) |
| U201 MC7805BTG | −40 à +125 °C (jonction) | ✅ |
| U203, U401 LM74610QDGKRQ1 | Version automobile Q1 | ✅ |
| Transistors (2N7000, 2N3904, 2N3906, IRLZ44N, IRF4905) | −55 °C min. (jonction) | ✅ |
| 12 × **PC817** (Sharp PC817X1NSZ1B) | **−30 à +100 °C** | ✅ Gardé (Pat, 3 déc. : aucun test prévu sous −30 °C) |
| Condensateurs | Tous céramiques **X7R** ou film WIMA ; **aucun électrolytique** | ✅ |
| PS201 TMR 2-1211WIN | −40 à +90 °C | ✅ |
| BMS201 | −40 à +85 °C | ✅ |
| Fusibles 314 / porte-fusibles FUS | −55 à +125 °C / −40 à +85 °C | ✅ |
| J401 L721AU | −55 à +85 °C | ✅ |
| Voyants Kingbright WP154A4SEJ3VBDZGW/CA | −40 à +85 °C | ✅ |
| Boutons EAO 82 | −30 à +70 °C | ✅ (à la limite) |
| SW101 Lorlin CKS | −30 à +85 °C | ✅ (à la limite) |
| D201 OSX10201-GYR1 | −30 à +70 °C | ✅ (à la limite) |
| SW201 / SW501 Cole Hersee 5592 | Aucune plage publiée (version scellée 55025 : −40 à +85 °C) | ⏳ Essai au congélateur avec le module voltmètre |
| Supports HLMP-0103 | Aucune plage publiée | ⚪ Pièce mécanique |
| Module voltmètre | Non publié (génériques ≈ −10 °C) | ⏳ Essai au congélateur à −30 °C |

---

## 9. Cartes imprimées

Deux cartes, deux projets KiCad : **carte principale** (racine du projet) et **carte de façade** (sous-dossier `Facade/`). 🗑️ Le partage en cartes « puissance » + « logique » du Chantier 12 a été refusé ; aucune carte fille pour la jauge (Chantier 16).

### 9.1 Carte principale (Chantier 13) ✅ terminée

| Paramètre | Valeur |
|---|---|
| Dimensions | **300,3 × 276,2 mm** (placement en cellules, références toujours à l'extérieur de leur pièce, textes 0,9-1,0 mm) |
| Couches | **4** : F.Cu, **In1.Cu plan GND plein**, In2.Cu signaux + GND, B.Cu |
| Matériau | FR4 **Tg 170**, 1,6 mm |
| Cuivre | **2 oz extérieur**, **1 oz minimum intérieur** |
| Règles | piste / isolement 0,2 / 0,2 mm ; perçage min. 0,3 mm, vias 0,8 / 0,4 ; anneau ≥ 0,2 mm |
| Puissance | sur les faces extérieures seulement, pleine largeur ; retour GND J102 → J204 : ≈ 31 A à +10 °C (IPC-2221) pour ≈ 25 A max |
| Rayons thermiques | **≥ 2 rayons sur chaque patte GND, toutes couches** (règle gardée par Pat : « c'est la robustesse qui me guide ») ; pattes GND de fort courant : 2 à 4 rayons de 1,5 mm ; Q202.2 en connexion pleine (Solid) |
| Rangée chaude | 15 TO-220 au ras du bord arrière (languettes contre la paroi du dissipateur) ; test `silk_edge_clearance` mis à Ignore (la sérigraphie de bibliothèque déborde de 0,11 mm, coupée par le fabricant) |
| Trous de fixation | 9 × M3 (positions : `Reprise_Boitier_2026-11-29`) |
| Finition | HASL sans plomb (ou ENIG) ; vernis vert, sérigraphie blanche, deux faces ; pas de pochoir |
| État | **DRC 0 / 0**, 0 non connecté, teardrops ; commit `0dcfba6` (14 nov.) ; champs Fabricant / MPN synchronisés depuis le schéma le 3 déc. (DRC 0 / 0, cuivre inchangé). **Chantier 16 : valeurs seulement** (R205, R201 / R202 DNP, U202 = pont) — l'ODB++ `TDS-odb.zip` reste valable |

Correspondance références ↔ emplacements : `Correspondance_References_PCB.xlsx`. STEP pour Fusion : `Carte_principale.step` (21 nov. ; 15 connecteurs sans modèle 3D).

### 9.2 Carte de façade (projet `Facade`, pages 33-35) — v3 ✅ terminée (Chantier 16)

**Principe :** les DEL, D201 et BZ3101 sont **soudés sur la carte** (ils glissent dans les supports du panneau) ; les pièces de panneau (SW101, SW501 pôle B, 6 boutons) se branchent par **Molex Micro-Fit 3.0 dorés** à verrou : **aucune soudure entre le panneau et la carte**. SW201, le pôle A de SW501 et le module voltmètre se branchent directement sur la carte principale (J201, J501, J206). La carte est reliée au PCB principal par **3 câbles plats IDC à loquets** (3M, pas 2,54 mm), un par zone. Les 27 pièces dessinées dans les deux projets portent la **même référence** et sont comptées dans la nomenclature du projet principal, **sauf D201** (compté dans `Facade_BOM.xlsx` depuis le Chantier 16) ; les embases IDC J3201-J3203 existent physiquement sur **chaque** carte et sont comptées dans les deux nomenclatures (oubli corrigé le 4 déc. : la façade n'en comptait aucune). Le **bloc jauge** (40 pièces, §6.1.6) est sur le dessus de la carte, dans la bande ajoutée à l'arrière.

| Zone | Câble (principal ↔ façade) | Embases de panneau (façade, Micro-Fit dorés) |
|---|---|---|
| Haut (page 33, Top_Zone) | **J3201**, IDC 2×13 (3M N3429-6302RB) | J3301 (SW501 pôle B, 1×3, 43650-0316), J3302 (SW101 pos. 7-10 + commun, 1×5, 43650-0516), J3303 (SW101 pos. 1-6, 1×6, 43650-0616) |
| Centre (page 34, Center_Zone) | **J3203**, IDC 2×17 (3M N3431-6302RB) | J3401-J3406 (boutons, 1×3, 43650-0316) |
| Bas (page 35, Bottom_Zone) | **J3202**, IDC 2×07 (3M N3314-6302RB) | — ; résistances d'ambre R3501-R3505 |

Contacts femelles dorés **43030-0008** (20-24 AWG) ; boîtiers série 43645. Les 7 fiches 1×3 sont interchangeables : les repérer (`Livre_Instructions.md`).

**Voyants ambre (résistance par puce) :** D1101 et D2701 : anode = `V_Ref`, rouge par R3501 / R3503 (820 Ω) et vert par R3502 / R3504 (1,2 kΩ) → `Facade_DEL_Surchauffe_Brake` / `_Aux`. D301 (commandé côté anode par `Facade_DEL_Batt_Ext`) : rouge par R3505 (270 Ω) → `GND`, vert direct à `GND`. Résistances Yageo MFR-25FBF52 (¼ W, 1 %).

| Paramètre | Valeur |
|---|---|
| Dimensions | **280 × 185 mm** (agrandie de 30 mm vers l'arrière le 4 déc.), contour rectangulaire ; repère du fichier : **KiCad = planche I + (14,404902 ; 5,251201)** ; Fusion : X = x_KiCad − 159,4, Y = 43,75 − y_KiCad |
| Couches | 2 (F.Cu signaux, **B.Cu plan GND plein**) ; FR4 Tg 170, 1,6 mm, cuivre 1 oz |
| Règles | pistes 0,3 mm (signaux ≤ 30 mA), **0,6 mm** pour `GND`, les 3 `V_Ref` et `Facade_VLed_Jauge` ; isolement 0,25 mm ; vias 0,8 / 0,4 ; bord 0,5 mm ; pistes ≥ 1,0 mm des découpes |
| Côtés | DEL, D201, BZ3101, R3501-R3505 et **bloc jauge** face avant (côté plaque) ; IDC et Micro-Fit face arrière |
| Découpes fraisées (11) | 2 rectangles 23 × 37 mm (SW201, SW501), 1 rectangle 52 × 33 mm (voltmètre), 1 cercle Ø31 (SW101), 6 cercles Ø20 (boutons) — mêmes positions qu'en v2 |
| Fixation | **9 trous M3** non métallisés (H1-H9 ; H8 / H9 au bord arrière), **zones interdites Ø7** (aucun cuivre sous les entretoises) |
| Perçage | **361 trous métallisés** (311 pattes + 50 vias 0,4), Ø 0,4 à 1,02 mm ; **27 non métallisés** (9 × Ø3,2 + 18 × Ø1,27) |
| Routage v3 (4 déc.) | 10 liaisons R3323-R3332 → D201.11-20 en couloirs parallèles (F.Cu) ; reste par Freerouting 1.9 ; 93 nouveaux tronçons courts sur B.Cu (croisements propres aux LM2901N), couloirs B.Cu réservés au GND, plan GND d'un seul tenant ; **aucun B.Cu à moins de 3 mm des champs de pattes des IDC** (leçon du 2 déc.) ; toutes les pattes GND ≥ 2 rayons. Écart connu : 2 tronçons B.Cu du 2 déc. près de J3203 à 2,6-2,9 mm des pastilles, non touchés |
| État | **DRC 0 / 0, 0 non connecté** (Pat, 4 déc. 18 h 05) ; commit `1628284` ; Gerbers + perçage + ODB++ v3 (4 déc. 20 h 22) |

Correspondance : `Correspondance_References_Facade.xlsx` (73 pièces + H1-H9, mise à jour le 4 déc.). STEP pour Fusion : `Carte_Facade.step` (4 déc., v3, origine « User defined » X 159,4049 / Y 92,7512 pour garder le repère ; 12 connecteurs sans modèle 3D).

### 9.3 Brochage des câbles IDC ✅ VÉRIFIÉ KICAD

**J3201 — zone du haut (2×13) :**

| Patte | Réseau | Patte | Réseau |
|---|---|---|---|
| 1 | `GND` | 2 | `Facade_VM_Mesure` |
| 3 | `GND` | 4 | `Facade_VM_Sel_Batt` |
| 5 | `Facade_VM_Sel_Vehic_Tail` | 6 | `Facade_VM_Sel_Vehic_Brake` |
| 7 | `Facade_VM_Sel_Vehic_Left` | 8 | `Facade_VM_Sel_Vehic_Right` |
| 9 | `Facade_VM_Sel_Vehic_Backup` | 10 | `Facade_VM_Sel_Vehic_Aux` |
| 11 | `Facade_VM_Sel_Vehic_Pince` | 12 | `Facade_VM_Sel_Trailer_Aux` |
| 13 | `Facade_VM_Sel_Trailer_Pince` | 14 | `Mode_Trailer` |
| 15 | `V_Ref` (alimente aussi le bloc jauge) | 16 | `Facade_VLed_Jauge` |
| 17 | **`Facade_Signal_Jauge`** (ex-`Facade_Jauge_1`) | 18 | `Facade_Jauge_2` — réserve |
| 19 | `Facade_Jauge_3` — réserve | 20 | `Facade_Jauge_4` — réserve |
| 21 | `Facade_Jauge_5` — réserve | 22 | `Facade_Jauge_6` — réserve |
| 23 | `Facade_Jauge_7` — réserve | 24 | `Facade_Jauge_8` — réserve |
| 25 | `Facade_Jauge_9` — réserve | 26 | `Facade_Jauge_10` — réserve |

Pattes 18-26 : reliées à U202.10-18 (socle vide) sur la carte principale, **non branchées sur la façade**. Dans le projet Façade, `Facade_Jauge_1` … `_10` sont désormais des étiquettes **locales** de Top_Zone (sorties des comparateurs → cathodes de D201).

**J3203 — zone du centre (2×17) :**

| Patte | Réseau | Patte | Réseau |
|---|---|---|---|
| 1 | `GND` | 2 | `V_Ref` |
| 3 | `Facade_Tail_R` | 4 | `Facade_Tail_G` |
| 5 | `Facade_Tail_B` | 6 | `Facade_Btn_Tail` |
| 7 | `GND` | 8 | `Facade_Brake_R` |
| 9 | `Facade_Brake_G` | 10 | `Facade_Brake_B` |
| 11 | `Facade_Btn_Brake` | 12 | `GND` |
| 13 | `Facade_Left_R` | 14 | `Facade_Left_G` |
| 15 | `Facade_Left_B` | 16 | `Facade_Btn_Left` |
| 17 | `GND` | 18 | `Facade_Right_R` |
| 19 | `Facade_Right_G` | 20 | `Facade_Right_B` |
| 21 | `Facade_Btn_Right` | 22 | `GND` |
| 23 | `Facade_Backup_R` | 24 | `Facade_Backup_G` |
| 25 | `Facade_Backup_B` | 26 | `Facade_Btn_Backup` |
| 27 | `GND` | 28 | `Facade_Aux_R` |
| 29 | `Facade_Aux_G` | 30 | `Facade_Aux_B` |
| 31 | `Facade_Btn_Aux` | 32 | `GND` |
| 33 | `V_Ref` | 34 | `GND` |

**J3202 — zone du bas (2×07) :**

| Patte | Réseau | Patte | Réseau |
|---|---|---|---|
| 1 | `GND` | 2 | `V_Ref` |
| 3 | `Facade_DEL_Surtension` | 4 | `Facade_DEL_Court_Bus` |
| 5 | `Facade_DEL_Incoherence` | 6 | `Facade_DEL_Masse` |
| 7 | `Facade_DEL_Inversion` | 8 | `GND` |
| 9 | `Facade_Buzzer` | 10 | `GND` |
| 11 | `Facade_DEL_Surchauffe_Brake` | 12 | `Facade_DEL_Surchauffe_Aux` |
| 13 | `Facade_DEL_Batt_Ext` | 14 | `GND` |

Dans le projet Façade, `V_Ref` arrive en 3 réseaux (un par câble) ; ils sont réunis sur le PCB principal. `GND` y est un seul réseau (plan B.Cu).

### 9.4 Fabrication — demande de soumission (prête, v3 du 4 déc.)

- **Les deux cartes sur une même commande**, **5 exemplaires de chaque** (prix à 10 demandé aussi), cartes nues.
- **Format d'envoi : ODB++** (le logiciel d'un fabricant plantait sur la couche In2.Cu des Gerbers de la carte principale) : `Fichiers de Production PCB\PCB Principal\TDS-odb.zip` et **`Soumission\Facade_v3-odb.zip`**. Gerbers en réserve (`TDS-Gerber.zip`, `Soumission\Facade_v3.zip`). ⚠ Dans le projet Façade, KiCad propose `TrailerDiagnosticSystem-odb.zip` comme nom de sortie : toujours le changer. **Périmés :** `Facade_v2.zip`, `Facade_v2-odb.zip`, `Gerbers_Facade_v2\`, `Demande_Soumission_PCB_v2.xlsx`.
- Demande : **`Achats Et Soumissions\Demande_Soumission_PCB_v3.xlsx`** ; détail et questions au fabricant : `Demande_Soumission_PCB.md`. Fabricants envisagés : JLCPCB, et au Québec Circuits CIC (Chantier 13 §18).

---

## 10. Valeurs revalidées (R8) et état ERC

### 10.0 ERC ✅

**0 erreur, 0 avertissement, aucune exclusion**, dans les deux projets (revérifiés le 4 déc. après le lot schéma du Chantier 16).

### 10.1 Revalidation (R8)

| Composant | Valeur | Statut |
|---|---|---|
| RL éclairage (R701, R1102, R1501, R1901, R2302) | 12 Ω / 100 W MP9100 (~1 A, 17,3 W à 14,4 V) | ✅ (seuil GM 55 mA ; feux DEL 50-200 mA) |
| Shunts VEHICLE éclairage (R702, R1101, R1502, R1902, R2301) | 0,2 Ω / 5 W | ✅ |
| RL AUX (R2709) / shunt (R2701) | **5 Ω / 100 W MP9100** ; 0,05 Ω / 5 W | ✅ (validation terrain ; seuils R2713 / R2714 à revoir au banc avec ≈ 2,9 A au lieu de ≈ 3,1 A) |
| Shunts TRAILER (R809, R1209, R1609, R2009, R2409) | 12 Ω / **2 W**, écrêtés par MUR1520G | ✅ (validation au banc) |
| PTC TAIL (F801) | **MF-R800** | ✅ Imax (40 A) contre ~50 A / 7 ms : **sans objet** (15 nov.) — la protection court-bus coupe Q202 en 7-19 ms alors que la PTC met jusqu'à 18,8 s à déclencher à 40 A ; elle ne voit que ≈ 17,5 A²s. Même conclusion pour MF-R700 / 300 / 160 |
| PTC LEFT / RIGHT / BACKUP (F1601, F2001, F2401) | MF-R700 (7 / 14 A) | ✅ |
| PTC BRAKE (F1201) / AUX (F2801) | MF-R300 / MF-R160 | ✅ |
| Shunt de bus R208 / shunt du pack R207 | 0,03 Ω / 0,05 Ω, 30 W | ✅ |
| Fusibles F201 / F202 | 15 A / 25 A, 314 rapide | ✅ (F201 ~18 A²s en court franc, §6.1.2) |
| Seuil surtension (R216) | 15,0 V ↓ 14,5 V | ✅ (réglage au banc) |
| Seuil BATT. EXT. (R304) | ~12 A | ⏳ Réglage au banc |
| Seuil de masse (R3001) | 0,5 V | ⏳ Réglage au banc |
| **Jauge (Chantier 16)** : R205 / R203 / R206 ; échelle 196 Ω + 9 × 66,5 Ω + 1,69 kΩ sur TL431 ; hystérésis 1 MΩ ; série 1 kΩ | Seuils 9,32 → 12,58 V (pas ≈ 0,36 V) ; 4-11,3 mA par segment | ✅ (calcul nodal du 4 déc.) ; ⏳ R206 (segment 10) et scintillement au banc |
| Câble SOOW 14/10 | 10,5 A par brin à 30 °C (10 conducteurs) ; masse sur 3 brins | ✅ (Chantier 15) |
| Voyants | R 680 Ω / G 470 Ω / B 150 Ω ; ambre et COLD : §9.2, §6.1.4 | ⏳ Réglage final au banc |

---

## 11. Essais à faire (banc, terrain, réception)

**Au banc :**
1. Capteur PNP de chaque canal : ampoule DEL (~100 mA) → `I_Present` > 1,5 V ; incandescente ~2 A.
2. Seuils : R3001 (masse 0,5 V), R304 (BATT. EXT. ~12 A), R216 (15,0 V), R810/R811 et équivalents, R2807/R2808 (AUX TRAILER), **R2713/R2714 (AUX VEHICLE, à revoir avec R2709 = 5 Ω : ≈ 2,9 A au lieu de ≈ 3,1 A)**, étireur AUX, brillance des voyants (R 680 Ω / G 470 Ω / B 150 Ω, ambre, COLD).
3. **20 mises sous tension sur INT**, avec et sans charge : D301 reste éteinte.
4. BRAKE sur une remorque à ampoules (ou 4 × 21 W), sur INT puis sur batterie de véhicule : aucune alarme court-bus.
5. Court franc au bout d'un câble : rouge, buzzer, coupure du côté TRAILER.
6. **BMS :** pack bas + froid + 4 ampoules → la chute pendant l'appel ne déclenche pas la décharge profonde (délai 10-30 ms).
7. **Recharge :** TH401 au congélateur → D401 allumée, **courant de charge nul** ; retour au chaud → charge reprise ; noter la température réelle de fermeture de TH401 et le comportement du chargeur (s'il reste sur « plein », débrancher / rebrancher → livret).
8. Pôle B de SW201 / SW501 (contacts argent) et un bouton EAO (~1 000 manœuvres, état de `Facade_Btn_x`).
9. **Module voltmètre et un Cole Hersee 5592 au congélateur à −30 °C**, comparés à un multimètre de référence.
10. Les 4 pattes de la DEL RGB passent dans le support HLMP-0103.
11. Teinte des voyants ambre et brillance des 14 voyants.
12. **Thermique :** test VEHICLE prolongé (BRAKE + TAIL + détresse + recul) : température du dissipateur, coupure de TH1101 / TH2701 à 95 °C.
13. **Jauge (Chantier 16) :** alimentation de laboratoire sur le pack, de 9 à 13 V : régler R206 pour que le segment 10 s'allume à la tension voulue (plage 12,13-13,11 V) ; vérifier l'ordre des 10 segments, l'absence de scintillement aux seuils (hystérésis) et la luminosité ; vérifier le pont U202 (patte 5 → patte 1) à l'ohmmètre avant la mise sous tension.

**Au montage :**
1. Le tournevis coudé passe encore sous les MP9100 pour les vis des 15 TO-220.
2. Isolant polyimide / Nomex en place derrière les pattes des MP9100 ; aucune patte ni soudure ne touche la paroi ou la cornière (vérifier à l'ohmmètre : boîtier ↔ chaque patte = circuit ouvert).
3. Isolement des 13 TO-220 à languette sous tension (Sil-Pad) : boîtier ↔ languette = circuit ouvert avant la mise sous tension.
4. Longueur des faisceaux de P201, des fusibles et de la recharge ; fils volants de D401 vers J402 ; dégagement de l'Ecomate TRAILER au-dessus des pièces de la carte.
5. Fils des MP9100 et des thermostats en silicone / PTFE 200 °C, éloignés des pièces chaudes.
6. Carte de façade : 9 entretoises (H8 / H9 au bord arrière) ; R201 et R202 **non soudées** sur la carte principale ; aucun LM3914N dans le socle de U202 (seulement le pont).

**À la réception :** fils et commun du module voltmètre ; affichage d'une tension négative ; version 3S du BMS ; polarité et fin de charge du chargeur.

**Sur le terrain :** R2709 = 5 Ω sur GM, Ford, Ram et après-marché ; essai Ford pour les RL d'éclairage.

---

## 12. Points ouverts (état au 4 déc.)

| # | Point | Section | État |
|---|---|---|---|
| 1 | Boîtier et dissipateur → contour et placement des deux PCB | §8, §9 | ✅ Fermé (boîtier Fusion, deux cartes routées DRC 0 / 0) |
| 2 | Support des voyants | §7.0 | ✅ Fermé (HLMP-0103) ; essai §11 pt 10 |
| 4 | Protection 24 V : concevoir l'option ; place sur le PCB près de JP201 à vérifier | §6.1.5 | 📌 Plus tard |
| 6 | Lot R105 / R107 (DIN0309), R311 (1,8 kΩ ¼ W), descriptions des résistances | Annexe A | ✅ Fermé (3 déc.) |
| 10 | MPN de toutes les pièces | Annexe A | ✅ Fermé (3 déc.) ; reste la vérification du stock et des prix au moment d'acheter (R4) |
| 11 | PTC MF-R800 : Imax 40 A contre ~50 A / 7 ms | §10.1 | ✅ Fermé (15 nov., sans objet) |
| 12 | Câble SOOW 14/10 : déclassement | §3.4 | ✅ Fermé (Chantier 15) |
| 13 | Essais §11 | §11 | ⏳ Fabrication |
| 15 | KiCad : régler l'annotation sur « n° de feuille × 100 » pour les pièces futures | — | 📌 Pat |
| 16 | Consommation à l'arrêt du diviseur de jauge (avant SW201) : **≈ 0,22 mA depuis le Chantier 16** (R205 = 47 kΩ) → pack vidé en ~17 mois (au lieu de ~8-9). Laissé tel quel | §6.1.6 | ⚪ Mémo |
| 17 | **BMS : confirmer la version 3S** du PCM-L04S30-566 (TME l'annonce en 4S) | §6.1.1 | ⏳ Avant commande |
| 18 | **Chargeur Power Portable :** confirmer CC/CV (coupure 12,6 V) et fiche à centre positif | §6.1.4 | ⏳ Avant commande |
| 19 | Emplacement des résistances de charge et des thermostats | §8.3 | ✅ Fermé (4 déc.) : 7 × Caddock MP9100 sur la paroi arrière au-dessus des TO-220, thermostats à côté ; R2709 = 5 Ω |
| 20 | Évent / équilibrage de pression (condensation) | §8.4 | ✅ Fermé (3 déc.) : pas d'évent sur le prototype ; noté pour la série (`Version_2_0_Idees` §3) |
| 21 | Câbles : prise et fiche 7 lames, pince au châssis, manchon en Y, pinces de batterie, longueur du câble des pinces ; bouchons Ecomate | §3.4, §3.5 | ⏳ Achat |
| 22 | Modèles 3D des connecteurs (Mega-Fit, Micro-Fit, IDC 3M) pour des STEP complets | §9 | ⚪ Facultatif (`Export_STEP_Carte_principale`) |
| 23 | Envoyer la demande de soumission (**v3**, façade 280 × 185) | §9.4 | ⏳ Pat |
| 24 | Rendu Fusion final (`Rendu_Final`, `Vues_Rendu`) | — | ⚪ À temps perdu |
| 25 | **LM3914N obsolète** | §6.1.6 | ✅ Fermé (Chantier 16, 4 déc.) : 3 × LM2901N + TL431 sur la façade |
| 26 | Résistances MFR-25FBF52-66R5 et -1K69 : stock chez un distributeur officiel à confirmer à la commande (sinon : 1 % traversante équivalente en stock) | Annexe A | ⏳ Achat |
| 27 | Schéma Façade : D201 a « Exclude from BOM » coché (hérité du temps où il était compté dans le principal) ; `Facade_BOM.xlsx` le compte à la main. Décocher au prochain lot de schéma | §9.2 | 📌 Prochain lot (aucun effet sur le cuivre) |
| 28 | Fichiers de gravure / usinage de la plaque de façade (trous, découpes, sérigraphie, dont H8 / H9 et le trait à Y 49) : à exporter de Fusion par script | §7.0, §8 | ⏳ Prochaine étape |

---
## Annexe A — Nomenclature ✅ VÉRIFIÉ KICAD (4 déc. 2026)

**Source :** nomenclatures tirées des schémas le 4 déc. 2026 et vérifiées référence par référence contre les fichiers `.kicad_sch` : `TrailerDiagnosticSystem_BOM.xlsx` (projet principal) et `Facade\Facade_BOM.xlsx` (carte de façade, nouvelle). ERC 0 / 0 dans les deux projets.

**Projet principal : 670 composants** — **667 dans la nomenclature** (dont **37 hors carte** : pack, fusibles, interrupteurs, prises, voyants et pièces de façade dessinés dans le principal), **2 non montés** (R201, R202 ; empreintes laissées vides) et D201 hors nomenclature (compté dans celle de la façade). **Chaque pièce a un fabricant et un MPN**, sauf JP201 (cavalier de fil 12 AWG) et R209 (shunt fourni avec le module voltmètre). **Projet Façade : 54 pièces propres** + D201 + les 3 embases IDC de la façade (tableau à la fin ; total `Facade_BOM.xlsx` = 58 pièces).

Choix du 3 déc. pour les pièces génériques : résistances 1/4 W Yageo **MFR-25FBF52-xxx** (couche métallique 1 %, −55 à +155 °C) ; 1/2 W Yageo **MFR-50FTE52-xxx** ; Micro-Fit **dorés** (43650-xx16) pour J205, J206, J402 ; PC817 Sharp **PC817X1NSZ1B** (fonctionnement −30 à +100 °C, gardé par décision de Pat).


**Circuits intégrés et modules**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| LM2901N | LM2901N | Texas Instruments | 14 | U204, U701, U801, U1101, U1201, U1501 … (14 réf.) | oui |
| LM74610QDGKRQ1 | LM74610QDGKRQ1 | Texas Instruments | 2 | U203, U401 | oui |
| Pont 5→1 (socle DIP-18) | 18-600-10 | Aries Electronics | 1 | U202 | oui (dans le socle DIP-18) |
| MC7805BTG | MC7805BTG | onsemi | 1 | U201 | oui |
| TMR_2-1211WIN | TMR 2-1211WIN | Traco Power | 1 | PS201 | oui |

**Transistors**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| 2N7000 | 2N7000 | onsemi | 57 | Q203, Q205, Q206, Q207, Q304, Q502 … (57 réf.) | oui |
| 2N3906 | 2N3906BU | onsemi | 8 | Q204, Q301, Q303, Q803, Q1203, Q1603, Q2003, Q2403 | oui |
| IRLZ44N | IRLZ44NPBF | Infineon | 8 | Q201, Q401, Q701, Q1101, Q1501, Q1901, Q2301, Q2701 | oui |
| IRF4905PBF | IRF4905PBF | Infineon | 7 | Q202, Q802, Q1202, Q1602, Q2002, Q2402, Q2802 | oui |
| 2N3904 | 2N3904BU | onsemi | 3 | Q302, Q501, Q503 | oui |

**Optocoupleurs**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| PC817 | PC817X1NSZ1B | Sharp | 12 | OC701, OC702, OC1101, OC1102, OC1501, OC1502 … (12 réf.) | oui |

**Diodes et DEL**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| 1N4148 | 1N4148 | onsemi | 146 | D204, D501, D502, D503, D901, D902 … (146 réf.) | oui |
| 1N5242B | 1N5242B | onsemi | 7 | DZ201, DZ801, DZ1201, DZ1601, DZ2001, DZ2401, DZ2801 | oui |
| P6KE39A | P6KE39A | Littelfuse | 6 | D802, D1202, D1602, D2002, D2402, D2801 | oui |
| RGB 5mm CA | WP154A4SEJ3VBDZGW/CA | Kingbright | 6 | D924, D1324, D1724, D2124, D2524, D2924 | non |
| MUR1520G | MUR1520G | onsemi | 5 | D801, D1201, D1601, D2001, D2401 | oui |
| RGB 5mm CA (rouge) | WP154A4SEJ3VBDZGW/CA | Kingbright | 5 | D203, D3101, D3102, D3103, D3104 | non |
| RGB 5mm CA (ambre) | WP154A4SEJ3VBDZGW/CA | Kingbright | 3 | D301, D1101, D2701 | non |
| 1.5KE20A | 1.5KE20A | Littelfuse | 1 | D202 | oui |
| RGB 5mm CA (bleu) | WP154A4SEJ3VBDZGW/CA | Kingbright | 1 | D401 | non |

**Résistances**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| 4.7kΩ | MFR-25FBF52-4K7 | Yageo | 77 | R214, R219, R221, R222, R501, R507 … (77 réf.) | oui |
| 10kΩ | MFR-25FBF52-10K | Yageo | 46 | R203, R211, R218, R308, R310, R502 … (46 réf.) | oui |
| 100kΩ | MFR-25FBF52-100K | Yageo | 30 | R213, R215, R217, R302, R303, R309 … (30 réf.) | oui |
| 10kΩ | 3296W-1-103LF | Bourns | 30 | R710, R711, R712, R810, R811, R1112 … (30 réf.) | oui |
| 1kΩ | MFR-25FBF52-1K | Yageo | 25 | R210, R305, R706, R707, R802, R806 … (25 réf.) | oui |
| 470kΩ | MFR-25FBF52-470K | Yageo | 19 | R908, R911, R913, R1308, R1311, R1312 … (19 réf.) | oui |
| 1kΩ | MFR-50FTE52-1K | Yageo | 10 | R101, R102, R103, R104, R105, R106 … (10 réf.) | oui |
| 680Ω | MFR-25FBF52-680R | Yageo | 10 | R914, R1314, R1712, R2113, R2513, R2913 … (10 réf.) | oui |
| 39kΩ | MFR-25FBF52-39K | Yageo | 7 | R307, R808, R1208, R1608, R2008, R2408, R2805 | oui |
| 150Ω | MFR-25FBF52-150R | Yageo | 6 | R910, R1310, R1714, R2115, R2515, R2915 | oui |
| 470Ω | MFR-25FBF52-470R | Yageo | 6 | R912, R1313, R1713, R2114, R2514, R2914 | oui |
| 0.2Ω 5W | SQP500JB-0R2 | YAGEO | 5 | R702, R1101, R1502, R1902, R2301 | oui |
| 12Ω 100W | MP9100-12.0-1% | Caddock | 5 | R701, R1102, R1501, R1901, R2302 | oui (bornier ; résistance sur la paroi) |
| 12Ω 2W | PR02000201209JR500 | Vishay BCcomponents | 5 | R809, R1209, R1609, R2009, R2409 | oui |
| 2.7kΩ | MFR-25FBF52-2K7 | Yageo | 5 | R804, R1204, R1604, R2004, R2404 | oui |
| 330kΩ | MFR-25FBF52-330K | Yageo | 3 | R2707, R3003, R3005 | oui |
| 100Ω | MFR-25FBF52-100R | Yageo | 2 | R1111, R2715 | oui |
| 10kΩ | 3296W-1-103LF | Bourns | 2 | R216, R3001 | oui |
| 1kΩ | 3296W-1-102LF | Bourns | 2 | R206, R304 | oui |
| 82kΩ | MFR-25FBF52-82K | Yageo | 2 | R3008, R3009 | oui |
| 0.03Ω 30W | MP930-0.030-5% | Caddock | 1 | R208 | oui |
| 0.05Ω 30W | MP930-0.050-1% | Caddock | 1 | R207 | oui |
| 0.05Ω 5W | 15FR050E | Ohmite | 1 | R2701 | oui |
| 1.5kΩ | MFR-25FBF52-1K5 | Yageo | 1 | R301 | oui |
| 1.8kΩ | MFR-25FBF52-1K8 | Yageo | 1 | R311 | oui |
| 12Ω 100W | MP9100-12.0-1% | Caddock | 1 | R2804 | oui (bornier ; résistance sur la paroi) |
| 18kΩ | MFR-25FBF52-18K | Yageo | 1 | R306 | oui |
| 1MΩ | MFR-25FBF52-1M | Yageo | 1 | R220 | oui |
| 2.2kΩ | MFR-25FBF52-2K2 | Yageo | 1 | R212 | oui |
| 330Ω | MFR-25FBF52-330R | Yageo | 1 | R402 | oui |
| **47kΩ** | **MFR-25FBF52-47K** | Yageo | 1 | **R205** (Chantier 16) | oui |
| 5Ω 100W | MP9100-5.00-1% | Caddock | 1 | R2709 | oui (bornier ; résistance sur la paroi) |
| 470Ω 1W | PR01000104700JR500 | Vishay | 1 | R401 | oui |
| 50A/75mV | — | — | 1 | R209 | non |
| 62kΩ | MFR-25FBF52-62K | Yageo | 1 | R3006 | oui |
| 68Ω | EP5W68RJ | TE Connectivity | 1 | R204 | oui |

**Non montées (DNP, Chantier 16) :** R201 (3,9 kΩ, MFR-25FBF52-3K9) et R202 (1,5 kΩ, MFR-25FBF52-1K5) — empreintes laissées vides (ancienne référence du LM3914N).

**Condensateurs**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| 100nF 50V | SR205C104KAR | KYOCERA AVX | 5 | C203, C204, C208, C210, C3001 | oui |
| 2.2µF 50V | FG24X7R1H225KRT06 | TDK | 3 | C205, C209, C401 | oui |
| 10nF 50V | C315C103K5R5TA | KEMET | 2 | C302, C303 | oui |
| 10µF 25V | FG26X7R1E106KRT06 | TDK | 2 | C202, C207 | oui |
| 4.7µF 63V | MKS4C044704D00KSSD | WIMA | 2 | C301, C2701 | oui |
| 10µF 50V | SR655C106KAR | KYOCERA AVX | 1 | C206 | oui |
| 330nF 50V | SR305C334KAR | KYOCERA AVX | 1 | C201 | oui |

**Fusibles et PTC**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| MF-R700 | MF-R700 | Bourns | 3 | F1601, F2001, F2401 | oui |
| Fusible 15A | 0314015.MXP + Schurter 0031.9163 | Littelfuse | 1 | F201 | non |
| Fusible 25A | 0314025.MXP + Schurter 0031.9163 | Littelfuse | 1 | F202 | non |
| MF-R160 | MF-R160 | Bourns | 1 | F2801 | oui |
| MF-R300 | MF-R300 | Bourns | 1 | F1201 | oui |
| MF-R800 | MF-R800 | Bourns | 1 | F801 | oui |

**Connecteurs**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| Mega-Fit 2x02 | 0768290004 | Molex | 4 | J202, J203, J204, J501 | oui |
| Mega-Fit 2x05 | 0768290010 | Molex | 2 | J101, J102 | oui |
| Batt. ext. 2P | SP2112/P2-1C | Weipu | 1 | P201 | non |
| Cavalier 12 AWG | — | — | 1 | JP201 | oui |
| Ecomate C016 10C012 000 2 | C016 10C012 000 2 | Amphenol | 1 | J103 | non |
| Ecomate C016 10G012 000 2 | C016 10G012 000 2 | Amphenol | 1 | J104 | non |
| IDC 2x07 | N3314-6302RB | 3M | 1 | J3202 | oui |
| IDC 2x13 | N3429-6302RB | 3M | 1 | J3201 | oui |
| IDC 2x17 | N3431-6302RB | 3M | 1 | J3203 | oui |
| L721AU | L721AU | Switchcraft | 1 | J401 | non |
| Mega-Fit 2x04 | 0768290008 | Molex | 1 | J201 | oui |
| Micro-Fit 3.0 1x02 | 43650-0216 | Molex | 1 | J205 | oui |
| Micro-Fit 3.0 1x05 | 43650-0516 | Molex | 1 | J206 | oui |
| Micro-Fit 3.0 1x06 | 43650-0616 | Molex | 1 | J402 | oui |

**Interrupteurs et thermostats**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| 82-4153.2000 | 82-4153.2000 | EAO | 6 | SW801, SW1201, SW1601, SW2001, SW2401, SW2801 | non |
| Thermostat 95°C NC | CS709525Y | Cantherm | 3 | TH1101, TH2701, TH2801 | oui |
| Cole Hersee 5592 | 5592 | Cole Hersee | 2 | SW201, SW501 | non |
| CKS1503 | CKS1503 | Lorlin | 1 | SW101 | non |
| Thermostat NO 15°C | CS701515Y | Cantherm | 1 | TH401 | non |

**Pack**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| 18650 Li-ion | INR-18650-P28A | Molicel | 3 | BT201, BT202, BT203 | non |
| PCM 3S 30A | PCM-L04S30-566 (CU-J881, produit #7758) | Batteryspace (AA Portable Power) | 1 | BMS201 | non |

**Divers**

| Valeur | Numéro de pièce | Fabricant | Qté | Références | Sur le PCB principal |
|---|---|---|---|---|---|
| Buzzer 5V | CMI-1295IC-0585T | Same Sky (CUI Devices) | 1 | BZ3101 | non |

**Carte de façade — pièces de `Facade_BOM.xlsx`** (propres au projet Façade, + D201) :

| Valeur | Numéro de pièce | Fabricant | Qté | Références |
|---|---|---|---|---|
| LM2901N | LM2901N | Texas Instruments | 3 | U3301, U3302, U3303 |
| TL431AILP | TL431AILP | Texas Instruments | 1 | U3304 |
| OSX10201-GYR1 | OSX10201-GYR1 | OptoSupply | 1 | D201 |
| Micro-Fit 3.0 1×3 | 43650-0316 (doré) | Molex | 7 | J3301, J3401-J3406 |
| Micro-Fit 3.0 1×5 | 43650-0516 (doré) | Molex | 1 | J3302 |
| Micro-Fit 3.0 1×6 | 43650-0616 (doré) | Molex | 1 | J3303 |
| 2.2µF 50V | FG24X7R1H225KRT06 | TDK | 1 | C3301 |
| 100nF 50V | SR205C104KAR | KYOCERA AVX | 3 | C3302, C3303, C3304 |
| 1kΩ | MFR-25FBF52-1K | Yageo | 11 | R3301, R3323-R3332 |
| 196Ω | MFR-25FBF52-196R | Yageo | 1 | R3302 |
| 66.5Ω | MFR-25FBF52-66R5 | Yageo | 9 | R3303-R3311 |
| 1.69kΩ | MFR-25FBF52-1K69 | Yageo | 1 | R3312 |
| 1MΩ | MFR-25FBF52-1M | Yageo | 10 | R3313-R3322 |
| 820Ω | MFR-25FBF52-820R | Yageo | 2 | R3501, R3503 |
| 1.2kΩ | MFR-25FBF52-1K2 | Yageo | 2 | R3502, R3504 |
| 270Ω | MFR-25FBF52-270R | Yageo | 1 | R3505 |
| IDC 2×13 / 2×07 / 2×17 | N3429-6302RB / N3314-6302RB / N3431-6302RB | 3M | 3 | J3201, J3202, J3203 (embases de la façade ; mêmes références que celles de la carte principale, une sur chaque carte) |

**À acheter, hors schéma** (liste détaillée et quantités : `Achats Et Soumissions\Pieces_Hors_Carte.xlsx`) :
- Porte-fusibles de panneau **Schurter FUS 0031.9163** (× 2) + fusibles Littelfuse 314 de rechange (2 × 15 A, 2 × 25 A).
- Sockets turned-pin : **17 × DIP-14** (14 carte principale + 3 façade U3301-U3303), 1 × DIP-18 (U202, reçoit le pont) (+ support DIP-20 pour D201 selon la hauteur).
- Boîtiers et contacts à sertir : Mega-Fit (J101, J102, J201-J204, J501) ; connecteur intermédiaire du pack Mega-Fit 2 × 3 fil-à-fil (105411-0106 + 171692-0106) ; Micro-Fit (J205, J206, J402, J3301-J3406 ; contacts dorés 43030-0008, boîtiers 43645) ; fiches de câble et contacts Ecomate (§3.4).
- 3 câbles plats IDC (connecteurs femelles 3M à loquets) ; faisceau 12 AWG pour la puissance ; bout de fil pour le pont U202.
- Câbles de test (SOOW 14/10 Ø ≈ 19,6 mm, prise et fiche 7 lames, pince au châssis, manchon en Y) ; adaptateurs 4 / 5 broches du commerce (CURT) ; câble des pinces de batterie (fiche Weipu SP2110/S2II-1N(U), SJOOW 12/2, 2 pinces ≥ 50 A).
- Module voltmètre/ampèremètre 50 A (× 2) ; **chargeur intelligent Power Portable 11,1 V** (12,6 V, 1,8 A, fiche 5,5 × 2,1 mm à centre positif, branchée directement dans J401).
- Supports de voyant **Broadcom HLMP-0103** (× 17) ; bouton moleté pour SW101 (axe 6 mm) ; capuchons caoutchouc des leviers SW201 / SW501.
- Boîtier : plaques et cornières d'alu, **dissipateur Fischer SK 56 (300 mm, 100 mm de haut)**, kits Boyd 4880 (vis 4-40 × ½ po ; 15 TO-220 + 7 MP9100), bande Sil-Pad 400 (TO-220 seulement), isolant polyimide / Nomex ≥ 200 °C derrière les pattes des MP9100, fil silicone ou PTFE 200 °C (20 fils vers les borniers) + rondelles épaulées, pâte thermique, entretoises M3 × 30 (× 9) et **M3 × 12 (× 9)**, vis M3 × 6 fraisées DIN 965 (× 12 + trappe et plateau), vis M3 bombées (× 16 + 2 pour H8 / H9), rondelles d'étanchéité Ecomate (× 8), joints, colle structurale, silicone RTV à cuisson neutre, scelle-filets.

---

## Annexe B — Anciennes et nouvelles références (extrait)

Table complète : `Reannotation_v1.xlsx` (onglets Pages / Plages / Correspondance). Règle : **n° de page × 100 + rang**, de gauche à droite puis de haut en bas ; préfixes corrigés (LED → D, thermostats → TH, VR → R, BMS3s1 → BMS201).

| Ancienne | Nouvelle | | Ancienne | Nouvelle |
|---|---|---|---|---|
| J3 / J4 | J101 / J102 | | U1 / Q1 / C1 | U203 / Q201 / C205 |
| J16 / J17 | J103 / J104 | | U6 / U17 / U16 | U201 / U202 / U204 |
| SW9 | SW101 | | Q64 / Q65 | Q202 / Q203 |
| R235-R241, R252, R308, R309 | R101-R110 | | Q55 / Q84 | Q204 / Q207 |
| SW1 / SW2 | SW201 / SW501 | | R221 / R289 | R208 / R207 |
| JP1 | JP201 | | R242 | R209 |
| P1 / J2 | P201 / J202 | | D182 / D152 / D180 | D202 / D203 / D204 |
| F1 / F8 | F201 / F202 | | C14 / C15 / C16 | C303 / C302 / C209 |
| BT1-BT3 / BMS3s1 | BT201-BT203 / BMS201 | | VR1 / VR2 | R206 / R304 |
| J1 / J15 / J10 / J11 | J206 / J205 / J203 / J204 | | LED1 / LED2 / D147 | D2701 / D301 / D1101 |
| J5 / J6 | J201 / J501 | | D154 / D155 / D156 / D158 | D3101 / D3102 / D3103 / D3104 |
| J7 / J8 / J9 | J3202 / J3203 / J3201 | | BZ1 | BZ3101 |
| J12 / J13 / SW12 / D150 | J402 / J401 / TH401 / D401 | | TH1 / SW10 / SW11 | TH1101 / TH2701 / TH2801 |
| U18 / Q3 / C13 | U401 / Q401 / C401 | | D25 | D201 |
| J20-J25 / J26-J28 | J3401-J3406 / J3303, J3302, J3301 | | R315-R319 | R3501-R3505 |

Les pièces du bloc jauge (U3301-U3304, R3301-R3332, C3301-C3304, Chantier 16) n'ont pas d'ancienne référence.

---

## Annexe C — Notes pour le livret d'instructions

Livrets Word : `Document Technique Et Instructions\Livret_Instructions.docx` et `Livret_Technique.docx` ; ajouts sur les câbles à intégrer : `Ajout_Livret_Instructions_Cables.docx`, `Ajout_Livret_Technique_Cables.docx` (15 nov.).

- **Recharge :** ne pas recharger sous 0 °C ; DEL **COLD** allumée = pack trop froid : rentrer l'appareil au chaud, la recharge reprend seule (si le chargeur reste sur « plein », le débrancher et le rebrancher — à confirmer au banc). Utiliser le chargeur fourni (Power Portable 12,6 V, 1,8 A), **fiche branchée directement dans la prise RECHARGE** ; sérigraphie « 12,6 V ≥ 0 °C ».
- **Fusibles :** FUSE EXT 15 A et FUSE INT 25 A, accessibles de l'extérieur (capuchon à dévisser à la main) ; fusibles céramique rapides **6,3 × 32 mm** (Littelfuse 314) — ne jamais les remplacer par un calibre plus fort.
- **Pack interne :** se retire par la trappe sous l'appareil (6 vis), en débranchant le connecteur intermédiaire ; les cartes ne sont pas touchées.
- **Chaleur :** après de longs tests en VEHICLE, les ailettes du dissipateur arrière peuvent atteindre ~90 °C : ne pas toucher. Coupure automatique de BRAKE et AUX en surchauffe (voyant ambre).
- **Voltmètre au froid :** affichage possiblement lent ou imprécis.
- **Jauge du pack :** 10 segments, de ≈ 9,3 V (1 segment) à ≈ 12,6 V (10 segments) ; les 2 segments rouges = pack faible, recharger. Réglage du segment 10 par R206 (livret technique). La jauge reste lisible au froid.
- **SOURCE / MODE :** si le mode se comporte bizarrement après un long entreposage, manœuvrer les interrupteurs quelques fois (nettoyage des contacts) ; si ça persiste, appliquer la réserve R506 (§6.3).
- **Sur pile interne :** les ampoules éclairent moins (≈ 10 V à 8 A, ≈ 9 V à 12 A) ; voyant EXT BATT REQUIRED au-delà de ~12 A → batterie externe.
- **Câbles :** brancher le câble VEHICLE sur la prise VEHICLE (inscription bleue) et le câble TRAILER sur la prise TRAILER (inscription orange) ; pince au châssis sur un point de masse propre ; prises 4 et 5 broches par les adaptateurs du commerce.
- **Mode VEHICLE :** le voyant AUX reste vert ~1,5 s après la mise sous tension (étireur) : normal. Le voyant LEFT / RIGHT alterne vert / violet au rythme du clignotant : normal ; un rythme rapide indique une ampoule grillée sur le véhicule.
- **Mode TRAILER, ampoule grillée sans aller derrière la remorque :** l'ampèremètre lit tout le courant tiré de la source (shunt R209). Noter le courant bouton relâché (consommation de l'appareil), puis enfoncer **un seul** bouton : la différence = courant des feux de ce canal. Un courant plus bas que d'habitude (ou que l'autre côté, LEFT contre RIGHT) = une ampoule grillée parmi plusieurs, même si le voyant reste vert. Noter les courants normaux de chaque remorque (fiche à la fin du livret).
- **Démontage de la façade :** repérer les 7 fiches Micro-Fit 1×3 (interchangeables) avant de les débrancher (`Livre_Instructions.md`) ; la carte de façade tient par **9 vis** (H1-H9).
- **BRAKE en TRAILER :** bouton bref (§5.2). **Courant d'un canal :** lecture − I₀ (§7.4). **Aimant manquant :** §7.5.4. **0 V en position BRAKE :** §7.4.

---

## Journal des versions

| Version | Date | Contenu principal |
|---|---|---|
| 22.0 | Août 2026 | Canal_TAIL fermé |
| 23.0 | 16 août 2026 | VEHICLE_LEFT validé |
| *(24, 25)* | — | N'existent pas (erreur de numérotation) |
| 26.0 | 18 sept. 2026 | Jauge fermée |
| 27.0 | 20 sept. 2026 | Bloc_Masse, Alarmes/Buzzer, bibliothèques, R9 proposée (adoptée en v31) |
| 28.0 | 7 oct. 2026 | Chantiers 1, 3, 4 : RL ~1 A, voltmètre, canal AUX ; anomalies A1/A2/A6 |
| 29.0 | 9-10 oct. 2026 | Chantier 5 : A1/A2/A6 fermées ; mesure TRAILER par capteur PNP ; TVS P6KE39A |
| 30.0 | 12 oct. 2026 | Chantiers 6 et 7 : alimentation refaite (A7, A8), BATT. EXT., mesure de masse par pince |
| 30.1 | 13 oct. 2026 | Revue complète (B1-B13) |
| 31.0 | 7 nov. 2026 | Chantiers 8 à 11 et revue par simulation intégrés ; carte de façade ; Ecomate, Mega-Fit, Cole Hersee, EAO ; voyants RGB uniformes ; tenue au froid ; recharge bloquée à froid ; JP201 ; renommage ; réannotation par page. ERC 0/0. 670 composants |
| 31.1 | 8 nov. 2026 | Décisions sans changement au schéma : R9 adoptée ; préfixe R ; aucun capuchon ; P201 = Weipu SP21 ; pas d'étireur sur LEFT/RIGHT ; point 16 ; prochain lot décidé |
| *(mise à jour)* | 3 déc. 2026 | `DT_v31_Mise_a_jour_2026-12-03` : Annexe A seule (remplacée par la v32 le jour même) |
| 32.0 | 3 déc. 2026 | Chantiers 12 à 15 intégrés : boîtier en plaques d'alu (Fusion), dissipateur SK 56 à l'arrière, 15 TO-220 à travers la paroi, pack sur trappe, bande arrière (prises + fusibles) ; carte principale 4 couches 300,3 × 276,2 mm DRC 0/0 ; carte de façade v2 DRC 0/0 ; câbles externes et numérotation 7 lames corrigée ; fusibles Littelfuse 314 + Schurter FUS ; J401 L721AU et chargeur Power Portable ; supports HLMP-0103 ; fabricant et MPN pour toutes les pièces (R105/R107 ½ W, R311 ¼ W, Micro-Fit dorés) ; ERC 0/0 ; demande de soumission prête (ODB++, 5 + 5). Points ouverts renumérotés et complétés (17-24) |
| 32.1 | 4 déc. 2026 | Résistances de charge : 7 × Caddock MP9100 (TO-247) sur la paroi arrière au lieu des TE HSA25 / HSA50 (sans place dans le boîtier) ; R2709 4,7 → 5 Ω ; isolant derrière les pattes et fils 200 °C ; point 19 fermé ; évent : aucun sur le prototype (point 20 fermé) |
| **33.0** | **4 déc. 2026** | **Chantier 16 : jauge à 3 × LM2901N + TL431 sur la carte de façade v3 (280 × 185 mm, H8 / H9, DRC 0/0, Gerbers + ODB++ v3) ; carte principale sans changement de cuivre (R205 47 kΩ, R201 / R202 DNP, U202 = pont Aries 18-600-10) ; J3201.17 = `Facade_Signal_Jauge` ; tenue au froid complétée ; nomenclatures principale et façade (nouvelle) vérifiées contre les schémas ; demande de soumission v3 ; points 16 et 23 mis à jour, points 25-28 ajoutés** |

---

*Ce document constitue une base de conception. Une revue par un ingénieur électronicien qualifié est recommandée avant de brancher un prototype sur un véhicule réel.*
