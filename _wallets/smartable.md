---
# This file is licensed under the MIT License (MIT) available on
# https://opensource.org.

id: smartable
title: "Smartable Wallet"
titleshort: "Smartable"
compat: "mobile android"
user: beginner
level: 3
platform:
  - mobile:
    name: mobile
    default: &DEFAULT-MOBILE
      text: "walletsmartable"
      link: "https://getsmartable.app"
      source: "https://github.com/getsmartableapp"
      screenshot: "smartable.png"
      features: "bech32 hardware_wallet legacy_addresses segwit taproot"
      check:
        control: "checkgoodcontrolfull"
        validation: "checkfailvalidationcentralized"
        transparency: "checkfailtransparencyclosedsource"
        environment: "checkpassenvironmentmobile"
        privacy: "checkpassprivacybasic"
        fees: "checkpassfeecontroloverride"
      privacycheck:
        privacyaddressreuse: "checkpassprivacyaddressrotation"
        privacydisclosure: "checkfailprivacydisclosurecentralized"
        privacynetwork: "checkfailprivacynetworknosupporttor"
    os:
      - name: android
        <<: *DEFAULT-MOBILE
---
