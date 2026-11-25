Servicio 01 - SERVIDOR DNS CON BIND
Implementamos un servidor de nombres de dominio autoritativo mediante BIND en nuestra maquina virtual para poder resolver internamente el dominio nupis.lab.
Instalamos paquetes de respaldo previo:
**dnf install -y bind bind-utils**
**cp -p /etc/named.conf /root/backups_interciclo/named.conf.bak**
**ls -l /root/backups_interciclo/**

<img width="732" height="537" alt="image" src="https://github.com/user-attachments/assets/095f5d0c-5420-4ca6-bd76-b5048cb82b78" />

Editamos el archivo principal:
**nano /etc/named.conf**

<img width="805" height="512" alt="image" src="https://github.com/user-attachments/assets/6ca6388e-0a79-405d-affc-a80d0afdae0f" />

<img width="346" height="376" alt="image" src="https://github.com/user-attachments/assets/d210e2ec-eb7b-49b7-9479-99cec9cf5f1d" />

Como podemos ver el contenido a sido guardado en /var/named/nupis.lab.zone:

<img width="697" height="490" alt="image" src="https://github.com/user-attachments/assets/c1ae69c9-7a24-4da3-befc-93d1f90b760e" />

Luego de eso damos los permisos y validamos el arranque del servicio:
**chown root:named /var/named/nupis.lab.zone**
**chmod 640 /var/named/nupis.lab.zone**
**named-checkconf**
**named-checkzone nupis.lab /var/named/nupis.lab.zone**
**systemctl enable --now named**
**systemctl status named --no-pager**

<img width="822" height="443" alt="image" src="https://github.com/user-attachments/assets/4b639582-1cd2-4f4a-ab78-f0f74cbb39dd" />

Mantenemos SELinux en modo Enforcing y habilitamos el trafico DNS:
**firewall-cmd --add-service=dns --permanent**
**firewall-cmd --reload**
**firewall-cmd --list-all**
**getenforce**

<img width="691" height="425" alt="image" src="https://github.com/user-attachments/assets/9ad5ee0e-3ba9-461b-b030-1620510b9591" />

Validamos y Trobleshooting.
Realizamos pruebas de resolución desde CentOS10:
**dig @192.168.0.106 www.nupis.lab**

<img width="703" height="587" alt="image" src="https://github.com/user-attachments/assets/1e435d7d-9e3b-479e-88da-35bb62856c26" />

Probamos la resolución desde el cliente anfitrión: 
**nslookup www.nupis.lab 192.168.0.106**
**nslookup ssh.nupis.lab 192.168.0.106**

<img width="497" height="267" alt="image" src="https://github.com/user-attachments/assets/2b2ee885-6ac5-4c66-b02d-142f5ea19eac" />






 
