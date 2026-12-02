Intel HEX images for one-time LMAC/UMAC patch programming (nrfutil / west flash).

Patch payloads and WICR addresses are defined under ../bins/0.1.0/secure/
(manifest.json, lmac_patch.bin, umac_patch.bin, nrf7120_wifi_patch.dtsi).

  lmac.hex  — program once (chip erase touched ranges on first image)
  umac.hex  — program with ERASE_NONE after lmac.hex

Load addresses match manifest.json origin fields (0x1F07B0 / 0x1F78E0).