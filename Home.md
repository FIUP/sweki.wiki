# Come contribuire

Per contribuire, modificate i file HTML (__non__ il documento Latex!).

Una volta modificato il file (o i file) a cui volevate contribuire, aprite un terminale UNIX e recatevi nella directory `tex` della repo ([qui](https://github.com/FIUP/sweki/tree/master/tex), per intenderci). Da qui, eseguite `./maketex.sh` (script di shell): questo script scorre i file HTML e li trasforma in Latex (tramite un template XSL), dopodiché viene generato il file `sweki.pdf`.

Dopo aver eseguito lo script, fate un commit con i file che avete modificato e pushate le modifiche in questa repo.