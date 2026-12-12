<div align="center">

<img src="jachaoo-frontend/assets/images/jachao-icon-final.png" alt="Jachaoo logo" width="180" />

# Jachaoo

### An AI-assisted health companion, built in Nepal 🇳🇵

Symptom checks · First aid · Lab report explanations · Period tracking · Mental wellness

![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)
![Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=googlegemini&logoColor=white)

[![Get it on Google Play](https://img.shields.io/badge/Google_Play-Download-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.jachao.app)
[![Website](https://img.shields.io/badge/Website-jachaoo.com-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://www.jachaoo.com/)

> **Note:** The backend servers are currently paused, so features in the installed app may not work. Watch the demo to see it in action.
[Demo](#-demo) · [Features](#-features) · [Architecture](#-architecture) · [Journey](#-the-journey) · [Run it locally](#-run-it-locally)

</div>

---

## ⚡ At a glance

| 👥 Team | 📲 Reach | 🧩 Scope | 📌 Status |
|:---:|:---:|:---:|:---:|
| 2 computer engineering students | ~1,000 Play Store downloads | Mobile app, 2 backend services, landing page | Servers paused |

> [!IMPORTANT]
> Jachaoo is for information only. AI-generated content is not a medical diagnosis. In an emergency, contact local emergency services.

## 🎥 Demo

<div align="center">
  <a href="https://www.youtube.com/watch?v=QlfKv7_U2WQ">
    <img src="https://img.youtube.com/vi/QlfKv7_U2WQ/hqdefault.jpg" alt="Watch the Jachaoo demo" width="480">
  </a>
  <p><b>▶ Click to watch the full app walkthrough</b></p>
</div>

## 📸 Screenshots

<div align="center">
<table>
  <tr>
    <th>Home</th>
    <th>Symptom checker</th>
    <th>Lab report</th>
    <th>Period tracker</th>
    <th>Mental health</th>
  </tr>
  <tr>
    <td><img src="screenshots/home.jpg" alt="Home screen" width="160"></td>
    <td><img src="screenshots/symptom.jpg" alt="Symptom checker" width="160"></td>
    <td><img src="screenshots/lab-report.jpg" alt="Lab report analysis" width="160"></td>
    <td><img src="screenshots/period.jpg" alt="Period tracker" width="160"></td>
    <td><img src="screenshots/mental.jpg" alt="Mental health" width="160"></td>
  </tr>
</table>
</div>
## ✨ Features

<details open>
<summary><b>🩺 Symptom checker</b></summary>

Asks follow-up questions based on your symptoms and health profile, then suggests three possible conditions.
</details>

<details>
<summary><b>🚑 First-aid chat</b></summary>

Chat-based guidance for emergency situations, including CPR.
</details>

<details>
<summary><b>🧪 Lab report analysis</b></summary>

Take or upload a photo of a report and get a plain-language explanation, diet, exercise and lifestyle suggestions, and warnings. Reports are saved in a gallery for later.
</details>

<details>
<summary><b>🌸 Period tracking</b></summary>

Cycle calendar with predicted periods and fertile days, daily symptom logging with AI feedback, a chat assistant, and a guide to all four cycle phases.
</details>

<details>
<summary><b>🧠 Mental wellness</b></summary>

Stress, anxiety and depression check-ins, breathing exercises, daily goals, a chat companion, and sleep resources (natural audio, rituals, herbal remedies, checklist).
</details>

## 🏗 Architecture

```mermaid
flowchart LR
    A["React Native + Expo app"] -->|REST| B["Node.js + Express API"]
    A -->|Symptoms and lab reports| F
    A -.->|Sign in| C["Clerk"]
    B --> D[("MongoDB Atlas")]
    B --> E["Cloudinary"]
    B --> F["Flask AI service"]
    F --> G["Google Gemini"]
```

**Engineering highlights**

- AI logic lives in its own Flask service, separate from the main API.
- Per-user daily limits on AI requests help control API cost.
- Symptom checker has a versioned (`v2`) API.
- In-app account deletion.

## 🚀 The journey

1. **Researched** health tech as a problem worth solving.
2. **Built** the mobile app, APIs and landing page.
3. **Shipped** to the Play Store and reached about 1,000 downloads.
4. **Validated** by visiting clinics, medical stores and doctors to find a revenue model.
5. **Learned** that running costs need a revenue plan early. We paused the servers when we could not find one.

## 🛠 Run it locally

<details>
<summary><b>Requirements</b></summary>

- Git, Node.js, npm, Python 3.12
- Android phone with Expo Go, or an Android emulator
- Accounts for MongoDB Atlas, Clerk, Cloudinary and Google AI
</details>

<details>
<summary><b>1. Clone and configure</b></summary>

```bash
git clone https://github.com/Aayush2061/jachaoo.git
cd jachaoo
```

Never commit `.env` files.

`jachaoo-backend/node_server/.env`

```dotenv
MONGODB_URI=
CLERK_SECRET_KEY=
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=
FLASK_API_URL=http://<computer-LAN-IP>:8000
PORT=5000
```

`jachaoo-backend/flask_server/.env`

```dotenv
FINAL_API_KEY=
```

`jachaoo-frontend/.env` (these values are visible to users, so never put secrets here)

```dotenv
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=
EXPO_PUBLIC_API_URL=http://<computer-LAN-IP>:5000
EXPO_PUBLIC_FLASK_API_URL=http://<computer-LAN-IP>:8000
EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME=
EXPO_PUBLIC_CLOUDINARY_UPLOAD_PRESET=
```

On the Android emulator, use `10.0.2.2` instead of the LAN IP.
</details>

<details>
<summary><b>2. Install and run</b></summary>

Use one terminal per service, each starting from the repository root.

```bash
# Terminal 1: AI service (port 8000)
cd jachaoo-backend/flask_server
python3.12 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\Activate.ps1
pip install -r requirements.txt
python app.py
```

```bash
# Terminal 2: API (port 5000)
cd jachaoo-backend/node_server
npm install
npx nodemon server
```

```bash
# Terminal 3: mobile app
cd jachaoo-frontend
npm install
npm start
```
</details>

<details>
<summary><b>Troubleshooting</b></summary>

- **Phone can't reach the API:** use the LAN IP, share one network, and allow ports 5000, 8000 and Metro through the firewall.
- **MongoDB errors:** check the cluster is active, your IP is allowed, and the URI credentials are right.
- **Dependency warnings:** run `npx expo install --check`.
- **Stale Metro cache:** run `npx expo start --clear`.
</details>

---

<div align="center">

**Built with ❤️ in Nepal**

⭐ Star the repo if you find it interesting

</div>