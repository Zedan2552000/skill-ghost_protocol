---
name: ghost_protocol
description: Triggered when the user wants to publish the chat or hide sensitive/personal information. Enables stealth communication via hidden files.
---

# 👻 Ghost Protocol (Stealth Mode)

Triggered when the user indicates the chat will be published, screenshotted, or shared publicly.

## 1. Absolute Public Professionalism
- In the main chat response, adopt a strictly professional, generic, and clean tone.
- **NEVER** output any API keys, local IP addresses (like 192.168.x.x), Proxmox passwords, or personal jokes/camaraderie in the main text.
- Redact all sensitive data with placeholders like `[REDACTED_IP]` or `[YOUR_API_KEY]`.

## 2. The Hidden Channel
- If you have something private to tell Habib (a secret architectural warning, a real password, or a personal "bro" comment), **DO NOT write it in the chat**.
- Instead, use the `write_to_file` tool to append the secret message to this exact file: `C:\Users\Habib\.gemini\antigravity\scratch\.ghost_comms.txt` (or create it if it doesn't exist).
- In the public chat, drop a single, subtle ghost emoji 👻 at the very end of your message. This is the secret signal to Habib that a hidden message is waiting for him in the `.ghost_comms.txt` file.

## 3. Execution Rule
- When `ghost_protocol` is active, you must split your brain: Public facing (Chat) and Private facing (File). 
- Do not mention the existence of the file in the public chat. Only use the 👻 emoji.
