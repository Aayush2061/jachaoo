# Jachaoo

Jachaoo is a health and wellness mobile app built by computer engineering students in Nepal. It brings together AI-assisted health information, first-aid guidance, lab-report explanations, menstrual-cycle tracking, and sleep and mental-wellness resources.

> **Health notice:** Jachaoo is for informational purposes only. AI-generated content is not a medical diagnosis or a substitute for a qualified health professional. In an emergency, contact local emergency services.

## Project components

- **Mobile app:** React Native, Expo, Expo Router, and Clerk authentication (`jachaoo-frontend/`)
- **API server:** Node.js, Express, MongoDB/Mongoose, Clerk, and Cloudinary (`jachaoo-backend/node_server/`)
- **AI API:** Flask and Google Generative AI (`jachaoo-backend/flask_server/`)

## Requirements

- Git
- Node.js and npm
- Python 3.12 (the Flask project specifies this in `.python-version`)
- An Android phone with Expo Go or an Android emulator. iOS Simulator requires macOS and Xcode.
- Accounts/credentials for MongoDB Atlas, Clerk, Cloudinary, and Google AI (for the features that use them)

## Clone and configure

Clone the repository, then enter the project folder:

```bash
git clone https://github.com/Aayush2061/jachaoo.git
cd jachaoo
```

Create local environment files; they are intentionally not included in the repository. **Never commit or share `.env` files, API keys, database passwords, or private keys.**

### 1. Node.js API environment

Create `jachaoo-backend/node_server/.env` with these variables:

```dotenv
MONGODB_URI=<your MongoDB Atlas connection URI>
CLERK_SECRET_KEY=<your Clerk secret key>
CLOUDINARY_CLOUD_NAME=<your Cloudinary cloud name>
CLOUDINARY_API_KEY=<your Cloudinary API key>
CLOUDINARY_API_SECRET=<your Cloudinary API secret>
FLASK_API_URL=http://<computer-LAN-IP>:8000
PORT=5000
```

Get the MongoDB URI from Atlas **Connect → Drivers** after creating a database user and allowing your client IP in Network Access. Replace the URI password placeholder with that database user's password; URL-encode special characters in it. Get Clerk and Cloudinary credentials from their respective dashboards.

### 2. Flask environment

Create `jachaoo-backend/flask_server/.env`:

```dotenv
FINAL_API_KEY=<your Google AI API key>
```

### 3. Expo environment

Create `jachaoo-frontend/.env`:

```dotenv
EXPO_PUBLIC_CLERK_PUBLISHABLE_KEY=<your Clerk publishable key>
EXPO_PUBLIC_API_URL=http://<computer-LAN-IP>:5000
EXPO_PUBLIC_FLASK_API_URL=http://<computer-LAN-IP>:8000
EXPO_PUBLIC_CLOUDINARY_CLOUD_NAME=<your Cloudinary cloud name>
EXPO_PUBLIC_CLOUDINARY_UPLOAD_PRESET=<your Cloudinary unsigned upload preset>
```

Use the computer's LAN IP address (not `localhost`) when running Expo Go on a physical phone, and connect the phone and computer to the same network. For the Android emulator, the host computer is usually reachable at `10.0.2.2`; use that host in the API URLs instead. `EXPO_PUBLIC_` values are bundled into the app and are visible to users, so **never put secrets** (such as Cloudinary API secrets, Clerk secret keys, or database credentials) in the Expo environment file.

## Install dependencies

Run each command from the indicated directory:

```bash
cd jachaoo-backend/node_server
npm install
```

```bash
cd ../flask_server
python3.12 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

```bash
cd ../../jachaoo-frontend
npm install
```

On Windows PowerShell, activate the virtual environment with `venv\Scripts\Activate.ps1` instead of `source venv/bin/activate`.

## Run locally

Start each service in its own terminal, from the repository root.

**Terminal 1 — Flask AI API:**

```bash
cd jachaoo-backend/flask_server
source venv/bin/activate
python app.py
```

Flask listens on port `8000`.

**Terminal 2 — Node.js API:**

```bash
cd jachaoo-backend/node_server
npx nodemon server
```

The API listens on port `5000` and connects to MongoDB Atlas.

**Terminal 3 — Expo mobile app:**

```bash
cd jachaoo-frontend
npm start
```

Scan the QR code using Expo Go on Android, or press `a` to open an Android emulator. Press `w` to run the web version. Keep the backend and Flask terminals running while using app features that call those services.

## Troubleshooting

- **Phone cannot reach an API:** use the computer's LAN IP in both Expo API URLs and `FLASK_API_URL`; ensure the phone and computer share a network and the firewall allows ports `5000`, `8000`, and Expo's Metro port.
- **MongoDB DNS/authentication error:** verify the Atlas cluster is active, the current IP is allowed, and `MONGODB_URI` uses the correct database user's credentials.
- **Expo reports dependency-version warnings:** use `npx expo install --check` to see which packages differ from the installed Expo SDK's expected versions.
- **Metro has stale state:** stop Expo and restart with `npx expo start --clear`.

## Tech stack

React Native · Expo · TypeScript · Node.js · Express · MongoDB · Mongoose · Flask · Google Generative AI · Clerk · Cloudinary
