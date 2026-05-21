# LAB 3 — Capture Android Traffic with Burp Suite

> Omayma El Yamani

---

##  Lab Objective

Learn how to configure a Burp Suite proxy to intercept and view network traffic from an Android Emulator.

---

##  Required Materials

- Burp Suite 
- Android Emulator (from Android Studio)
- Browser inside the emulator

---

##  Quick Start

### 1. Launch Burp Suite

Open Burp. Go to **Proxy** → **Options** tab.

Check that a listener is active on port **8080**.

<img width="993" height="256" alt="image" src="https://github.com/user-attachments/assets/480a6c38-66ab-442a-8906-207f61a9ee0d" />

> In the image: the `*:8080` listener is enabled ("Running" box checked).

---

### 2. Export Burp Certificate (for HTTPS)

In the same window, click **Import / export CA certificate** → **Export as DER**.

Save the `burp.der` file to your desktop. You will install it later in the emulator.

---

### 3. Find Your PC's IP Address

For an Android Emulator, your PC's address is always: **`10.0.2.2`**

> This is a special address that the emulator recognizes to reach your computer.

---

### 4. Configure Proxy in the Emulator

Inside the Android emulator:

1. **Settings** → **Network & Internet** → **Wi-Fi**
2. Click on **AndroidWifi**
3. **Proxy** → **Manual**
4. Fill in:
   - Hostname: `10.0.2.2`
   - Port: `8080`
5. Click **Save**

<img width="281" height="516" alt="image" src="https://github.com/user-attachments/assets/bd5f355d-2d63-487e-a3f3-7da94eb63a0f" />


---

### 5. Test HTTP Capture

In the emulator, open the browser and go to: `http://neverssl.com`

Return to Burp → **Proxy** tab → **HTTP History**.

You should see the request appear.

**If nothing appears:** check that proxy is set to "Manual" and that the Burp listener is active.

---

### 6. Analyze a Request

Click on a request in the history. Look at the **Raw** tab:

You will see:
- The method (GET or POST)
- The full URL
- Headers (User-Agent, Cookie, etc.)

---

### 7. Enable Interception (Blocking Mode)

1. Go to **Proxy** → **Intercept**
2. Click **Intercept is off** to switch it **on**
3. Refresh the page in the emulator
4. The request stays blocked in Burp
5. Click **Forward** to release it
6. **Immediately disable interception**

> ⚠️ Do not leave interception on, otherwise your browser will stop loading pages.

---

### 8. Install the Certificate for HTTPS

To see HTTPS traffic (like `https://google.com`), the emulator must trust Burp's certificate.

**Installation steps:**

1. Drag and drop the `burp.der` file into the emulator
2. Go to **Settings** → **Security** → **Install a certificate**
3. Choose **CA certificate**
4. Select the `burp.der` file

<img width="400" height="300" alt="image" src="https://github.com/user-attachments/assets/366be134-4129-4269-9845-430c590ad6f6" />

> The image shows 3 options. Choose **CA certificate**.

After installation, you will be able to see HTTPS traffic in plain text inside Burp.

---

### 9. Produce a Mini Report

Create a short document (1 page) containing:

- Your configuration: IP `10.0.2.2` and port `8080`
- A screenshot of Burp history
- A screenshot of a request with its headers
- Sensitive data you observe (cookies, parameters)
- A few simple recommendations (use HTTPS, secure cookies)

---

### 10. Clean Up at the End

When you are done:

1. Set proxy back to **None** in the emulator

<img width="524" height="410" alt="image" src="https://github.com/user-attachments/assets/cef44e5e-cffe-448a-a92a-48569e092b33" />

2. Uninstall Burp certificate: **Settings** → **Security** → **Trusted credentials** → **User** → delete the certificate
3. Close Burp

---

## ✅ Final Checklist

- An HTTP request appears in Burp history
- Android proxy is set to "Manual" with `10.0.2.2:8080`
- Interception was tested then disabled
- CA certificate was installed (for HTTPS)
- Cleanup was completed

---

*Lab completed by Omayma El Yamani*
