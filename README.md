<div align="center">

<img src="assets/icon.png" width="128" alt="Shortcut Blocker icon">

# Shortcut Blocker

**Block keyboard shortcuts in any Windows app. No scripting.**

<a href="https://github.com/msnx0/shortcut-blocker/releases/latest"><img alt="Release" src="https://img.shields.io/github/v/release/msnx0/shortcut-blocker?style=for-the-badge&color=c4302b&label=release"></a>
<a href="https://github.com/msnx0/shortcut-blocker/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/msnx0/shortcut-blocker/total?style=for-the-badge&color=c4302b&v=2"></a>
<a href="https://buymeacoffee.com/msnx0"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy_me_a_coffee-support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>

<a href="https://github.com/msnx0/shortcut-blocker/releases/latest"><img alt="Platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4?style=flat-square"></a>
<a href="#polski"><img alt="Languages" src="https://img.shields.io/badge/languages-EN%20%7C%20PL-2ea44f?style=flat-square"></a>
<a href="LICENSE"><img alt="License" src="https://img.shields.io/badge/license-freeware-953B00?style=flat-square"></a>
<a href="https://github.com/msnx0/shortcut-blocker/stargazers"><img alt="Stars" src="https://img.shields.io/github/stars/msnx0/shortcut-blocker?style=flat-square&logo=github"></a>
<a href="https://github.com/msnx0/shortcut-blocker/issues"><img alt="Issues" src="https://img.shields.io/github/issues/msnx0/shortcut-blocker?style=flat-square&logo=github"></a>

[**⬇ Download**](https://github.com/msnx0/shortcut-blocker/releases/latest) · [Features](#-features) · [How to use](#-how-to-use) · [Polski](#polski)

<img src="assets/screenshot.png" width="720" alt="Shortcut Blocker main window">

</div>

---

## ✨ Features

| Feature | Description |
|---|---|
| ⌨️ **Easy setup** | Press the shortcut you want to block, pick the app, click Add |
| 🎯 **Per application** | Block everywhere or only in a chosen program |
| 🔁 **On/off hotkey** | Ctrl+Shift+F12 by default, with an on-screen notice |
| 🌍 **Two languages** | English and Polish |
| 🔒 **Private** | Sends nothing over the internet and does not record your keys |

## 🚀 How to use

1. Download `ShortcutBlocker-Setup.exe` (or the portable `ShortcutBlocker.exe`) from [Releases](https://github.com/msnx0/shortcut-blocker/releases/latest).
2. Click the shortcut field and press a key combination.
3. Choose an application and click **Add**.

> [!NOTE]
> Ctrl+Alt+Del and Win+L cannot be blocked. Not tested with anti-cheat software.

## 🛡️ Code signing and antivirus

The files are **not digitally signed yet**, so Windows SmartScreen may show a warning. Some antivirus engines may also flag them. I believe these are false positives: the program uses a low-level keyboard hook to block shortcuts, but it does not record keys and has no network features.

| File (v2.0.0) | VirusTotal on 30 Dec 2026 |
|---|---|
| `ShortcutBlocker-Setup.exe` | [2 of 67 engines (SecureAge, Trapmine)](https://www.virustotal.com/gui/file/a0c0ceb3a99a26283942d8166ad8ad06e313120e5fd13cd9da342986fe8271b0) |
| `ShortcutBlocker.exe` | [1 of 69 engines (Microsoft, Wacatac ML detection), reported to Microsoft](https://www.virustotal.com/gui/file/6ae6ebd7cd5230cb17a048e671eca8d28ea878d714192b73c76bbba1cdf593b3) |

Results can change over time, so open the links to see the current report. Please do not turn off your antivirus to run the program.

<details>
<summary><b>SHA-256 checksums (v2.0.0)</b></summary>

```
a0c0ceb3a99a26283942d8166ad8ad06e313120e5fd13cd9da342986fe8271b0  ShortcutBlocker-Setup.exe
6ae6ebd7cd5230cb17a048e671eca8d28ea878d714192b73c76bbba1cdf593b3  ShortcutBlocker.exe
```
</details>

---

<a id="polski"></a>
## 🇵🇱 Polski

**Blokada Skrótów** to darmowy program dla Windows 10/11, który blokuje wybrane skróty klawiszowe, wszędzie albo tylko w wybranej aplikacji.

1. Pobierz instalator lub wersję przenośną z [Releases](https://github.com/msnx0/shortcut-blocker/releases/latest).
2. Kliknij pole skrótu i naciśnij kombinację.
3. Wybierz aplikację i kliknij **Dodaj**.

Blokadę włączasz i wyłączasz przez Ctrl+Shift+F12. Program niczego nie wysyła przez internet i nie zapisuje wciskanych klawiszy. Nie da się zablokować Ctrl+Alt+Del ani Win+L.

**Brak podpisu cyfrowego:** pliki nie są jeszcze podpisane, więc Windows może wyświetlić ostrzeżenie, a niektóre antywirusy mogą je oznaczyć. Uważam to za fałszywe alarmy. Skany z 30.12.2026: [instalator, 2 z 67](https://www.virustotal.com/gui/file/a0c0ceb3a99a26283942d8166ad8ad06e313120e5fd13cd9da342986fe8271b0) i [wersja przenośna, 1 z 69](https://www.virustotal.com/gui/file/6ae6ebd7cd5230cb17a048e671eca8d28ea878d714192b73c76bbba1cdf593b3) (wykrycie Microsoftu zgłoszone). Nie wyłączaj antywirusa, żeby uruchomić program.

---

<div align="center">

### ☕ Support

If you find this program useful, you can buy me a coffee.<br>
Jeśli program Ci się przydaje, możesz postawić mi kawę.

<a href="https://buymeacoffee.com/msnx0"><img alt="Buy me a coffee" src="https://img.shields.io/badge/Buy_me_a_coffee-support-FFDD00?style=for-the-badge&logo=buymeacoffee&logoColor=black"></a>

Made by [msnx0](https://github.com/msnx0)

</div>
