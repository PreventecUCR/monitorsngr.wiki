# Instalación de máquina virtual en Windows 10

1. Instalar [Virtualbox](https://www.virtualbox.org/wiki/Downloads) y [Vagrant](https://www.vagrantup.com/downloads.html).
1. Descargar [Drupal VM](https://www.drupalvm.com/), ya sea usando el enlace directo en la página o bien clonando el repositorio de Github. En el caso de descargarlo directamente, descomprimir el archivo `zip` en alguna ubicación conocida.
1. Instalar los plugins de vagrant `hostupdater` y `auto_network` usando terminal de [Windows PowerShell](https://technet.microsoft.com/es-es/library/dn425048.aspx):

        vagrant plugin install vagrant-hostsupdater
        vagrant plugin install vagrant-auto_network

1. Descargar el archivo https://gist.github.com/rigoucr/9dbb29bbeca6729887729cd64a0be57c y copiarlo dentro de la carpeta de Drupal VM con el nombre `config.yml`, asegurese de que realmente el archivo se guarde como .yml

1. Editar `config.yml` y cambiar la línea 26 para indicar la carpeta compartida con la máquina virtual en la que se colocará la instalación de drupal de monitorsngr:

        - local_path: ~/development/drupalvm-sites

1. En una terminal Windows PowerShell, desde la carpeta de Drupal VM, ejecutar el siguiente comando:

        vagrant up

   Este comando instalará la máquina virtual con el sistema operativo, apache, php, PostgreSQL y todos los demás requerimientos para correr el sitio.

1. Una vez que el comando anterior finalice sin errores, descargar un dump de la base de la base de datos y colocarlo en la carpeta compartida con la máquina virtual (`~/development/drupalvm-sites` por default).
1. Ingresar a la máquina virtual por ssh, en otras plataformas el comando "vagrant ssh" realiza la conexión, pero en Windows 10 es necesario utilizar otro sofware para realizar la conexión ssh, usaremos [PUTTY](http://www.putty.org/), ejecutando el siguiente comando desde la carpeta de Drupal VM se muestran las credenciales para la conexión:

        vagrant ssh-config

1. Ingresar con PUTTY a la máquina virtual por ssh, con las credenciales que se obtuvieron en el paso anterior, comúnmente: 

        IP Address: 127.0.0.1
        Port: 2222
        User: vagrant
        Password: vagrant

1. Cambiar al directorio compartido dentro de la máquina virtual:

        cd /var/www/drupalvm

1. Importar la base de datos con el siguiente comando:

        sudo -u postgres psql monitorsngr < dump.sql

   donde `dump.sql` es el archivo copiado en el punto anterior.

1. En la raiz del sitio (cd /var/www/drupalvm, dentro de la carpeta del sitio drupal) ejecute los siguientes comandos de drush

        drush updb -y; drush master-scope local; drush master-execute -y; drush fra -y; drush cc all


1. Cierre la sesión ssh en la máquina virtual atraves de PUTTY con `exit`.
1. Ingrese desde la terminal al directorio compartido (`~/development/drupalvm-sites` por default) y clone la instalación de drupal:
        
        git clone https://github.com/PreventecUCR/monitorsngr.git

    Una vez clonado el repositorio vaya dentro de la carpeta del Drupal y diríjase a `sites/default` ahí deberá encontrar el archivo `default.settings.local.inc`. Realice una copia de este y péguelo en la misma ubicación pero con el nombre `settings.local.inc`. En este archivo se colocarán las credenciales de la base de datos. **Nunca agregar credenciales directamente en el settings.php.**

1. Abra en navegador e ingrese a http://monitorsngr.dev/. Deberá ver el sitio web de Monitor SNGR.

1. Detener la maquina pero mantener los cambios que hemos hecho (Para que al apagar Windows se cierren las conexiones de la maquina virtual de manera correcta)

         vagrant halt 
