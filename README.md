# Controle TV QRCode

Controle de TV pelo celular, em APK Android separado:

- **TV de verdade pelo Wi-Fi**: acha as TVs na rede e comanda Samsung
  Tizen, LG webOS e Roku (ligar/desligar, volume, canal, setas, OK,
  voltar, início, fonte, YouTube, navegador e canais abertos sem
  login). Reconecta sozinho ao voltar pro app, sem parear de novo.
- **SimTV Web por QR**: a TV mostra um QR, o celular escaneia neste
  app e comanda o SimTV aberto na TV.

## Baixar

Baixe o **[ControleTVQRCode.apk](https://raw.githubusercontent.com/FBI0101/ControleTVQRCode/main/ControleTVQRCode.apk)**
mais novo e instale por cima da versão anterior (mesma assinatura,
não perde pareamento nem configurações).

## Atualização automática

O app confere o `update.json` deste repositório ao abrir e, havendo
versão mais nova, mostra o aviso com botão Atualizar.

Publicar uma versão nova = subir 2 arquivos aqui, juntos:

1. `ControleTVQRCode.apk` — o APK novo
2. `update.json` — com `versionCode` maior que o anterior, ex.:

```json
{"apkUrl": "https://raw.githubusercontent.com/FBI0101/ControleTVQRCode/main/ControleTVQRCode.apk", "notes": "O que mudou, em uma frase.", "versionCode": 5, "versionName": "0.5"}
```

O código-fonte fica local; este repositório guarda só o APK, o
`update.json` e este README.
