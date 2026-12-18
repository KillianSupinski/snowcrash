# Level09 — da5id : secret codé en dur dans un binaire SUID

## Vulnérabilité
/opt/snowcrash/level09/da5id (SUID flag09) attend un <token>, le valide, puis lit
/home/flag09/.flag et l'affiche ("Flag: %s"). Le token attendu est codé EN DUR
dans le binaire ("Iheartpwnage"), visible via `strings` car le binaire est lisible
(groupe da5id). De plus, la vérif octet par octet affiche "rejected at byte N" =
oracle de préfixe (aurait permis de reconstruire le token byte-by-byte).

## Étapes
1. id -> groupe da5id ; README "Da5id saw something he shouldn't have".
2. ls -l /opt/snowcrash/level09/ -> da5id (-r-sr-x--- flag09 da5id, lisible).
3. strings da5id -> "Iheartpwnage", "/home/flag09/.flag", "Flag: %s".
4. da5id Iheartpwnage -> TOKEN ACCEPTED -> flag.