Servicio 02: SERVIDOR WEB APACHE
Desplegamos el servicio web en CentOS10 para alojar una interfaz web donde se muestre la pagina "NupisSteream Lab" y bajo las politicas de seguridad obligatorias.
 Antes de modificar algo del sistema instalamos el aquete "httpd" y generamos copias de seguridad:
**dnf install -y httpd**
**cp -p /etc/httpd/conf/httpd.conf /root/backups_interciclo/httpd.conf.bak**
**cp -p /etc/httpd/conf.d/welcome.conf /root/backups_interciclo/welcome.conf.bak**
**ls -l /root/backups_interciclo/**

Creamos la interfaz web personalizada.
Reemplazamos el contenido por defecto del directorio raiz con nuestra interfaz "NupisStream Lab" con los nombres de los integrates del grupo:
**/var/www/html/index.html**
**nano /var/www/html/index.html**

<img width="782" height="462" alt="image" src="https://github.com/user-attachments/assets/f9629998-a8af-43b3-bc21-7b47e9f20849" />

<img width="547" height="258" alt="image" src="https://github.com/user-attachments/assets/b73ca1cd-5440-4fde-86ff-5d30d487a14c" />

Habilitamos el servicio y la apertura del puerto http.
Iniciamos el demonio httpd en el arranque del sistema y permitimos el trafico HTTP:
**systemctl enable --now httpd**
**systemctl status httpd --no-pager**
**firewall-cmd --add-service=http --permanent**
**firewall-cmd --reload**
**firewall-cmd --list-all**

<img width="698" height="408" alt="image" src="https://github.com/user-attachments/assets/63f0c118-1f12-4ace-a17f-f6ac71321323" />

Damos permisos de directorio, con SELinux asignamos la propiedad al usuario apache:
**chown -R apache:apache /var/www/html/**
**chmod -R 755 /var/www/html/**
**restorecon -Rv /var/www/html/**
**getenforce**

<img width="732" height="163" alt="image" src="https://github.com/user-attachments/assets/6e69111c-2a00-4484-a485-2e215043acad" />

Validamos el acceso mediante el nombre de dominio desde el equipo anfitrión, en este caso Windows:
**192.168.0.106   www.nupis.lab   nupis.lab**

<img width="492" height="322" alt="image" src="https://github.com/user-attachments/assets/aad442b2-b784-4458-a415-3909c4927418" />

<img width="692" height="418" alt="image" src="https://github.com/user-attachments/assets/d9045513-bf6b-4797-97f9-743218723ab4" />








