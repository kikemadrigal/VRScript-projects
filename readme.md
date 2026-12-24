# VRScript games

## Wulfgarl

<img src="games/Wulfgarl/Wulfgarl/docs/caratula.jpg" width="200">

Un extraño virus ha infectado a los animales..
Un dragón ha secuestrado a tu amada..
Coge las 3 llaves para abrir el candado y pasar de pantalla.

Para ver más detalles ve a: https://github.com/kikemadrigal/VRScript-projects/tree/main/games/Wulfgarl/Wulfgarl

[Vídeo](https://www.youtube.com/watch?v=9SSKmN3T6FQ&t=336s) | [Foro MSXVR](http://msxvr.es/doc/forum/viewtopic.php?t=851)



## Arkanoid

<img src="games/Arkandroid/Arkandroid/docs/caratula.jpg" width="200">

Es un juego para ([MSXVR](https://msxvr.com/)), en el que dispones de una nave con un espejo y una bola de energía que tiene que romper las barreras enemigas y luchar contra los enemigos que vayan apareciendo.

El enemigo intenta llegar al nuestro Sol de la vía láctea para destruirla.

Dispones de 10 bombas que se activan pulsando la tecla "Ctrl" y que eliminan todos los objetos que ves en panatalla (menos las rocas fijas y los jefes finales).

Ve acumulando escudos para que no te maten.

El juego consta de 3 fases de 5 pantallas cada 1 y un jefe final.

Para ver más detalles ve a: https://github.com/kikemadrigal/VRScript-projects/tree/main/games/Arkandroid/Arkandroid

[Vídeo](https://) 


## Lili the Cat

<img src="games/Lili the cat/docs/caratula.jpg"  width="200"> 

Juego en el que un gato tiene que coger la comida y cargarse a la población que pasa por debajo


Para ver más detalles ve a: https://github.com/kikemadrigal/VRScript-projects/tree/main/games/Lili%20the%20cat

[Vídeo](https://) 


## Demo: Navidad Gatuna

Escena navideña creada con VRScript: un árbol decorado y dos gatos animados.

Para ver el proyecto, ve a [scripts_and_demos/navidad-gatuna](scripts_and_demos/navidad-gatuna/readme.md).


# Entorno de desarrollo

1. Instala samba
   
   Abre OpenBox en tu MSXVR

   <img src="docs/samba1.PNG" width="400">

   Abre el terminal

   <img src="docs/samba2.PNG" width="400">

   Actualiza la fuente de los paquetes y los paquetes con "sudo apt-get update && sudo apt upgrade":

   <img src="docs/samba3.PNG" width="400">

   Instala samba con "sudo apt install samba"

    <img src="docs/samba4.PNG" width="400">

   Dirígete al directorio /etc/samba y abre el archivo smb.conf con nano, escribe "sudo nano /etc/samba/smb.conf" :

   Dentro del archivo smb.conf baja hasta abajo y agrega la siguiente linea:

    ```	
    [global]
    netbios name= MSXVR
    server string= The MSXVR file center
    workgroup = WORKGROUP

    [MSXVR]
    path =/mnt/usb_1
    comment = No comment
    browsable = yes
    writeable = yes
    create mask = 0777
    directory mask = 0777
    public = no
   ```	

   Pulsa Control+O y pulsa intro para guardar los cambios y Control+X para salir

    <img src="docs/samba5.PNG" width="400">

   A patir de este momento todos los proyectos que hagas en el pendrive serán compartidos en red.

   Crea un nuevo usuario para samba con "sudo smbpasswd -a msxvr" y ponle la contraseña msxvr:

    <img src="docs/samba6.PNG" width="400">


    Reinica el MSXVR.

    Abre de nuevo openbox y un terminal, escribe en el terminal de openbox "ifconfig" para ver la dirección ip, también es posible ver la dirección ip esbiendo en el terminal "hostname -I":

    <img src="docs/samba7.PNG" width="400">


    Vamos a windows y en el explorador de archivos ponemos la ip del MSXVR, en mi caso escribo en la barra de direcciones \\\\192.168.1.20:


   <img src="docs/samba9.PNG" width="400">

    Ya podemos abrir el vscode.

    # Programado con Inteligencia artificial

    ## Vscode + complementos IA

    Aunque lo suyo es trabajar con github copilot, a mi me gusta windsurf o code cursor ya que no necesitan unua cuenta de github:

    <img src="docs/vscode1.PNG" width="400">

    <img src="docs/vscode2.PNG" width="400">

    ## Google NotebookLM

    Accede a <a href="https://notebooklm.google.com/">https://notebooklm.google.com/</a>

    Registrate con tu cuenta de google y crea un nuevo cuaderno:

    <img src="docs/ia1.PNG" width="400">

    Ve añadiendo vídeos de VRScript:

    <img src="docs/ia2.PNG" width="400">

    Haz el cuestionario para ver lo que sabes:

    <img src="docs/ia3.PNG" width="400">

    Si quieres, puedes hacerle alguna pregunta con mi cuaderno:

    <a href="https://notebooklm.google.com/notebook/8bd20ba3-c1b3-4b95-82a2-b2dc479e4502" target="_blanck">VR script notebooklm<a>

    