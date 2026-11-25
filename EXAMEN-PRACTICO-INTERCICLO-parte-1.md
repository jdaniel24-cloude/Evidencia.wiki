Parte 1: Preparacion del entorno base y gestion de respaldos:
Accedemos como super usuario, configuramos el nombre de host de servidor y por ultimo verificamos la direccion IP con su conectividad externa.
**sudo -i**
**hostnamectl set-hostname srv-nupis**
**ip -4 addr show**
**ping -c 4 8.8.8.8**

<img width="755" height="527" alt="image" src="https://github.com/user-attachments/assets/55b4b1be-6a9c-42ed-8c10-80206569b508" />

Creamos la carpeta centralizada de respaldo obligatorio:
**mkdir -p /root/backups_interciclo**

<img width="818" height="77" alt="image" src="https://github.com/user-attachments/assets/a669b23b-4914-408b-9f02-6b8e6879ff98" />

