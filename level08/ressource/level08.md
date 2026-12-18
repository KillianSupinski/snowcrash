# Level08 — blacksun : bypass d'authentification (erreur de logique d'état)

## Vulnérabilité
Le daemon blacksun (service systemd, User=flag08) écoute sur la socket Unix
/run/blacksun/blacksun.sock (groupe blacksun, accessible par level08). Protocole
binaire à machine d'états INIT -> AUTH -> ADMIN. La macro de contrôle d'état est
buguée pour ADMIN :
    CHECK_STATE(ctx, STATE_ADMIN) => (ctx->state >= STATE_AUTH)   // au lieu de == STATE_ADMIN
Or STATE_AUTH (1) est atteint dès un CMD_HELLO valide, AVANT la vérification du
mot de passe. Donc CMD_ADMIN passe avec state=AUTH : on saute CMD_AUTH et on fait
lire /home/flag08/.flag au daemon (qui tourne en flag08).

## Enumération
1. `id` -> groupe blacksun ; `systemctl cat blacksun` -> daemon User=flag08,
   RuntimeDirectory=blacksun (0770) -> socket accessible via le groupe.
2. `ls -la /run/blacksun/` -> blacksun.sock (srw-rw---- flag08 blacksun).
3. `ls -l /opt/snowcrash/level08/` -> blacksun.c lisible (root:level08, 640).
4. Lecture du source -> bug dans CHECK_STATE (>= au lieu de ==).

## Protocole
En-tête 8 o : byte0 = bits version(3)|state(2)<<3|cmd(3)<<5 ; length uint32 LE ;
checksum uint16 LE (XOR-16 sur payload) ; +1 octet padding ; puis payload.
- HELLO : cmd=0, payload = magic 0xDEAD (2 o LE).
- ADMIN : cmd=2, sans payload.

## Exploit (voir ex08.py)
Connexion à la socket -> envoi HELLO (magic) -> state=AUTH -> envoi ADMIN
(sans AUTH) -> le daemon renvoie "ACCESS GRANTED\nFLAG=...".
    python3 /tmp/ex08.py