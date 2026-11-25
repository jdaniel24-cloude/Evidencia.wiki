Problema 1: Al editar /etc/named.conf quedaron líneas residuales de un bloque comentado al final del archivo (llaves de cierre sueltas), lo que habría provocado un error de sintaxis al arrancar named.
Solución: Se depuró el bloque residual antes de declarar la zona nupis.lab y se validó con named-checkconf y named-checkzone (obteniendo resultado OK con serial 2026112001).

<img width="612" height="463" alt="image" src="https://github.com/user-attachments/assets/4a0237dd-8055-46af-9eb1-af4ecccebe19" />

Problema 2: Al editar /var/www/html/index.html y el archivo hosts en Windows, se verificó que hosts se guardara sin extensión .txt
Solución: Usando Bloc de notas como Administrador y que el selector global CSS en index.html utilizara * correctamente, logrando el renderizado limpio y sin bloqueos de SELinux ni firewall. 

Problema 3: El puerto 2222/TCP aún no había sido agregado a las reglas activas de firewalld y sshd no había sido reiniciado tras el cambio en sshd_config.
Solución: Se registró 2222/TCP en SELinux (semanage port), se habilitó el puerto con firewall-cmd --add-port=2222/tcp --permanent && firewall-cmd --reload y se reinició sshd.service, restableciendo la conectividad de inmediato.

<img width="751" height="252" alt="image" src="https://github.com/user-attachments/assets/fd71e910-5f3d-4dfd-bcd8-19d234ce047d" />



