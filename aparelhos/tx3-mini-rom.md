# TX3 Mini (S912): backup e troca de sistema

**Estado: backup feito, ROM não gravada.** Faltou o cabo USB-A macho-macho. A box ficou com o Android 7.1 e a [limpeza](tx3-mini-amlogic-s912.txt).

## O hardware

Um TX3 Mini comum tem chip S905W. Este tem **Amlogic S912**, placa q201 com 2 GB, eMMC de 16 GB, rede de 100 Mbit e Wi-Fi Realtek RTL8189ES. **Firmware de TX3 Mini comum não serve.** Para conferir numa box parecida (`gxm` é o S912):

```
getprop ro.board.platform; cat /proc/cpuinfo
```

## Backup do firmware

O ADB dela roda como root, então dá para copiar as partições:

1. Listar: `ls -l /dev/block/` e `cat /proc/partitions`.
2. Copiar cada uma, menos `data` e `cache`: `dd if=/dev/block/<nome> bs=1048576 | gzip -1 > /sdcard/backup/<nome>.img.gz`.
3. Calcular o MD5 na box, trazer para o computador e comparar.
4. Em rede instável, dividir o `system` em pedaços de 50 MB (`split`), para repetir só o que falhar.
5. Apagar a cópia da box.

**Não publique esse backup.** A partição `reserved` tem as chaves de fábrica (MAC, HDCP, Widevine). Ele está guardado só no computador do dono.

O backup só ajuda se a box ainda iniciar com ADB. Se ela travar no logo, a volta é pelo USB Burning Tool, com uma imagem completa para q201 de 2 GB.

## ROM avaliada

Aidan's ROM v8, Android TV 9, variante 7: `[S912] [ATV 9] [SLOW EMMC] [DDR3] [LAN100] (TX9 Pro TX3 Mini)`.

- **Página:** https://androidfilehost.com/?fid=14943124697586373255
- **MD5 publicado:** `b8b15e25cd4d84fe1cb455a9ee2b2d2c`
- **Combina com esta box:** chip, placa e rede de 100 Mbit.
- **Não confirmado:** tipo de RAM (DDR3) e Wi-Fi RTL8189ES. Tenha um cabo de rede à mão.
- **Risco:** ROM de um desenvolvedor independente, com root. Netflix em HD não é garantida.

Para Netflix e Globoplay, um aparelho certificado (Fire TV, Google TV ou Xiaomi) dá menos trabalho e continua recebendo atualização.

## Gravação

Precisa de Windows, cabo USB-A macho-macho e um palito para o botão dentro da entrada AV.

1. Programa: [USB Burning Tool 2.2.0](https://dl.khadas.com/products/vim3/tools/usb-burning-tool-v2.2.0.zip), distribuído pela Khadas.
2. Confira o MD5 da imagem: `Get-FileHash -Algorithm MD5 <arquivo>.img`.
3. Opções: **Normal erase**, **Erase bootloader** marcado, **Overwrite key desmarcado** (preserva MACs e chaves), **Reset after success** marcado.
4. Start. Com a box fora da tomada, segure o botão da entrada AV e ligue o cabo. Solte quando a barra andar.
5. Espere 100%, clique em Stop e desconecte.
6. O primeiro início pode levar 10 minutos. Mais de 15 no logo sugere variante errada.
