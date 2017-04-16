# Come contribuire

Per contribuire, clonate questa repo sul vostro computer e modificate i file HTML (__non__ il documento Latex!).

Una volta modificato il file (o i file) a cui volevate contribuire, aprite un terminale UNIX e recatevi nella directory `tex` della repo ([qui](https://github.com/FIUP/sweki/tree/master/tex), per intenderci). Da qui, eseguite `./maketex.sh`: questo script scorre i file HTML e li trasforma in Latex (tramite un template XSL), dopodiché viene generato il file `sweki.pdf`.

Dopo aver eseguito lo script, fate un commit con i file che avete modificato e pushate le modifiche in questa repo.

Ad esempio, per modificare il file `03_ciclovita.html`:

    git clone https://github.com/FIUP/sweki.git
    cd sweki
    nano 03_ciclovita.html
    cd tex
    ./maketex.sh
    cd ..
    git status
    git commit -am "ampliato 03_ciclovita.html"
    git push