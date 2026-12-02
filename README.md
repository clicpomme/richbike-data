# richbike-data
Rich Bike - Données JSON

Ce repo contient les données de composants vélo pour l'onglet Spécifications du site Rich Bike.

## 📦 Fichiers

- shimano.json - 59 entrées (groupes route, gravel, VTT, CUES + chaînes seules)
- sram.json - 41 entrées (AXS E1/D2/D1, XPLR 13v, Eagle Transmission, Eagle, 11v)
- microshift.json - 14 groupes (catalogue 2025)
- sunrace.json - 24 entrées (groupe MZ, cassettes)
- kmc.json - 34 chaînes (catalogue 2025-2026)
- campagnolo.json - 4 groupes 13 vitesses (Super Record 13, Record 13, Ekar, Ekar GT)
- campagnolo.json - 4 groupes 13 vitesses (Super Record 13, Record 13, Ekar, Ekar GT)

Dernière mise à jour: décembre 2026 (v10.0). Sources: catalogue SHIMANO Genuine Parts 2026, catalogue microSHIFT 2025, catalogue KMC 2025-2026, fiches SRAM et SunRace.

## 🔄 Mise à jour

1. Cliquer sur le fichier JSON à modifier (ex: sram.json)
2. Cliquer sur l'icône ✏️ (Edit)
3. Modifier le JSON
4. Cliquer sur "Commit changes"
5. Augmenter le numéro `?v=` (actuellement 10.1) dans le HTML (fonction `loadComponentsData`) pour forcer le rechargement

## ⚠️ Important

- Le repo DOIT être PUBLIC pour que le site puisse charger les données
- Les fichiers doivent être du JSON valide
- Ne pas supprimer les fichiers
- Une entrée n'apparaît dans le site que si elle contient au moins un des composants ci-dessous

## 📊 Structure des données

Chaque entrée contient `speeds` (nombre) et un ou plusieurs composants:

| Clé | Composant | Champs utilisés |
|---|---|---|
| crank | Pédalier | partNumber, chainrings[], bcd, cranklengths[], weight |
| cassette | Cassette | partNumber, options[], weight, technology, freehubType |
| bb | Boîtier de pédalier | partNumber, standard, axle, weight |
| chain | Chaîne | partNumber, links, weight, technology, compatibility{} |
| rdRear | Dérailleur arrière | partNumber, cageLength, maxCassette, capacity{max, maxCassette, minCassette}, weight, type |
| rdFront | Dérailleur avant | partNumber, mounting, capacity, chainrings, weight |
| shifters | Manettes | partNumber, type, speed, weight |
| brakes | Freins | partNumber, type, mounting, pads, rotor, weight |

Champ optionnel `note` sur tout composant: affiché sous la fiche (📝 Note).
Un champ absent s'affiche « N/A ».

## 🔗 Utilisé par

Rich Bike - Portail Technicien Vélo
