## Introduction

This document provides a comprehensive guide for developers who want to build and install extensions on Wootzapp. It also explains how to generate zero-knowledge proofs (ZK proofs) via the built-in Wootz API, parse and filter the returned proof data, and verify proofs with your system.

## Prerequisites

* **Wootzapp Browser**: Ensure you have the latest build of Wootzapp for Android with extension support enabled.
* **Basic Extension Knowledge**: Familiarity with standard Chromium extension structure (manifest, background scripts, content scripts).
* **Understanding of ZK Proof Workflows**: You should be comfortable with the general concept of generating and verifying proofs of data integrity.

## 1. Creating an Extension for Wootzapp

### 1.1 Extension Structure

A Wootzapp extension follows the same structure as a typical Chromium extension:

```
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

* **manifest.json**: Defines extension metadata, permissions, and scripts (Requires permission `wootz` for access to wootz_api's).
* **background.js**: Manages global extension events.
* **content.js**: Injected into web pages to interact with page content.
* **src/..**: Your React or JS source files, e.g. components, styles, App.js, index.js and css files.

### 1.2 manifest.json Example

```json
{
  "manifest_version": 3,
  "name": "My ZK Extension",
  "version": "1.0",
  "description": "Generate and verify ZK proofs for page content",
  "permissions": ["wootz", ....],
  "background": { "service_worker": "background.js", "type": "module" },
  "content_scripts": [
    {
      "matches": ["<all_urls>"],
      "js": ["content.js"],
      "run_at": "document_end"
    }
  ],
  "icons": { "48": "icons/icon.png" }
}
```

## 2. Installing and Enabling the Extension on Wootzapp

1. **Build Your Extension**: Using the command `npm run build` or similar command to build your extension.
2. **Pack the extension**: Using developer mode on `chrome://extensions/` on chrome, you can pack your extension to generate a installable `extension.crx` file.
3. **Publish and install**:
   * Publish your extension on flow store by contacting the Wootzapp team so that you can install it.
   * Alternatively, you can enable third_party extension installation by modifying the Wootzapp source code (Recommended for testing).

## 3. Generating ZK Proofs via Wootz API

To generate a proof for the current page, call the Wootz API:

```js
chrome.wootz.generateZKProof(
  currentUrl,        // string: the URL of the page to prove
  pageContent,       // string: raw HTML or text content of the page
  function(result) { // callback invoked with the proof data
    // result is a superset JSON containing proof, verification key, and public inputs
    // e.g., { proof: {...}, verification_key: {...}, public_inputs: {...} }
    handleProofResult(result); // You can now handle the json according to your needs.
  }
);
```

### 3.1 Parameters

* **currentUrl** (`string`): The URL of the webpage for which the proof is generated.
* **pageContent** (`string`): The HTML or text content to include in the proof.
* **callback(result)** (`function`): A function that receives the superset JSON object.

## 4. Parsing and Filtering the Superset JSON

The `result` object contains three sub-objects:

* `proof`: The generated proof data.
* `verification_key`: The verification key needed to check the proof.
* `public_inputs`: The public inputs used in proof generation or verification.

Example handler in `zk-proof-handler.js`:

```js
function handleProofResult(result) {
  const { proof, verification_key, public_inputs } = result;

  // Filter only the fields required for your system
  const filteredProof = {
    a: proof.a,
    b: proof.b,
    c: proof.c,
  };

  const filteredVK = {
    alpha: verification_key.alpha,
    beta: verification_key.beta,
    gamma: verification_key.gamma,
  };

  const filteredPublic = {
    inputs: public_inputs.inputs
  };

  // Combine into your required format
  const myProofFormat = {
    proof: filteredProof,
    vk: filteredVK,
    public: filteredPublic
  };

  // Send to your verification endpoint or module
  verifyMyProof(myProofFormat);
}
```

## 5. Verifying the Proof

You can verify the filtered proof JSON using any verification library, service or CLI.\
Ensure your verifier accepts the following JSON structure:

```json
{
  "proof": {
    "a": [...],
    "b": [...],
    "c": [...]
  },
  "vk": {
    "alpha": [...],
    "beta": [...],
    "gamma": [...]
  },
  "public": {
    "inputs": [...]
  }
}
```

---

With this guide, developers can build Wootzapp extensions, generate and process ZK proofs via the Wootz API, and verify proofs in any environment. For further questions or contributions, refer to the Wootzapp developer community or the project's GitHub repository.

Check out the official website: https://www.wootzapp.com/

Please join our [discord](https://discord.gg/n9dqrRzJ8V)
