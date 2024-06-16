# Verificação do Driver Padrão do ESP32

Primeiramente, foi necessário verificar se o driver padrão para o ESP32 estava instalado no sistema. Para isso, usou-se o comando `lsmod` em conjunto com `grep` para filtrar e buscar o módulo específico pelo nome. O comando utilizado foi:

```bash
lsmod | grep cp210x
```

Este comando lista todos os módulos atualmente carregados no kernel e filtra apenas aqueles cujo nome contém "cp210x", que é o driver comum para interfaces USB serial, como as usadas pelo ESP32. Caso o módulo seja encontrado, é necessário removê-lo para o sistema passe a reconhecer o novo módulo que será desenvolvido.


# Identificação do VENDOR_ID e PRODUCT_ID

Para prosseguir com a configuração, foi necessário identificar o `VENDOR_ID` e o `PRODUCT_ID` do ESP32. Esses IDs são necessários para o funcionamento do driver e para a comunicação do dispositivo com o sistema operacional.

Com o ESP32 conectado ao notebook, utilizou-se o comando `dmesg` para examinar as mensagens do kernel e identificar o dispositivo conectado. O comando foi:

```bash
sudo dmesg
```

O `dmesg` mostra uma lista das últimas mensagens registradas pelo kernel.  O resultado obtido foi:

![IdentificarProductVendorID](https://github.com/carolsbraz/Hands-On-Linux/assets/82911261/38ca9e75-858e-4d7e-a386-68957c2ad888)

Assim, foi possível identificar e adicionar os IDs ao código, conforme mostra o trecho abaixo:

```c
#define VENDOR_ID   0x10C4 
#define PRODUCT_ID  0XEA60
```

Durante o restante do desenvolvimento utilizou-se também o `-w` que é uma opção de `dmesg` que faz com que ele entre em um modo de "espera" (watch). Nesse modo, `dmesg` não apenas exibe as mensagens atuais no buffer, mas também continua exibindo novas mensagens à medida que elas são geradas pelo sistema.

Com esses IDs identificados, prosseguiu-se com a inserção do novo módulo no kernel. Para isso, utilizou-se o comando:

```bash
sudo insmod probe.ko
```

O `insmod` é usado para inserir o módulo `probe.ko` no kernel, que foi ajustado para reconhecer o ESP32 com os `VENDOR_ID` e `PRODUCT_ID` identificados.

Para verificar o comportamento do sistema ao conectar e desconectar o ESP32, observou-se as mensagens do kernel novamente usando o `dmesg`, confirmando que o dispositivo foi reconhecido corretamente. Note que agora há uma nova mensagem enviada, conforme programado no módulo:

```
SmartLamp: Dispositivo conectado ...
```

![image](https://github.com/carolsbraz/Hands-On-Linux/assets/48094755/4c5380b5-3cde-44c1-b8d9-18aa4f2f88e6)

# Responsáveis pela Tarefa

Abaixo, estão listados os alunos responsáveis pela tarefa, juntamente com suas principais contribuições:

- **Caroline**: Responsável por alterar e compilar o código após a adição dos IDs do dispositivo, além da criação do módulo e inserção no kernel.
- **Miguel**: Realizou alterações no código e foi o responsável pela identificação dos `VENDOR_ID` e `PRODUCT_ID` do ESP32.
- **Fabrício**: Sugestões e auxílio ao longo do desenvolvimento.
