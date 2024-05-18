# Descarregar o driver padrão do esp32

Para verificar se o drive padrão está instalado, bucouse dentre os módulos instalados e utilizou-se o grep para filtrar buscando pelo nome do módulo. O comando final foi: `lsmod | grep cp210x`

Como não estava instalado, usou-se o comando `sudo modprobe cp210x` para instalar o módulo.

# Encontrar o VENDOR_ID e o PRODUCT_ID

Para encontrar os ids necessários para rodar o probe.c e o serial.c, conectamos o ESP32 no notebook e observamos o dispositivo conectadok utilizando o `dmesg`. O resultado foi o seguinte:

![IdentificarProductVendorID](https://github.com/carolsbraz/Hands-On-Linux/assets/82911261/38ca9e75-858e-4d7e-a386-68957c2ad888)
![IdentificarProductVendorID](https://github.com/carolsbraz/Hands-On-Linux/assets/82911261/195840d8-bd44-46e2-af11-fdc1f7f99c9c)
![ldrfuncionou](https://github.com/carolsbraz/Hands-On-Linux/assets/82911261/ac48e5aa-6456-4fa5-92ef-b9cafd41f7d4)


Usamos o `sudo insmod probe.ko` para inserir o novo módulo no Kernel.

Ao conectar e desconectar o ESP32 do notebook:

![image](https://github.com/carolsbraz/Hands-On-Linux/assets/48094755/4c5380b5-3cde-44c1-b8d9-18aa4f2f88e6)

# Responsáveis

Enumere os alunos responsáveis por essa task e as principais contribuições de cada um (contribuição pode ser codigo escrito, ideias, sugestões ou qualquer coisa que contribuiu para a realização da task)

* Caroline: 
* Miguel: 
* Fabrício:
