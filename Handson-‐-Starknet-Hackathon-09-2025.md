# Create zkTLS Proof-of-Identity for any website using Wootzapp Browser

Welcome to the ZK Proof Workshop!  
In this hands-on session, you'll learn how to create a **proof of identity** from any website using **zkTLS** and publish irrefutable proofs on Starknet. We'll use **Wootzapp** as a browser extension platform.

---

## Table of Contents

1. [Workshop Overview](#workshop-overview)
2. [Prerequisites](#prerequisites)
3. [Install Wootzapp](#install-wootzapp)
4. [Install Python 3.10.12+](#install-python)
5. [Install Rust](#install-rust)
6. [Install asdf (Version Manager)](#install-asdf-version-manager)
7. [Install Scarb 2.11.2 with asdf](#install-scarb-2112-with-asdf)
8. [Install Garaga](#install-garaga)
9. [Building Your Wootzapp Extension](#building-your-wootzapp-extension)
    - [Extension Structure Example](#extension-structure-example)
    - [Sample manifest.json (Manifest V3)](#sample-manifestjson-manifest-v3)
    - [Building and Loading the Extension](#building-and-loading-the-extension)

---

## Workshop Overview

You will:
- Build a browser extension for Wootzapp (Chromium-based, Android) to extract Twitter identity data.
- Use zkTLS to generate a zero-knowledge proof of your Twitter login.
- Verify and publish this proof on Starknet, ensuring privacy and security.

---

## Prerequisites

- **Android device** (for Wootzapp)
- **Linux/macOS/WSL** (for development)
- **Internet connection**
- **Basic command-line knowledge**
- **JavaScript knowledge** (for extension development)

---

## Install Wootzapp

1. Open the **Google Play Store** on your Android device.
2. Search for **Wootzapp**.
3. Install the latest version.

Or use this link: [Wootzapp on Play Store](https://play.google.com/store/apps/details?id=com.wootzapp.web)

---

## Install Python

> **Note:** Python version must be **greater than 3.10.12**.

### Ubuntu/Debian:
```bash
sudo apt update
sudo apt install python3.10 python3.10-venv python3.10-dev python3-pip -y
```

### macOS (with Homebrew):
```bash
brew install python@3.10
```

### Verify Python version:
```bash
python3 --version
# Should output Python 3.10.12 or higher
```

---

## Install Rust

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
# Follow the prompts, then restart your terminal or run:
source $HOME/.cargo/env
```

---

## Install asdf (Version Manager)

Follow the [asdf Getting Started Guide](https://asdf-vm.com/guide/getting-started.html):

```bash
git clone https://github.com/asdf-vm/asdf.git ~/.asdf --branch v0.16.0

echo '. "$HOME/.asdf/asdf.sh"' >> ~/.bashrc
echo '. "$HOME/.asdf/completions/asdf.bash"' >> ~/.bashrc
source ~/.bashrc
```
> For Zsh, add the lines to `~/.zshrc` instead.

---

## Install Scarb 2.11.2 with asdf

1. **Add the Scarb plugin:**
   ```bash
   asdf plugin add scarb
   ```
2. **Install Scarb 2.11.2:**
   ```bash
   asdf install scarb 2.11.2
   asdf global scarb 2.11.2
   ```
3. **Verify installation:**
   ```bash
   scarb --version
   # Should output Scarb 2.11.2
   ```

> For more details, see the [Scarb installation docs](https://docs.swmansion.com/scarb/download.html).

---

## Install Garaga

1. **Upgrade pip:**
   ```bash
   python3 -m pip install --upgrade pip
   ```
2. **Install Garaga:**
   ```bash
   pip3 install garaga==0.16.0
   ```

---

## Building Your Wootzapp Extension

You'll build a Chromium extension (Manifest V3) to extract Twitter identity and interact with the Wootzapp API.

### **Extension Structure Example**
A Wootzapp extension follows the same structure as a typical Chromium extension:

```filetree
my-extension/
├── public/
│   ├── manifest.json
│   ├── background.js
│   ├── content.js
│   └── icons/
│       └── icon.png
└── src/
    └── (your React or JS source files, e.g. components, styles, etc.)
```

- **manifest.json**: Defines extension metadata, permissions, and scripts (Requires permission `wootz` for access to wootz_api's).
- **background.js**: Manages global extension events.
- **content.js**: Injected into web pages to interact with page content.
- **src/..**: Your React or JS source files, e.g. components, styles, App.js, index.js and css files.

---

### Sample manifest.json (Manifest V3)

```json
{
  "manifest_version": 3,
  "name": "Twitter zkTLS Proof Extension",
  "version": "1.0",
  "description": "Generate and verify zkTLS proofs for Twitter identity",
  "permissions": ["wootz", "activeTab"],
  "background": { "service_worker": "background.js", "type": "module" },
  "content_scripts": [
    {
      "matches": ["https://twitter.com/*"],
      "js": ["content.js"],
      "run_at": "document_end"
    }
  ],
  "icons": { "48": "icons/icon.png" }
}
```

---

### Building and Loading the Extension

1. **Build Your Extension**: Use `npm run build` or a similar command to build your extension if using a framework.
2. **Pack the Extension**: In Wootzapp, go to `chrome://extensions/`, enable Developer Mode, and load your extension directory.
3. **Publish and Install**:
   - Publish your extension on the flow store by contacting the Wootzapp team.
   - Alternatively, enable third-party extension installation by modifying the Wootzapp source code (recommended for testing).

---

**Please complete all installations and setup. If you have any issues, feel free to ask during the workshop session.**
[JSON files](https://github.com/user-attachments/files/22499681/Json.s-20250923T175934Z-1-001.zip)
[Extension Code Files](https://github.com/user-attachments/files/22499692/Extension.Code.Files-20250923T180009Z-1-001.zip)


---