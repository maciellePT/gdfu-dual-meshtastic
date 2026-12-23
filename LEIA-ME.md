# Bootloader DUAL r8 para Meshtastic (Bluetooth + rádio): T114, RAK4631 e Wio Tracker L1 Pro

O bootloader GDFU DUAL do MeshCore, corrigido para funcionar com o **Meshtastic oficial**. Não é preciso alterar o firmware Meshtastic. Continua a funcionar com MeshCore/lusoFW.

> ⚠️ **Ainda não foi testado em hardware.** Foi testado num emulador do nRF52840, com rádio e proxy simulados. O primeiro teste tem de ser na bancada, nunca num nó no telhado.
>
> ⚠️ **Não use o DUAL r7 ou anterior com Meshtastic.** A atualização por rádio seria cortada ao fim de cerca de 90 segundos, já com o firmware apagado.

## Que pasta usar

Descarregue o [Meshtastic_DUAL_r8.zip](https://github.com/maciellePT/gdfu-dual-meshtastic/raw/main/r8/Meshtastic_DUAL_r8.zip). Lá dentro:

| Placa | 433 MHz | 868 MHz |
|---|---|---|
| Heltec T114 | `T114_433` | `T114_868` |
| RAK4631 | `RAK4631_433` | `RAK4631_868` |
| Seeed Wio Tracker L1 Pro / L1 | – | `WioL1Pro_868` |

⚠️ **A Wio Tracker L1 Pro 1W é outra placa. Não use estes ficheiros nela.** Tem o mesmo ID de USB, por isso aceitaria o bootloader errado sem avisar.

Confirme a placa e a banda antes de copiar. O bootloader não consegue detetar um ficheiro da banda errada.

Em cada pasta:
- `*_update.uf2`: instalar por USB (recomendado)
- `*_bootloader_only_ble_ota.zip`: instalar por Bluetooth, com a app nRF DFU
- `*_SWD.hex`: recuperação por SWD, com o RPi Debug Probe

## 1. Instalar na bancada (uma vez)

1. Guarde a configuração do nó: `meshtastic --export-config > no.yaml`
2. Carregue duas vezes no RESET. Aparece uma drive USB.
3. Copie o `*_update.uf2` da sua pasta e espere que a placa reinicie.
4. **Só se o nó vinha do MeshCore:** duplo RESET e copie o `Meshtastic_nRF52_factory_erase_v3_S140_….uf2`, que vem no zip oficial do Meshtastic. Use o `6.1.0` para T114 e RAK4631, e o `7.3.0` para a Wio Tracker L1 Pro.
5. Duplo RESET e copie o `.uf2` do **Meshtastic oficial** para a sua placa. Faça-o sempre, porque a troca de bootloader pode estragar o fim do firmware que lá estava.
6. Abra a drive mais uma vez e confirme no `INFO_UF2.TXT` a versão `gdfu-2026.11.3-dual-r8`.

## 2. Preparar o comando remoto

O nó só aceita o comando de quem for administrador. Ponha a chave pública do seu nó local como **Admin Key** nas definições de segurança do nó remoto e confirme que a administração remota funciona antes de o instalar no sítio.

## 3. Atualizar por rádio

1. Vá buscar o `firmware-nrf52840-<versão>.zip` à página de releases do Meshtastic e tire de lá o ficheiro **`firmware-<placa>-<versão>-ota.zip`**. Para o T114 é `firmware-heltec-mesh-node-t114-…-ota.zip`, para o RAK4631 é `firmware-rak4631-…-ota.zip` e para a L1 Pro é `firmware-seeed_wio_tracker_L1-…-ota.zip` (não o `L1_Pro_1W` nem o `L1_eink`).
2. Ligue o **proxy** em modo GDFU, na mesma banda do nó. Serve qualquer placa com o proxy GDFU: os kits estão em https://github.com/maciellePT/lusofw/releases. Ligue a app GDFU ao `GFSK DFU PROXY`.
3. Com o seu nó local ligado ao computador, envie:
   ```
   meshtastic --dest '!abcd1234' --enter-dfu
   ```
   É normal o comando acabar **sem confirmação**: o nó reinicia antes de conseguir responder.
4. O nó fica **3 minutos** à escuta por rádio. Na app, procure, escolha o nó, importe o `-ota.zip` e carregue em **Iniciar atualização**.
5. No arranque a app fica parada cerca de 16 segundos, enquanto o nó apaga a memória. Conte com cerca de 4 minutos no total. É uma estimativa: um T114 levou 2 min 16 s com um firmware MeshCore e o Meshtastic é cerca de 1,7 vezes maior. Mantenha o ecrã do telemóvel ligado.

A configuração, as chaves e os canais mantêm-se.

**Identificar o nó na app:** os últimos 4 caracteres do ID são os mesmos do nome Bluetooth do nó (`Meshtastic_ccdd` → `0x....CCDD`). A partir do Meshtastic 2.8, o ID do nó na rede pode ser diferente.

## O que o bootloader faz em cada caso

| Situação | Resultado |
|---|---|
| `--enter-dfu` num nó **sem computador ligado por USB** | rádio 3 min → Bluetooth 5 min → volta ao Meshtastic |
| `--enter-dfu` com computador ligado por USB | abre a drive USB, como sempre |
| Atualização por Bluetooth, começada no telemóvel | vai logo para Bluetooth |
| A atualização por rádio falha a meio | rádio 5 min ↔ Bluetooth 5 min, até alguém repetir |
| Duplo RESET | drive USB |
| MeshCore/lusoFW: `start ota`, `start gdfu` | igual ao r7 |

## Avisos

- **Nó ligado por USB a um Raspberry Pi ou PC:** não envie `--enter-dfu` à distância. Abre a drive USB e fica lá até alguém fazer RESET. Um carregador ou painel solar não faz mal.
- **A app do Meshtastic pode propor "Update bootloader".** Recuse, porque substitui o DUAL e o nó perde a atualização por rádio.
- **O DUAL não tem DFU série por USB**, nem ecrã durante a atualização. Por USB, use sempre o `.uf2`.
- **864,1 MHz (UE):** cerca de 25 mW com duty cycle até 0,1%. Uma atualização completa passa esse tempo de emissão, por isso use a potência mais baixa que funcione e só de vez em quando.
- **ESP32 (Heltec V3 e outras):** este kit não serve. É só para nRF52840.

## Voltar atrás

Duplo RESET e copie o `update-<placa>_bootloader-….uf2` oficial de https://github.com/meshtastic/nRF52_Bootloader/releases. A seguir, copie outra vez o firmware Meshtastic.

## O que mudou do r7 para o r8

1. **Watchdog.** O Meshtastic liga um watchdog de 90 s que continua a contar depois de reiniciar para o bootloader. O modo rádio passa a alimentá-lo.
2. **Bluetooth.** O Meshtastic 2.8 entra em atualização por Bluetooth com `0xA8`, o mesmo código do `start ota`. O r8 distingue os dois casos pelos dados que o Meshtastic deixa na RAM.
3. **`--enter-dfu` remoto.** Quando não há computador no USB, passa para rádio em vez de voltar ao firmware ao fim de 3 s.
4. **Entrada por `0xB1`.** Reinicia primeiro para o modo Bluetooth, como faz o bootloader oficial do Meshtastic.

O código está no ramo [dual-r8-meshtastic](https://github.com/maciellePT/gdfu-bootloader/tree/dual-r8-meshtastic) de maciellePT/gdfu-bootloader.

Fork não oficial de [jbrazio/gdfu-bootloader](https://github.com/jbrazio/gdfu-bootloader), licença MIT. Não é um projeto do Meshtastic.
