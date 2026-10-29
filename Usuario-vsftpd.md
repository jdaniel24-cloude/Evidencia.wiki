Crear un usuario solo para archivos para que no se refleje en la interfase de usuarios con los siguientes comandos:
sudo useradd -m -s /usr/sbin/nologin usuarioftp para crear un usuario sin acceso al sistema.
sudo passwd usuarioftp para Asignar contraseña.
sudo nano /etc/pam.d/vsftpd Configurar PAM en caso de tenerla para permitir usuarios sin Shell.
sudo nano /etc/vsftpd.conf Asignar ejecutamiento y reiniciar para ejecutar los sistemas.
<img width="632" height="327" alt="image" src="https://github.com/user-attachments/assets/bd4caabd-5247-4278-a8f3-e2218e29b0d3" />


