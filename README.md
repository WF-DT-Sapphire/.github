### WF-DT-Sapphire

Repositorios para compilar **LineageOS 23.2 com MicroG** para o **Xiaomi Redmi Note 13 4G/NFC** (`sapphire` / `sapphiren`, SM6225 / Snapdragon 685).

Navegacao: [Estado atual](#estado-atual) · [Device, kernel e vendor](#device-kernel-e-vendor) · [Manifest](#manifest) · [MicroG e apps](#microg-e-apps) · [HALs Qualcomm e Xiaomi](#hals-qualcomm-e-xiaomi) · [Sepolicy e chaves](#sepolicy-e-chaves) · [Build](#build)

---

### Estado atual

| Item | Valor |
|---|---|
| ROM | LineageOS 23.2 + MicroG |
| Device tree | `device_xiaomi_sapphire @ lineage-23.2` |
| Kernel | `kernel_xiaomi_sapphire @ lineage-23.2` (msm-5.15 GKI) |
| Kernel sem root | branch `OSS-Kernel` |
| Vendor | `vendor_xiaomi_sapphire @ lineage-23.2` |
| Manifest | `local_manifests_sapphire @ sapphire16` |
| MicroG | `android_vendor_partner_gms @ microg` |
| Legado | branch `lineage-22.2` mantida separadamente |
| Downloads | [SourceForge - whofoss](https://sourceforge.net/projects/whofoss/) |

---

### Device, kernel e vendor

| Repositorio | Branch | Descricao |
|---|---|---|
| [device_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/device_xiaomi_sapphire) | `lineage-23.2` | Device tree |
| [kernel_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire) | `lineage-23.2` | Kernel source msm-5.15 com historico CLO |
| [kernel_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire/tree/OSS-Kernel) | `OSS-Kernel` | Variante sem KernelSU/SuSFS/Baseband-guard |
| [kernel_xiaomi_sapphire-devicetrees](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire-devicetrees) | `lineage-23.2` | DTB/DTBO |
| [kernel_xiaomi_sapphire-modules](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire-modules) | `lineage-23.2` | Modulos Qualcomm opensource |
| [device_xiaomi_sapphire-kernel](https://github.com/WF-DT-Sapphire/device_xiaomi_sapphire-kernel) | `lineage-22.2` | Kernel prebuilt legado |
| [vendor_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/vendor_xiaomi_sapphire) | `lineage-23.2` | Vendor tree usada no build 23.2 |

---

### Manifest

| Repositorio | Branch | Descricao |
|---|---|---|
| [local_manifests_sapphire](https://github.com/WF-DT-Sapphire/local_manifests_sapphire) | `sapphire16` | Manifesto local para LineageOS 23.2 |
| [keys-for-lineage20](https://github.com/WF-DT-Sapphire/keys-for-lineage20) | `main` | Chaves de assinatura |

---

### MicroG e apps

| Repositorio | Branch | Descricao |
|---|---|---|
| [android_vendor_partner_gms](https://github.com/WF-DT-Sapphire/android_vendor_partner_gms) | `microg` | GmsCore, FakeStore e GsfProxy |
| [AuroraStore](https://github.com/WF-DT-Sapphire/AuroraStore) | `main` | Aurora Store |
| [packages_apps_Brave](https://github.com/WF-DT-Sapphire/packages_apps_Brave) | `main` | Brave Browser prebuilt |
| [packages_apps_Titanium](https://github.com/WF-DT-Sapphire/packages_apps_Titanium) | `main` | Titanium Browser prebuilt |
| [packages_apps_Gramophone](https://github.com/WF-DT-Sapphire/packages_apps_Gramophone) | `main` | Gramophone prebuilt |
| [packages_apps_DAVx5](https://github.com/WF-DT-Sapphire/packages_apps_DAVx5) | `main` | DAVx5 prebuilt |
| [packages_apps_Thunderbird](https://github.com/WF-DT-Sapphire/packages_apps_Thunderbird) | `main` | Thunderbird prebuilt |
| [ViPER4Android](https://github.com/WF-DT-Sapphire/ViPER4Android) | `main` | ViPER4Android FX |
| [packages_apps_ViPER4AndroidFX](https://github.com/WF-DT-Sapphire/packages_apps_ViPER4AndroidFX) | `v4a` | ViPER4Android FX legado |

Os prebuilts de Brave, Titanium, Gramophone, DAVx5 e Thunderbird mantem o APK fora do git: `download.sh` busca o arquivo e valida o SHA256.

---

### HALs Qualcomm e Xiaomi

| Repositorio | Descricao |
|---|---|
| [hardware_dolby](https://github.com/WF-DT-Sapphire/hardware_dolby) | Dolby |
| [android_hardware_xiaomi](https://github.com/WF-DT-Sapphire/android_hardware_xiaomi) | HALs Xiaomi |
| [android_hardware_qcom-caf_common](https://github.com/WF-DT-Sapphire/android_hardware_qcom-caf_common) | Config comum CAF |
| [hardware_qcom_audio](https://github.com/WF-DT-Sapphire/hardware_qcom_audio) | Audio |
| [hardware_qcom_display](https://github.com/WF-DT-Sapphire/hardware_qcom_display) | Display |
| [hardware_qcom_media](https://github.com/WF-DT-Sapphire/hardware_qcom_media) | Midia |
| [vendor_qcom_opensource_agm](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_agm) | AGM |
| [vendor_qcom_opensource_arpal-lx](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_arpal-lx) | ARPAL |
| [vendor_qcom_opensource_data-ipa-cfg-mgr](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_data-ipa-cfg-mgr) | IPA cfg mgr |
| [vendor_qcom_opensource_dataipa](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_dataipa) | Data IPA |

---

### Sepolicy e chaves

| Repositorio | Descricao |
|---|---|
| [device_xiaomi_sepolicy](https://github.com/WF-DT-Sapphire/device_xiaomi_sepolicy) | Sepolicy Xiaomi |
| [device_qcom_sepolicy_vndr](https://github.com/WF-DT-Sapphire/device_qcom_sepolicy_vndr) | Sepolicy Qualcomm vendor |
| [vendor_gapps](https://github.com/WF-DT-Sapphire/vendor_gapps) | Gapps vendor |
| [patches](https://github.com/WF-DT-Sapphire/patches) | Patches diversos |

---

### Build

- ROM: LineageOS 23.2 + MicroG
- Dispositivo: Redmi Note 13 4G/NFC (`sapphire`, `sapphiren`)
- SoC: SM6225 (Snapdragon 685)
- Kernel: msm-5.15 GKI, defconfig `vendor/sapphire_defconfig`
- Manifest: branch `sapphire16`
- Chaves: `vendor/lineage-priv/keys/releasekey`
- Downloads: [SourceForge - whofoss](https://sourceforge.net/projects/whofoss/)
