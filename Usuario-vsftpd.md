Crear un usuario solo para archivos para que no se refleje en la interfase de usuarios con los siguientes comandos:
sudo useradd -m -s /usr/sbin/nologin usuarioftp para crear un usuario sin acceso al sistema.
sudo passwd usuarioftp para Asignar contraseña.
sudo nano /etc/pam.d/vsftpd Configurar PAM en caso de tenerla para permitir usuarios sin Shell.
sudo nano /etc/vsftpd.conf Asignar ejecutamiento y reiniciar para que cargue el sistema.



