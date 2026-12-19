# RME Controller for macOS

FiO Networks • [Elgato Marketplace](https://marketplace.elgato.com/product/rme-controller-for-macos-4805d54d-4d34-4f36-b392-e4f86172c12b) • [Get help](#support)

Control RME TotalMix FX from Stream Deck on your Mac. This page covers the Marketplace release of RME Controller for macOS.

## Install

1. Use macOS 13 or later, Stream Deck 7.1 or later, and an RME interface with Global OSC support in TotalMix FX.
2. Sign in to Stream Deck with the Elgato account you used for your purchase. Open [RME Controller for macOS in Elgato Marketplace](https://marketplace.elgato.com/product/rme-controller-for-macos-4805d54d-4d34-4f36-b392-e4f86172c12b) and install it through Stream Deck.
3. When prompted, choose **Install Profile(s)**. Select your device in Stream Deck, then open the profile menu and choose **RME Starter** for your model. Stream Deck can keep **Default Profile** selected after installation.
4. Open TotalMix FX and follow the connection steps below. Check that the controls reflect your mixer before making adjustments.

**Already using RME Controller?** Keep your current profile. You can use an existing layout or add individual RME actions from the Actions list. You do not need to delete your profiles or reinstall the plugin to use this guide.

## Connect TotalMix FX

For Stream Deck and TotalMix FX running on the same Mac, enable an OSC controller in TotalMix FX and select **Global OSC**. Use the following settings.

| TotalMix FX setting | Value |
| --- | --- |
| Remote host | `127.0.0.1` |
| Incoming port | `7008` |
| Outgoing port | `9008` |

Stream Deck sends controls to port 7008 and listens for feedback on port 9008. If you use custom ports, match the two directions in the plugin settings. Enable **Send Level Messages** in TotalMix FX for live peak meters.

## Troubleshooting

- **Blank keys after installation** — Check the selected device and profile. The starter is a separate layout. Look for RME Starter in the profile menu or assign an RME action to an empty key.
- **No response or missing status** — Confirm that TotalMix FX sees the interface, the OSC controller is enabled and the ports match. Check the selected channel and whether the interface supports that control.
- **No meter activity** — Check Send Level Messages and confirm that the selected channel has signal.
- **Dial controls** — Use a Stream Deck model with dials. A muted channel may need to be unmuted before a level adjustment takes effect.

## Support

Email [chris@fionetworks.com](mailto:chris@fionetworks.com) for private help, or [open a public support issue](https://github.com/kitbrown/rme-controller-macos/issues). Include your macOS, Stream Deck, plugin and TotalMix FX versions, your Stream Deck model, your RME interface and what happened.

Issues are public. Keep order information, email addresses, serial numbers, logs and private screenshots out of public reports. Please do not upload plugin files or profiles.

## Distribution

FiO Networks distributes RME Controller for macOS through Elgato Marketplace. This repository provides setup instructions and customer support only. Existing purchases and usage rights are unchanged.

© 2026 FiO Network Solutions LLC. All rights reserved. RME Controller is independently developed by FiO Networks and is not affiliated with or endorsed by RME Audio or Elgato.
