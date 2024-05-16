# Encontrar o VENDOR_ID e o PRODUCT_ID

Para encontrar os ids necessários para rodar o probe.c e o serial.c, conectamos o ESP32 no notebook e observamos o dispositivo conectadok utilizando o `dmesg`. O resultado foi o seguinte:

![IdentificarProductVendorID](https://github.com/carolsbraz/Hands-On-Linux/assets/82911261/38ca9e75-858e-4d7e-a386-68957c2ad888)

Usamos o `sudo insmod probe.ko` para inserir o novo módulo no Kernel.

Ao conectar e desconectar o ESP32 do notebook:

![image](https://github.com/carolsbraz/Hands-On-Linux/assets/48094755/4c5380b5-3cde-44c1-b8d9-18aa4f2f88e6)

#Carol #Miguel #Fabrício
