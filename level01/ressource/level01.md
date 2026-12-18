Le flag est codé en dur dans l’argument ExecStart du service gargoyle. Il fuit par deux canaux : (1) le fichier unit world-readable (systemctl cat / ls -l), (2) les arguments du processus, argv étant world-readable (/proc/853/cmdline, ps aux).

systemctl cat gargoyle

cat /proc/853/cmdline