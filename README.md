# Ejercicio elaborado por Mariano Codutti Alarcón

ACLARACIÓN IMPORTANTE: Estas máquinas virtuales se realizaron utilizando Virt-Manager con QEMU/KVM en lugar de VirtualBox.

1_
Las máquinas virtuales utilizan un modo de red "Solo Anfitrión" (Host-Only).

![Configuración de red Host-Only en VM de Ubuntu](capturas/ubuntu/red.png)
![Configuración de red Host-Only en VM de Windows](capturas/windows/red.png)

2_
Esta decisión es debido a que las máquinas virtuales no necesitan acceso a Internet para esta primera prueba, pero si es conveniente verificar la conectividad entre ellas y con el equipo anfitrión.
Este modo permite establecer una red privada y aislada de la red física, en el cual las máquinas pueden disponer de direcciones IP y comunicarse entre sí, permitiendo comprobar la conectividad mediante herramientas como "ping".
El modo "Puente" no se utilizó porque esta conectaría las máquinas directamente a la red física mediante el adaptador del equipo anfitrión, pero para los objetivos de estas máquinas esto no es necesario.

3_
Se creó una snapshot de la instalación limpia para cada máquina, así se puede disponer de un punto de restauración previo a realizar modificaciones dentro de estas.

![Snapshot de instalación limpia de Ubuntu](capturas/ubuntu/snapshot.png)
![Snapshot de instalación limpia de Windows](capturas/windows/snapshot.png)