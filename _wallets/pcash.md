---
# This file is licensed under the MIT License (MIT) available on
# https://opensource.org/licenses/MIT.

id: pcash
title: "P.CASH Wallet"
titleshort: "P.CASH"
compat: "mobile android desktop mac windows linux"
level: 3
platform:
  - mobile:
    name: mobile
    os:
      - name: android
        text: "walletpcash"
        link: "https://play.google.com/store/apps/details?id=cash.p.terminal"
        source: "https://github.com/piratecash/pcash-wallet"
        screenshot: "pcash_android.png"
        features: "bech32 hardware_wallet legacy_addresses segwit taproot"
        check:
          control: "checkgoodcontrolfull"
          validation: "checkfailvalidationcentralized"
          transparency: "checkgoodtransparencydeterministic"
          environment: "checkpassenvironmentmobile"
          privacy: "checkpassprivacybasic"
          fees: "checkgoodfeecontrolfull"
        privacycheck:
          privacyaddressreuse: "checkpassprivacyaddressrotation"
          privacydisclosure: "checkfailprivacydisclosurecentralized"
          privacynetwork: "checkpassprivacynetworksupporttorproxy"
  - desktop:
    name: desktop
    os:
      - name: mac
        text: "walletpcash"
        link: "https://github.com/piratecash/pcash-wallet/releases/latest/download/p.cash-apple-arm64.zip"
        source: "https://github.com/piratecash/pcash-wallet"
        screenshot: "pcash_desktop.png"
        features: "bech32 hardware_wallet legacy_addresses segwit taproot"
        check:
          control: "checkgoodcontrolfull"
          validation: "checkfailvalidationcentralized"
          transparency: "checkpasstransparencyopensource"
          environment: "checkfailenvironmentdesktop"
          privacy: "checkpassprivacybasic"
          fees: "checkgoodfeecontrolfull"
        privacycheck:
          privacyaddressreuse: "checkpassprivacyaddressrotation"
          privacydisclosure: "checkfailprivacydisclosurecentralized"
          privacynetwork: "checkpassprivacynetworksupporttorproxy"
      - name: windows
        text: "walletpcash"
        link: "https://github.com/piratecash/pcash-wallet/releases/latest/download/p.cash-windows-x64.msi"
        source: "https://github.com/piratecash/pcash-wallet"
        screenshot: "pcash_desktop.png"
        features: "bech32 hardware_wallet legacy_addresses segwit taproot"
        check:
          control: "checkgoodcontrolfull"
          validation: "checkfailvalidationcentralized"
          transparency: "checkpasstransparencyopensource"
          environment: "checkfailenvironmentdesktop"
          privacy: "checkpassprivacybasic"
          fees: "checkgoodfeecontrolfull"
        privacycheck:
          privacyaddressreuse: "checkpassprivacyaddressrotation"
          privacydisclosure: "checkfailprivacydisclosurecentralized"
          privacynetwork: "checkfailprivacynetworknosupporttor"
      - name: linux
        text: "walletpcash"
        link: "https://github.com/piratecash/pcash-wallet/releases/latest/download/p.cash-linux-x64.deb"
        source: "https://github.com/piratecash/pcash-wallet"
        screenshot: "pcash_desktop.png"
        features: "bech32 hardware_wallet legacy_addresses segwit taproot"
        check:
          control: "checkgoodcontrolfull"
          validation: "checkfailvalidationcentralized"
          transparency: "checkpasstransparencyopensource"
          environment: "checkfailenvironmentdesktop"
          privacy: "checkpassprivacybasic"
          fees: "checkgoodfeecontrolfull"
        privacycheck:
          privacyaddressreuse: "checkpassprivacyaddressrotation"
          privacydisclosure: "checkfailprivacydisclosurecentralized"
          privacynetwork: "checkpassprivacynetworksupporttorproxy"
---
