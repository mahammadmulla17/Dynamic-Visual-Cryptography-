# Presentation Script
## Dynamic Visual Cryptography for Secure Image Transmission

**How to use this script:** Read the normal text. Do not read the bold headings aloud. Speak slowly and pause for one second at every stage change. The main script takes about 8 to 9 minutes at a comfortable speed. If you have only 5 to 6 minutes, read the opening, Stage 1, Stage 3, Stage 6, Stage 7, and Results. Skip the second paragraph of Stage 3, the Stage 5 fault list, and the Algorithms section. If you have the full 10 minutes, read everything and show the demo. Appendix A has demo steps, Appendix B has likely questions and answers, and Appendix C has pronunciation help.

---

## 0:00 — Opening (about 35 seconds)

Good morning everyone. My name is ______, and today I will present my project: **Dynamic Visual Cryptography for Secure Image Transmission**.

The main idea is simple. We want to send a secret image safely over a network. Even if an attacker sees the data, the image must stay secret. And if someone changes the data, our system must detect it. My project shows this complete process in a live dashboard.

## 0:35 — Problem and motivation (about 40 seconds)

Why is this important? Today we share many images: personal photos, medical images, ID cards, and business documents. We need three things. The image must stay private. No single leaked piece should reveal it. And any change during transmission must be detected. Our project answers all three by combining visual cryptography with modern authenticated encryption.

## 1:15 — What is visual cryptography? (about 45 seconds)

In visual cryptography, we split a secret image into pieces called **shares**. Each share alone looks like random noise. When we put the correct number of shares together, the secret appears.

The minimum number is called the **threshold**, written as **(k, n)**. Here, k is the minimum number of shares needed, and n is the total number of shares. In the main demo we use **(2, 2)**. There are two shares, and both are required. One share alone gives nothing.

## 2:00 — Project overview (about 25 seconds)

The project has **seven stages**: input image, prism-inspired preprocessing, XOR share split, AES-256-GCM encryption, secure channel, receiver checks, and XOR reconstruction. Let me explain each stage.

## 2:25 — Stage 1: Input image (about 30 seconds)

First, the user selects or uploads an image. The system decodes it, fixes the EXIF orientation, and flattens transparency onto a white background. It converts the image into a standard RGB array. It also records the image mode, size, and a SHA-256 fingerprint. The fingerprint proves later that the output is exactly the same as the input.

## 2:55 — Stage 2: Prism-inspired spectral preprocessing (about 45 seconds)

The second stage is inspired by a prism. A prism splits white light into seven colours. In the same way, we map the RGB image into **seven simulated spectral bands** at 400, 450, 500, 550, 600, 650, and 700 nanometres. The mapping is a matrix multiplication with fixed spectral weights. Each band highlights a different part of the colour spectrum.

I want to be clear: these bands are **simulated from RGB**. They are for teaching and visualization, not measurements from a real multispectral camera. The seven bands are also the input of our CNN.

## 3:40 — Stage 3: XOR share split (about 55 seconds)

Next, we split the image into two shares. **Share A is fresh random noise.** **Share B is the secret image XOR Share A.** XOR is a bit operation. Same bits give zero, different bits give one. So the secret XOR random noise gives random noise. And Share A XOR Share B cancels the noise and returns the secret exactly.

This gives perfect secrecy. Share A alone is random. Share B alone is also random. An attacker needs both shares.

The project also includes a general library with **k out of n** sharing using **Shamir's secret sharing over GF(256)** and **Lagrange interpolation**. For OR stacking, it uses the **Chen–Tsao random-grid method** with **Floyd–Steinberg halftoning**.

## 4:35 — Stage 4: AES-256-GCM encryption (about 55 seconds)

Now both shares are encrypted. We use **AES-256-GCM**. GCM gives confidentiality and integrity together. Confidentiality means nobody can read the share. Integrity means nobody can change it without detection.

For each share, we derive a separate key with **HKDF-SHA256**. We use a fresh 128-bit salt and a 96-bit nonce. The metadata, such as protocol version, transfer ID, share ID, shape, and data type, is attached as **additional authenticated data**. This binds the share to its transfer, so an attacker cannot swap shares or reuse an old one. The master key is fresh for every session and is never logged.

## 5:30 — Stage 5: Secure channel (about 45 seconds)

The fifth stage simulates the network channel. The two encrypted packets are sent separately. For testing, we can inject faults. We can **drop** a packet, **delay** it, **flip** one bit, **crop** it, **substitute** it with the other share's packet, or **replay** an old packet. We can also set how many retries are allowed.

The receiver accepts or rejects each packet separately. If a packet fails, only that packet is retransmitted.

## 6:15 — Stage 6: Receiver checks (about 50 seconds)

When a packet arrives, the receiver performs two checks.

First, **AES-GCM checks the authentication tag**. If even one bit was changed, if the packet was cropped, or if the transfer ID is old, the check fails and the share is rejected. Decryption only happens after this check passes.

Second, a small convolutional neural network classifies each decrypted share as **genuine**, **noisy**, or **tampered**. The network is called **ShareCNN**. It has three convolution layers with 24, 48, and 64 filters, plus batch normalization, ReLU, max pooling, dropout, and a linear classifier. Its input is the 7-band spectral version of a 64 by 64 crop.

The CNN is only a secondary demo check. The real security comes from AES-GCM.

## 7:05 — Stage 7: XOR reconstruction (about 35 seconds)

If both shares pass, the receiver XORs them together. Because Share B was created as secret XOR Share A, the result is the original image, **bit for bit**.

The dashboard then shows PSNR, SSIM, and MAE. For an exact match, PSNR is infinite, SSIM is one, and MAE is zero. It also shows the attacker's view: Share A alone, which is only noise.

## 7:40 — Algorithms and techniques used (about 45 seconds)

Let me summarise the techniques.

For splitting: **XOR share splitting**, **Shamir's secret sharing over GF(2^8)** with **Lagrange interpolation**, and the **Chen–Tsao random-grid method** for OR-based visual cryptography.

For security: **AES-256-GCM**, **HKDF-SHA256**, **SHA-256 tags**, **HMAC comparison**, and a **freshness window** against replay.

For machine learning: a **convolutional neural network** trained with **AdamW** and cross-entropy loss.

For analysis: **PSNR**, **SSIM**, **Shannon entropy**, **Pearson correlation**, **NPCR**, and **UACI**.

The implementation uses **Python, NumPy, Pillow, PyTorch, the cryptography library, and Streamlit**.

## 8:25 — Results (about 45 seconds)

Our benchmark uses eight test images and five thresholds: (2,2), (2,3), (3,3), (3,5), and (4,5), with both XOR and OR modes.

The XOR path is **bit-exact in all 40 sessions**. PSNR is above 30 dB, and SSIM is above 0.90. Share entropy is above 7.9 bits per pixel, with a minimum of 7.9967. Share-to-secret correlation is within plus or minus 0.05. Cross-session NPCR is above 99 percent, with a minimum of 99.551 percent. Tamper detection succeeded in **192 out of 192 cases**. And with only k minus one shares, correlation with the secret stays below 0.05.

For (2,2) XOR, encoding takes about 0.6 milliseconds, verification about 1.9 milliseconds, and decoding about 0.1 milliseconds.

## 9:10 — Limitations (about 20 seconds)

Our project also has limits. The spectral bands are simulated, not captured by a real sensor. The network channel is simulated locally. And the CNN is a demo check, not a replacement for cryptography.

## 9:30 — Conclusion (about 30 seconds)

To conclude: this project shows a complete system for secure image transmission. It combines visual cryptography, authenticated encryption, fault testing, and a neural network check. The secret is never visible from one share. Tampering is always detected. And recovery is bit-exact.

Thank you for listening. I am happy to answer your questions.

---

# Appendix A — Demo steps (if you show the dashboard)

1. Open the app with `streamlit run app.py`.
2. Select a sample image in the sidebar.
3. Keep the threshold at (2, 2).
4. Press **Run session**.
5. Show the seven stage cards, the two shares, and the scorecard.
6. Point at Share A and say: "This is the attacker's view. It is only noise."
7. Optional: open **Transmission faults**, choose `flip` on channel 2, and run again. The receiver rejects the packet, and reconstruction is blocked.
8. Optional: open **History & replay** and replay the clean session. The output is bit-exact.

# Appendix B — Likely questions and simple answers

**Q: What is the difference between visual cryptography and normal encryption?**
A: Normal encryption hides one file behind a key. Visual cryptography splits the secret into shares. One share alone reveals nothing. A fixed number of shares is required to recover the image.

**Q: Why do you need AES-GCM if XOR shares are already secure?**
A: XOR gives secrecy, but not integrity or authentication. AES-GCM proves that the share was not changed and that it belongs to the correct transfer.

**Q: What is a nonce?**
A: A nonce is a number used only once. Here it is 96 bits and fresh for every packet. It prevents the same key from producing the same ciphertext twice.

**Q: What is HKDF?**
A: HKDF is a key derivation function. It takes the master key and produces a separate key for each share and each transfer.

**Q: Is the CNN doing the security?**
A: No. The CNN is a secondary demonstration check. AES-GCM is the real security control.

**Q: What is NPCR?**
A: Number of Pixels Change Rate. It measures how many pixels change when the same image is shared again with a new random seed. A value above 99 percent means the shares look unrelated across sessions.

**Q: Can one share be used to guess the image?**
A: No. One share is uniformly random noise and is statistically independent of the secret.

**Q: What are the limitations?**
A: The spectral bands are simulated. The channel is simulated. The CNN is only a demo check. Live video and multiple secrets per share set are out of scope.

# Appendix C — Pronunciation help

- cryptography — krip-TOG-ra-fee
- threshold — THRESH-old
- Shamir — sha-MEER
- Lagrange — la-GRAHNJ
- nonce — nonss
- entropy — EN-tro-pee
- neural — NYOO-ral
- spectral — SPEK-tral
- coefficient — ko-ee-FISH-ent
- authenticated — aw-THEN-ti-kay-ted
