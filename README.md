# Hackintosh — AFOX H110 (LGA 1151) + Intel Core i5-6500 | macOS Sequoia

![macOS](https://img.shields.io/badge/macOS-Sequoia%2015.8.3-blue?style=flat-square&logo=apple)
![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-green?style=flat-square)
![CPU](https://img.shields.io/badge/CPU-Intel%20Skylake%20i5--6500-0071C5?style=flat-square&logo=intel)
![Status](https://img.shields.io/badge/Status-100%25%20Funcional-brightgreen?style=flat-square)

Configuração **OpenCore EFI** limpa, testada e pronta para uso em placas-mãe **AFOX H110 (LGA 1151)** com processadores Intel de 6ª geração (Skylake) rodando **macOS Sequoia 15.8.3** (também compatível com macOS Sonoma), com menu de boot gráfico **OpenCanopy** ativado.

<p align="center">
  <img src="images/about-this-mac.png" alt="Sobre Este Mac - macOS Sequoia 15.8.3" width="320">
</p>

---

## Especificações Testadas

| Componente | Especificação |
| :--- | :--- |
| **Placa-mãe** | AFOX H110 (Chipset Intel H110, LGA 1151) |
| **Processador** | Intel Core i5-6500 @ 3.2 GHz (Skylake) |
| **Gráficos (iGPU)** | Intel HD Graphics 530 — 1536 MB VRAM / Metal 3 (Spoof Kaby Lake) |
| **Memória RAM** | 8 GB DDR4 2667 MHz |
| **Áudio** | Realtek ALC888 (`alcid=1`) + Áudio HDMI |
| **Rede (Ethernet)** | Realtek RTL810x / RTL8136 Fast Ethernet (`RealtekRTL8100.kext`) |
| **Armazenamento** | SATA SSD 240 GB |
| **SMBIOS** | `iMac19,1` |
| **Bootloader** | OpenCore 1.0.8 (com tema gráfico `OpenCanopy` / `GoldenGate`) |

---

## Compatibilidade com Outras Placas H110 Chinesas

Esta EFI foi construída para a **AFOX H110**, mas por compartilhar a mesma base de hardware (chipset H110 + saída HDMI + áudio/rede Realtek), tende a funcionar facilmente em outras placas **H110 LGA 1151 white-label / chinesas**, como:

* **Marcas comuns no Brasil:** Mancer, Duex, Bluecase, Revenger, BrazilPC (BPC), Kazuk, Knup, TGT.
* **Marcas importadas:** Machinist, Kllisre, Atermiter, Jingsha, Qiyida, Soyo (modelos H110).

> **Ajustes caso sua placa tenha variações:**
> * **Rede Gigabit:** Se a sua placa usar chip **Realtek RTL8111/8168** (1000 Mbps) em vez do RTL810x/8136 (100 Mbps), substitua a `RealtekRTL8100.kext` pela `RealtekRTL8111.kext` e atualize o `config.plist`.
> * **Áudio:** Se o áudio analógico não sair com `alcid=1`, teste outros `layout-id` nos `boot-args` (como `alcid=7`, `11`, `12` ou `28`).

---

## Status do Hardware

| Recurso | Status | Observações |
| :--- | :---: | :--- |
| **Aceleração Gráfica (Metal 3)** | ✅ | 1536 MB VRAM via saída **HDMI** (patch de conectores + `igfxagdc=0`) |
| **Gerenciamento de Energia (XCPM)** | ✅ | `X86PlatformPlugin` ativo (`SSDT-PLUG-DRTNIA.aml`) |
| **Áudio Analógico + Áudio HDMI** | ✅ | Realtek ALC888 via `AppleALC` (`alcid=1`) |
| **Ethernet (Cabo de Rede)** | ✅ | `RealtekRTL8100.kext` (funciona inclusive no Recovery Online) |
| **Portas USB** | ✅ | Funcionando com `SSDT-EC-USBX-DESKTOP.aml` |
| **OpenCanopy (Menu Gráfico)** | ✅ | Ícones nativos e cursor do mouse no boot |
| **Saída VGA** | ❌ | Não suportada nativamente no macOS (use sempre cabo **HDMI**) |

---

## Configurações da BIOS

Antes de dar boot pelo pendrive, ajuste as seguintes opções na BIOS da placa-mãe (algumas opções podem ter nomes ligeiramente diferentes dependendo da revisão):

* **Desativar (Disabled):**
  * `Secure Boot`
  * `VT-d`
  * `Fast Boot`
  * `CSM (Compatibility Support Module)` *(se disponível, prefira boot apenas UEFI)*
  * `Serial/COM Port` e `Parallel Port`
* **Ativar / Configurar (Enabled):**
  * `SATA Mode` → **AHCI**
  * `XHCI Hand-off` → **Enabled**
  * `Primary Display` → **IGFX / Integrated Graphics**
  * `DVMT Pre-Allocated` → **64M** (ou superior, se disponível)

---

## Como Baixar o macOS Sequoia e Criar o Pendrive Bootável (Windows)

Você pode criar o instalador online (Recovery) usando um pendrive de **pelo menos 4 GB** formatado em **FAT32** e um cabo de rede conectado durante a instalação.

### 1. Formatar o pendrive em FAT32
1. Conecte o pendrive no Windows, clique com o botão direito sobre ele no Explorador de Arquivos e escolha **Formatar**.
2. Selecione o sistema de arquivos **FAT32**, dê um nome (ex: `OPENCORE`) e clique em **Iniciar**.

### 2. Baixar a imagem de Recovery do macOS Sequoia
1. Instale o [Python 3](https://www.python.org/downloads/) no Windows (marque a opção **Add Python to PATH**).
2. Baixe o pacote oficial do [OpenCorePkg (RELEASE)](https://github.com/acidanthera/OpenCorePkg/releases) e extraia a pasta.
3. Abra o **Prompt de Comando (CMD)** ou **PowerShell** dentro da pasta `Utilities\macrecovery` do OpenCore extraído e execute:
   ```bash
   python macrecovery.py -b Mac-937A206F2EE63C01 -m 00000000000000000 download
   ```
   *(Esse comando baixa os arquivos `BaseSystem.dmg` e `BaseSystem.chunklist` oficiais da Apple para o macOS Sequoia).*

### 3. Montar a estrutura final do pendrive
1. Crie uma pasta chamada **`com.apple.recovery.boot`** na raiz do pendrive e mova os arquivos baixados (`BaseSystem.dmg` e `BaseSystem.chunklist`) para dentro dela.
2. Copie a pasta **`EFI`** deste repositório para a raiz do pendrive.

A raiz do pendrive deve ficar exatamente assim:
```text
PENDRIVE (FAT32)
├── com.apple.recovery.boot/
│   ├── BaseSystem.chunklist
│   └── BaseSystem.dmg
└── EFI/
    ├── BOOT/
    └── OC/
```

### 4. Instalar o macOS Sequoia
1. Conecte o **cabo de rede (Ethernet)** na placa-mãe e ligue o monitor na saída **HDMI**.
2. Dê boot pelo pendrive em modo **UEFI**.
3. No menu do OpenCore, selecione primeiro **Reset NVRAM** (recomendado no primeiro boot) e depois escolha a entrada do **Recovery**.
4. No instalador do macOS:
   * Abra o **Utilitário de Disco** → **Visualizar** → **Mostrar Todos os Dispositivos**.
   * Selecione a raiz do seu SSD e clique em **Apagar** usando **APFS** e **Mapa de Partição GUID**.
   * Feche o Utilitário de Disco, clique em **Instalar o macOS Sequoia** e siga as instruções na tela.

---

## Pós-Instalação (Obrigatório para Serviços Apple)

Por questões de segurança, o `SystemUUID` e os números de série foram deixados em branco/placeholder no `config.plist`. Antes de fazer login na sua Conta Apple (iCloud, App Store, iMessage):

1. Baixe o [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS).
2. Gere novos dados para o modelo **`iMac19,1`**.
3. Preencha `SystemSerialNumber`, `MLB`, `SystemUUID` e `ROM` em `PlatformInfo -> Generic` no seu `config.plist` (usando o [ProperTree](https://github.com/corpnewt/ProperTree) ou OCAT).
4. Copie a pasta `EFI` do pendrive para a partição EFI do seu SSD para iniciar o macOS sem precisar do pendrive.
5. *(Opcional)* Para SSDs SATA, ative o TRIM pelo Terminal com `sudo trimforce enable`.

---

## Kexts e Drivers Utilizados

* **Kexts:** `Lilu`, `VirtualSMC`, `SMCProcessor`, `SMCSuperIO`, `WhateverGreen`, `AppleALC`, `RealtekRTL8100`.
* **ACPI:** `SSDT-PLUG-DRTNIA.aml`, `SSDT-EC-USBX-DESKTOP.aml`.
* **Drivers:** `HfsPlus.efi`, `OpenRuntime.efi`, `OpenCanopy.efi`, `ResetNvramEntry.efi`.

---

## Créditos

* [Acidanthera](https://github.com/acidanthera) pelo OpenCore, Lilu, VirtualSMC, WhateverGreen, AppleALC e OcBinaryData.
* [Dortania](https://dortania.github.io/OpenCore-Install-Guide/) pelo guia completo de instalação e SSDTs pré-compilados.
* [Mieze](https://github.com/Mieze) pelo driver `RealtekRTL8100.kext`.