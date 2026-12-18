Il y'a yb faux shell qui simule une session flag00 (/opt/snowcrash/level00/hiro)
Mmais le flag est stocké en dur dans la section .flag_data du binaire, lisible car le groupe level00 a le droit de lecture sur hiro.

objdump -s -j .flag_data /opt/snowcrash/level00/hiro