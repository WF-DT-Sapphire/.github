### WF-DT-Sapphire

Repositories for building **LineageOS 23.2 with microG** for the **Xiaomi Redmi Note 13 4G/NFC** (`sapphire` / `sapphiren`, SM6225 / Snapdragon 685).

Navigation: [Current status](#current-status) · [Device, kernel and vendor](#device-kernel-and-vendor) · [Manifest](#manifest) · [microG and apps](#microg-and-apps) · [Qualcomm and Xiaomi HALs](#qualcomm-and-xiaomi-hals) · [Sepolicy and keys](#sepolicy-and-keys) · [Build](#build)

---

### Current status

| Item | Value |
|---|---|
| ROM | LineageOS 23.2 + microG |
| Device tree | `device_xiaomi_sapphire @ lineage-23.2` |
| Kernel | `kernel_xiaomi_sapphire @ lineage-23.2` (msm-5.15 GKI) |
| Rootless kernel | branch `OSS-Kernel` |
| Vendor | `vendor_xiaomi_sapphire @ lineage-23.2` |
| Manifest | `local_manifests_sapphire @ sapphire16` |
| microG | `android_vendor_partner_gms @ microg` |
| Legacy | `lineage-22.2` branch kept separately |
| Downloads | [lineage-23.2-20261227-UNOFFICIAL-sapphire-MicroG](https://sourceforge.net/projects/sapphire-roms/files/LineageOS/LineageOS-23.2/lineage-23.2-20261227-UNOFFICIAL-sapphire-MicroG.zip/download) |

---

### Device, kernel and vendor

| Repository | Branch | Description |
|---|---|---|
| [device_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/device_xiaomi_sapphire) | `lineage-23.2` | Device tree |
| [kernel_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire) | `lineage-23.2` | msm-5.15 kernel source with full CLO history |
| [kernel_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire/tree/OSS-Kernel) | `OSS-Kernel` | Rootless variant, without KernelSU, SuSFS or Baseband-guard |
| [kernel_xiaomi_sapphire-devicetrees](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire-devicetrees) | `lineage-23.2` | DTB/DTBO sources |
| [kernel_xiaomi_sapphire-modules](https://github.com/WF-DT-Sapphire/kernel_xiaomi_sapphire-modules) | `lineage-23.2` | Qualcomm opensource kernel modules |
| [device_xiaomi_sapphire-kernel](https://github.com/WF-DT-Sapphire/device_xiaomi_sapphire-kernel) | `lineage-22.2` | Legacy prebuilt kernel |
| [vendor_xiaomi_sapphire](https://github.com/WF-DT-Sapphire/vendor_xiaomi_sapphire) | `lineage-23.2` | Vendor tree used by the 23.2 build |

---

### Manifest

| Repository | Branch | Description |
|---|---|---|
| [local_manifests_sapphire](https://github.com/WF-DT-Sapphire/local_manifests_sapphire) | `sapphire16` | Local manifests for LineageOS 23.2 |
| [keys-for-lineage20](https://github.com/WF-DT-Sapphire/keys-for-lineage20) | `main` | Signing keys |

---

### microG and apps

| Repository | Branch | Description |
|---|---|---|
| [android_vendor_partner_gms](https://github.com/WF-DT-Sapphire/android_vendor_partner_gms) | `microg` | GmsCore, FakeStore and GsfProxy |
| [AuroraStore](https://github.com/WF-DT-Sapphire/AuroraStore) | `main` | Aurora Store |
| [packages_apps_Brave](https://github.com/WF-DT-Sapphire/packages_apps_Brave) | `main` | Brave Browser prebuilt |
| [packages_apps_Titanium](https://github.com/WF-DT-Sapphire/packages_apps_Titanium) | `main` | Titanium Browser prebuilt |
| [packages_apps_Gramophone](https://github.com/WF-DT-Sapphire/packages_apps_Gramophone) | `main` | Gramophone prebuilt |
| [packages_apps_DAVx5](https://github.com/WF-DT-Sapphire/packages_apps_DAVx5) | `main` | DAVx5 prebuilt |
| [packages_apps_Thunderbird](https://github.com/WF-DT-Sapphire/packages_apps_Thunderbird) | `main` | Thunderbird prebuilt |
| [ViPER4Android](https://github.com/WF-DT-Sapphire/ViPER4Android) | `main` | ViPER4Android FX |
| [packages_apps_ViPER4AndroidFX](https://github.com/WF-DT-Sapphire/packages_apps_ViPER4AndroidFX) | `v4a` | Legacy ViPER4Android FX |

Brave, Titanium, Gramophone, DAVx5 and Thunderbird prebuilts keep the APK out of git: `download.sh` fetches the file and verifies its SHA256.

---

### Qualcomm and Xiaomi HALs

| Repository | Description |
|---|---|
| [hardware_dolby](https://github.com/WF-DT-Sapphire/hardware_dolby) | Dolby |
| [android_hardware_xiaomi](https://github.com/WF-DT-Sapphire/android_hardware_xiaomi) | Xiaomi HALs |
| [android_hardware_qcom-caf_common](https://github.com/WF-DT-Sapphire/android_hardware_qcom-caf_common) | Common CAF configuration |
| [hardware_qcom_audio](https://github.com/WF-DT-Sapphire/hardware_qcom_audio) | Audio |
| [hardware_qcom_display](https://github.com/WF-DT-Sapphire/hardware_qcom_display) | Display |
| [hardware_qcom_media](https://github.com/WF-DT-Sapphire/hardware_qcom_media) | Media |
| [vendor_qcom_opensource_agm](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_agm) | AGM |
| [vendor_qcom_opensource_arpal-lx](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_arpal-lx) | ARPAL |
| [vendor_qcom_opensource_data-ipa-cfg-mgr](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_data-ipa-cfg-mgr) | IPA cfg mgr |
| [vendor_qcom_opensource_dataipa](https://github.com/WF-DT-Sapphire/vendor_qcom_opensource_dataipa) | Data IPA |

---

### Sepolicy and keys

| Repository | Description |
|---|---|
| [device_xiaomi_sepolicy](https://github.com/WF-DT-Sapphire/device_xiaomi_sepolicy) | Xiaomi sepolicy |
| [device_qcom_sepolicy_vndr](https://github.com/WF-DT-Sapphire/device_qcom_sepolicy_vndr) | Qualcomm vendor sepolicy |
| [vendor_gapps](https://github.com/WF-DT-Sapphire/vendor_gapps) | Gapps vendor |
| [patches](https://github.com/WF-DT-Sapphire/patches) | Miscellaneous patches |

---

### Build

- ROM: LineageOS 23.2 + microG
- Device: Redmi Note 13 4G/NFC (`sapphire`, `sapphiren`)
- SoC: SM6225 (Snapdragon 685)
- Kernel: msm-5.15 GKI, defconfig `vendor/sapphire_defconfig`
- Manifest: branch `sapphire16`
- Keys: `vendor/lineage-priv/keys/releasekey`
- Downloads: [lineage-23.2-20261227-UNOFFICIAL-sapphire-MicroG](https://sourceforge.net/projects/sapphire-roms/files/LineageOS/LineageOS-23.2/lineage-23.2-20261227-UNOFFICIAL-sapphire-MicroG.zip/download)
