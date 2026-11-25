Servicio 3: ACCESO REMOTO Y TRANSFERENCIA BIDIRECCIONAL
Implementamos el servicio de administracion remota OpenSSH sobre un puerto personalizado 2222 permitiendo la transferencia bidireccional de archivos.
Antes de realizar cambios sobre SSH generamos una copia de seguridad:
**cp -p /etc/ssh/sshd_config /root/backups_interciclo/**
**sshd_config.bak**
**ls -l /root/backups_interciclo/**

<img width="747" height="157" alt="image" src="https://github.com/user-attachments/assets/0376484f-2fe8-4a45-8220-0a82d5417020" />

Cambiamos el puerto por defecto 22 al puerto personalizado 2222
**nano /etc/ssh/sshd_config**
**Port 2222**

<img width="817" height="435" alt="image" src="https://github.com/user-attachments/assets/cf82889a-32ef-4d0d-876b-2290210b7ec3" />

Por defecto el socket esta deshabilitado en CentOS10 para evitar que retuviera el puerto 22 y habilitamos el demonio ssh.service desde el puerto 2222:

**systemctl disable --now sshd.socket**
**systemctl enable --now sshd.service**
**systemctl restart sshd**
**ss -tulpn | grep 2222**

<img width="748" height="91" alt="image" src="https://github.com/user-attachments/assets/ef185282-92aa-408b-a80b-b06345c044f4" />

Luego de que se permitiera el trafico entrante por el puerto 2222 permanentemente:
**firewall-cmd --add-port=2222/tcp --permanent**
**firewall-cmd --reload**
**firewall-cmd --list-all**

<img width="415" height="285" alt="image" src="https://github.com/user-attachments/assets/cb588f90-65c3-4f31-8409-f22165d855a5" />

Desde Windows establecemos la sesión remota hacia el servidor y lo verificamos:
**ssh -p 2222 mike@nupis.lab**

<img width="502" height="327" alt="image" src="https://github.com/user-attachments/assets/4216c061-5f81-4b4e-9759-c0a5b8e426cc" />

Validamos la tranferencia bidireccional con SCP:
**Creación y subida del archivo (Cliente Windows -> Servidor CentOS)**
**echo "Prueba SCP Parejas - Michael Nupis y Jose Orellana" > subida_parejas.txt**
**scp -P 2222 subida_parejas.txt mike@nupis.lab:/home/mike/**

**Descarga y verificación de contenido (Servidor CentOS -> Cliente Windows)**
**scp -P 2222 mike@nupis.lab:/home/mike/subida_parejas.txt ./descarga_parejas.txt**
**type descarga_parejas.txt**

<img width="750" height="198" alt="image" src="https://github.com/user-attachments/assets/e87b715e-6434-425f-b5a4-e63882df22a2" />

<img width="751" height="455" alt="image" src="https://github.com/user-attachments/assets/f38dda1e-ad64-435f-a007-fba43d2ce13d" />

