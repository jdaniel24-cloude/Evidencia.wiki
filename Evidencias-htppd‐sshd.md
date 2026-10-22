Cambio de puerto SSH2222

1.Se busca la linea que dice port 22.
sudo nano /etc/ssh/sshd_config
2.Se borra el simbolo y se cambia el numero 22 por el numero del nuevo puerto, en nuestro caso 2222.
Port 2222
3.Guarda los cambios y cierra el editor
sudo ufw allow 2222/tcp
sudo systemctl restart sshd
<img width="694" height="555" alt="image" src="https://github.com/user-attachments/assets/9c941555-9e2a-4b99-a3df-17062a929cff" />
<img width="886" height="553" alt="image" src="https://github.com/user-attachments/assets/155d4f65-bd3f-474c-9218-9b670215b87d" />

HTTPD Servidor web
1. Se instala e inicia el servidor web (HTTPD).
sudo dnf install -y httpd
sudo systemctl enable --now httpd
2.Se crea una pagina de prueba.
echo "<h1>PAGE TEST</h1>
3.Se abre el puerto en el firewall y lo recargamos.
sudo firewall-cmd permanent --add-service
sudo firewall-cmd reload
4.Se verifica que el servidor este activo.
sudo systemctl status httpd
<img width="886" height="463" alt="image" src="https://github.com/user-attachments/assets/9a283e11-d259-4010-bdbd-115488aea4e6" />
<img width="565" height="475" alt="image" src="https://github.com/user-attachments/assets/e9165313-ee51-46f3-b03b-4e994adf714e" />
<img width="886" height="441" alt="image" src="https://github.com/user-attachments/assets/bb7c1da2-b035-4bac-a450-d063e0f8345d" />

VSFTPD Servidor FT
1.Instalar e iniciar el servicio VSFTPD
sudo dnf install -y vsftpd
sudo systemctl status vsftpd
active
2.Abrir el servicio FTP en el Firewall y recargar
sudo fire-cdm --permanent --add-service
sudo firewall-cmd --reload
3.Damos los permisos en SELinux para el acceso de usuarios.
sudo setsebool -P ftpd_full_access 1
<img width="886" height="462" alt="image" src="https://github.com/user-attachments/assets/6b244873-f8dd-4434-bae6-345dae7a9198" />
<img width="886" height="451" alt="image" src="https://github.com/user-attachments/assets/7ce33499-16f5-4ace-864e-869f40ef4824" />
<img width="886" height="446" alt="image" src="https://github.com/user-attachments/assets/3fd9358f-1424-4c38-ab2f-a37c3082bb18" />
<img width="962" height="495" alt="image" src="https://github.com/user-attachments/assets/0bd7b2f2-d9a5-4758-8189-051d907204b8" />
<img width="947" height="750" alt="image" src="https://github.com/user-attachments/assets/7ffd1a8c-b166-42dd-bc63-2fc6f73ef4a2" />






