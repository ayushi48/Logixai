<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:0EA5E9,50:6366F1,100:94A3B8&height=220&section=header&text=Fog%20Mode&fontSize=64&fontColor=ffffff&fontAlignY=35&desc=Your%20first%20train%20is%20late.%20Will%20you%20make%20the%20second%3F&descAlignY=58&descSize=18&animation=fadeIn"/>

<br/>

<img src="https://readme-typing-svg.demolab.com?font=Poppins&size=22&duration=3000&pause=1000&color=0EA5E9&center=true&vCenter=true&width=700&lines=Two+trains+home+in+winter+fog%3F;Live+delay+%E2%80%A2+Early+warning+%E2%80%A2+Next+train;Safe+%E2%80%A2+At+risk+%E2%80%A2+Likely+miss;Built+on+AWS+for+WeMakeDevs+%C3%97+AWS+Winter+Hacks+2026" alt="Typing SVG" />

<br/>

<a href="https://main.dvf9ekhu670u4.amplifyapp.com">
  <img src="https://img.shields.io/badge/🚀_Live_App-0EA5E9?style=for-the-badge&logoColor=white&labelColor=6366F1" />
</a>
<a href="https://github.com/ayushi48/fog-mode">
  <img src="https://img.shields.io/badge/📦_GitHub_Repo-6366F1?style=for-the-badge&logoColor=white&labelColor=0EA5E9" />
</a>
<a href="#-writeup">
  <img src="https://img.shields.io/badge/📝_Writeup-94A3B8?style=for-the-badge&logoColor=white&labelColor=6366F1" />
</a>

<br/><br/>

<img src="https://skillicons.dev/icons?i=react,vite,tailwind,nodejs,express,aws,dynamodb,github&theme=dark" />

</div>

<br/>

## 🌫️ Fog Mode

> **Your first train is late. Will you make the second?**

Fog Mode is for people taking **two trains home in winter fog**. Enter both legs of the trip. Fog Mode watches the live delay, warns you early if your connection is at risk, and shows the next train you can take.

Built for **WeMakeDevs × AWS Winter Hacks 2026** (Fog Mode idea) by **Ayushi Kumari** and **Shubham Kumar**.

🔗 **Live app:** https://main.dvf9ekhu670u4.amplifyapp.com (click **"Log in as demo"**)

<br/>

<div align="center">

### ⚡ Fog Mode in 10 seconds

| 1️⃣ Enter | 2️⃣ Watch | 3️⃣ Get warned | 4️⃣ Switch |
|:---:|:---:|:---:|:---:|
| 🚆 Both legs of your trip | 📡 Live delay + 🌫️ fog forecast | 🔔 App, email & SMS alerts, early | 🚉 Next train you can take |

<br/>

| 🟢 **SAFE** | 🟡 **AT RISK** | 🔴 **LIKELY MISS** |
|:---:|:---:|:---:|
| *"You'll have 9 min to change. You need 8."* | *Delay is rising. Stay alert.* | *Here is your next train.* |

</div>

<br/>

## 🧭 Table of Contents

- [🔗 Quick Links](#-quick-links)
- [📝 Writeup](#-writeup)
- [✨ Features](#-features)
- [🏗️ System Architecture](#️-system-architecture)
- [🚀 Run it locally](#-run-it-locally-windows-cmd-vs-code)
- [🧠 How the "hard part" works](#-how-the-hard-part-works)
- [☁️ Deploy on AWS](#️-deploy-on-aws)
- [📁 Project structure](#-project-structure)
- [🔌 Live data sources](#-live-data-sources)
- [🙏 Credits and licences](#-credits-and-licences)
- [👥 Authors](#-authors)

<br/>

## 🔗 Quick Links

<div align="center">

| 🚀 Live App | 📦 Repository | 🧠 Hard Part | ☁️ Deploy |
|:---:|:---:|:---:|:---:|
| [Try Fog Mode →](https://main.dvf9ekhu670u4.amplifyapp.com) | [View Code →](https://github.com/ayushi48/fog-mode) | [How it works →](#-how-the-hard-part-works) | [Deploy guide →](#️-deploy-on-aws) |

</div>

<br/>

## 📝 Writeup

<table>
<tr>
<td width="50%" valign="top">

### 🚆 The problem

In December and January, thick fog in North India makes trains run **hours late**. Many people get home with two trains: for example **Delhi → Kanpur**, then **Kanpur → Patna**.

When the first train is late, they don't know if they will still catch the second one. Train status apps show one train at a time; nobody tells you *"your connection is now at risk, here is your next option"*.

Updates are also patchy: the status can be **40 minutes old**, and nobody tells you how far to trust it.

</td>
<td width="50%" valign="top">

### 👤 Who it is for

🎓 A **student** going home for the winter break

🌙 A **worker** on the night train

👨‍👩‍👧 A **family** helping an elderly parent change trains

They want one simple answer:

> **"Will I make my connection, and what do I do if not?"**

</td>
</tr>
</table>

### 🛠️ What we built

<table>
<tr>
<td width="33%" valign="top">

**🚆 Two-leg trip form**

Enter both legs of the trip. Pick real trains between any two stations (live from RailRadar) or type them in. Train 2's date fills itself in.

</td>
<td width="33%" valign="top">

**🚦 Live status card**

A live status card: **Safe / At risk / Likely miss**, with *"You'll have 9 min to change. You need 8."*

</td>
<td width="33%" valign="top">

**🔔 Smart alerts**

Smart alerts (in the app, email and SMS through Amazon SNS) that fire only when it matters, plus the next trains you can take.

</td>
</tr>
<tr>
<td width="33%" valign="top">

**🔍 "Why this status?"**

*"Why this status?"* and a decision timeline, so you can see the reasoning behind every alert.

</td>
<td width="33%" valign="top">

**🌫️ Real fog + real delays**

Real fog forecast (visibility at your stations, from Open-Meteo) and real train delays (RailRadar).

</td>
<td width="33%" valign="top">

**🎮 Fog Simulator**

A Fog Simulator to show the alert logic: fog builds up, updates drop, platform changes.

</td>
</tr>
<tr>
<td colspan="3" valign="top">

**🇮🇳 Hindi + family sharing**

Hindi and English (every word, alerts included), a family WhatsApp share and a public live link.

</td>
</tr>
</table>

### 🧩 The hard part

> 💡 *"Deciding when to send an alert when train updates are patchy and the time it takes to change platforms varies."*

We handle it in **two small, tested files**. See [How the "hard part" works](#-how-the-hard-part-works) below. In short:

- 🕰️ Old data adds a safety margin and is **never called "Safe"**
- 📈 A rising delay is **projected forward**
- ⏳ A worse status **waits for one more check** unless it is urgent
- 🚶 Change time comes from the **platform numbers** or the **traveller's own choice**

### ☁️ Where AWS fits

Everything runs on AWS in **one Region (`ap-southeast-2`)**, deployed with **AWS SAM**:

| | AWS service | Its job in Fog Mode |
|:-:|:--|:--|
| ⏱️ | **Amazon EventBridge** | Runs the checker every 2 minutes, day and night |
| ⚡ | **AWS Lambda** | `api` (the REST API), `checker` (checks every active trip, decides alerts), `preSignUp` (Cognito trigger) |
| 🗄️ | **Amazon DynamoDB** | Trips, alerts, decision timeline, share links (with TTL so old trips clean themselves up) |
| 📣 | **Amazon SNS** | Email and SMS alerts to the traveller and their family |
| 🚪 | **Amazon API Gateway (HTTP API)** | Public routes + routes protected by a Cognito JWT authorizer |
| 🔐 | **Amazon Cognito** | Sign up, log in, demo account |
| 🌐 | **AWS Amplify Hosting** | Hosts the React website |
| 📜 | **AWS SAM / CloudFormation** | The whole backend is one template (`template.yaml`) |
| 🧠 | **Amazon Bedrock** *(optional)* | The AI helper can use a Bedrock model; without one it uses built-in rules |

> [!TIP]
> **Local mode** (`npm run dev`) runs the same code with an in-memory store and console alerts, so it works with **no AWS account**.

### 🤖 Built with AI tools

We used **Claude Code (Anthropic)** as a coding assistant for code, tests, UI work, deployment scripts and docs. The idea, the alert rules and every decision were reviewed and tested by us.

<br/>

## ✨ Features

### 🟦 Core: the trip and the answer

<table>
<tr>
<td width="50%" valign="top">

#### 🚆 Trip form
Both legs: real trains between any two stations (RailRadar) or type your own; Train 2 date fills itself in

</td>
<td width="50%" valign="top">

#### 🚶 Transfer time picker
Auto (platform numbers) · Same platform 2 min · Bridge 8 min · Luggage / elderly 15 min

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🚦 Live status card
🟢 Safe / 🟡 At risk / 🔴 Likely miss + "You'll have 4 min to change. You need 8."

</td>
<td width="50%" valign="top">

#### ➡️ Next train suggestion
Next trains from the change station, with platform and time

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 🔔 Alerts
In-app + email/SMS via Amazon SNS

</td>
</tr>
</table>

### 🟪 Hard part: smart under bad data

<table>
<tr>
<td width="50%" valign="top">

#### 🕰️ Data freshness
"Last update: 25 min ago", confidence %, old data never shows Safe

</td>
<td width="50%" valign="top">

#### 📈 Delay trend
Rising delay (10 → 18 → 25) is projected forward, so we alert early

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🎯 Smart alert timing
Alert only when status changes; small changes wait 1 more check; urgent ones go now

</td>
<td width="50%" valign="top">

#### 🔍 "Why this status?"
Step-by-step reasons + a full decision timeline

</td>
</tr>
<tr>
<td colspan="2" valign="top">

#### 🎮 Fog Simulator
Slider for delay, "drop updates", "fog builds up", platform change (for the demo video)

</td>
</tr>
</table>

### 🟩 TripIt-style: a travel assistant feel

<table>
<tr>
<td width="50%" valign="top">

#### 🌫️ Fog risk alert
Real visibility forecast at your stations (Open-Meteo); alert when dense fog is expected

</td>
<td width="50%" valign="top">

#### 👨‍👩‍👧 Family circle
A family member gets updates too, plus a public live-status link

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🚉 Platform guide
"Train 2 leaves from platform 6, ~8 min walk" + platform-change alert

</td>
<td width="50%" valign="top">

#### 🏃 Go Now
"Leave by 5:10 PM" reminder for the first train

</td>
</tr>
</table>

### 🟧 Live data: real, not fake

<table>
<tr>
<td valign="top">

#### 📡 Real train delays
Live delay and platform from RailRadar for real train numbers

</td>
</tr>
</table>

### 🟨 Extra: little things that help

<table>
<tr>
<td width="33%" valign="top">

#### 💬 Share
One-tap WhatsApp message: "Train late, I'll reach by 11:40 PM"

</td>
<td width="33%" valign="top">

#### 🤖 AI helper
"What should I do?" via Amazon Bedrock (falls back to rules)

</td>
<td width="33%" valign="top">

#### 🇮🇳 Hindi
App and alerts in Hindi or English

</td>
</tr>
</table>

### 🟥 App: the experience

<table>
<tr>
<td width="50%" valign="top">

#### 🌌 Landing page
Animated fog, moving train, live status demo, scroll animations

</td>
<td width="50%" valign="top">

#### 🔐 Auth
Sign up / login (Amazon Cognito), one-click demo login; Google login ready to switch on

</td>
</tr>
</table>

<br/>

## 🏗️ System Architecture

```mermaid
flowchart TB
    USER(["Traveller"]) --> UI["React on AWS Amplify Hosting"]
    UI --> COG["Amazon Cognito"]
    UI --> APIGW["API Gateway - HTTP API with JWT auth"]
    APIGW --> API["Lambda - api"]
    API --> DDB[("DynamoDB")]

    EB["EventBridge - every 2 min"] --> CHK["Lambda - checker"]
    CHK --> DDB
    CHK --> SNS["Amazon SNS - email and SMS"]
    CHK --> BED["Amazon Bedrock - optional"]
    CHK --> RR[("RailRadar")]
    CHK --> OM[("Open-Meteo")]
```

<details>
<summary><b>Plain text version</b></summary>

```
               ┌──────────── Amazon Cognito (email + Google login)
               │
React (Amplify Hosting) ──► API Gateway (HTTP API, JWT auth) ──► Lambda (api) ──► DynamoDB
                                                                     │
Amazon EventBridge (every 2 min) ──► Lambda (checker) ──► DynamoDB ──┴──► Amazon SNS (email / SMS)
                                                       └──► Amazon Bedrock (AI helper, optional)
```

</details>

<br/>

## 🚀 Run it locally (Windows CMD, VS Code)

> [!NOTE]
> Needs **Node.js 20+** (you have Node 22 ✅). **No AWS account needed** for local mode.

```bash
cd fog-mode
npm run setup
npm run dev
```

| 🌐 Website | ⚙️ API |
|:---:|:---:|
| http://localhost:5173 | http://localhost:4000 |

Changing backend code? Use `npm run dev:watch` instead, so the API restarts by itself. (Plain `npm run dev` does not, so cloud-sync tools like OneDrive can't restart it in the middle of a demo.)

**🔑 Demo login:** `demo@fogmode.app` / `FogDemo@2026` (or just click **"Log in as demo"**).

The demo account always gets **3 fresh trips** timed around right now:

| # | Trip | What it shows |
|:-:|:--|:--|
| 1️⃣ | **Delhi → Patna via Kanpur** | Starts 🟢 Safe. Use the simulator to break it. |
| 2️⃣ | **Delhi → Gorakhpur via Lucknow** | Travelling with an elderly parent (15 min transfer), tight, alerts in Hindi. |
| 3️⃣ | **Delhi → Prayagraj via Kanpur** | Leaves soon, shows the Go Now reminder. |

In local mode, email/SMS alerts are printed in the API terminal instead of being sent. Google login only works after AWS deploy.

**🧪 Run the tests:**

```bash
npm test
```

<br/>

## 🧠 How the "hard part" works

> Deciding when to send an alert when train updates are patchy and the time it takes to change platforms varies.

All of it is in two small, tested files: `backend/src/lib/riskEngine.js` and `backend/src/lib/alertPolicy.js`.

### 1️⃣ Status (`riskEngine.js`)

```
expected arrival = scheduled arrival + projected delay
projected delay  = current delay + trend × time left (damped, capped)
gap              = train 2 departure (+ half of train 2's delay, only if fresh) − expected arrival
spare            = gap − transfer time
worst case spare = spare − stale-data margin
```

| Status | Rule |
|:--|:--|
| 🟢 **SAFE** | Only if worst-case spare ≥ 5 min and the data is fresh enough |
| 🔴 **LIKELY MISS** | If even the best case (no trend) misses, or the projection misses by 3+ min |
| 🟡 **AT RISK** | Otherwise |

- 🕰️ Data older than **15 min** adds a safety margin (up to 20 min). Older than **30 min** = "uncertain", never Safe.
- 🚶 Transfer time: user choice, or auto from platform numbers (same platform 2 min, far platforms up to 10).

### 2️⃣ When to alert (`alertPolicy.js`)

- 🔄 Alert **only when the status changes**.
- 📉 **Getting worse:** wait for one more check (no false alarms from one noisy update), unless it's a likely miss, less than 30 min to departure, or a big jump (10+ min).
- 📈 **Getting better:** needs 2 checks in a row + confidence ≥ 60% (good news, like TripIt's "pulled-in").
- 1️⃣ **One-time alerts:** live updates lost (30+ min), platform change, dense fog, Go Now.
- 📝 Every decision is saved to the trip's timeline, so users (and judges) can see why.

```mermaid
flowchart LR
    A["New train update"] --> B["Data freshness check"]
    B --> C["Project delay with trend"]
    C --> D["Spare time = gap - transfer - stale margin"]
    D --> E{"Status"}
    E -->|"worst-case spare 5 min or more"| F["SAFE"]
    E -->|"in between"| G["AT RISK"]
    E -->|"best case misses"| H["LIKELY MISS"]
    F --> I["Alert policy"]
    G --> I
    H --> I
    I --> J["Save to decision timeline"]
```

<br/>

## ☁️ Deploy on AWS

### 🏛️ Architecture

```
               ┌──────────── Amazon Cognito (email + Google login)
               │
React (Amplify Hosting) ──► API Gateway (HTTP API, JWT auth) ──► Lambda (api) ──► DynamoDB
                                                                     │
Amazon EventBridge (every 2 min) ──► Lambda (checker) ──► DynamoDB ──┴──► Amazon SNS (email / SMS)
                                                       └──► Amazon Bedrock (AI helper, optional)
```

<details>
<summary><b>🧰 1. Install tools (one time)</b></summary>

<br/>

- **AWS CLI:** https://aws.amazon.com/cli/ then run `aws configure` with your Region (our live app uses `ap-southeast-2`)
- **AWS SAM CLI:** https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html

</details>

<details>
<summary><b>⚙️ 2. Deploy the backend</b></summary>

<br/>

```bash
cd fog-mode
sam build
sam deploy --guided
```

**Answers:**

- Stack name: `fog-mode`
- Region: your Region (ours: `ap-southeast-2`)
- CognitoDomainPrefix: something unique, e.g. `fogmode-shubham`
- AppUrl: keep `http://localhost:5173/` for now
- GoogleClientId / GoogleClientSecret: leave empty for now (step 4)
- Others: press Enter
- *"ApiFunction has no authentication. Is this okay?"* → `y` (those public routes are `/health`, `/trains`, `/share`)
- Save to `samconfig.toml` → `Y`
- Copy the **Outputs** (`ApiUrl`, `UserPoolId`, `UserPoolClientId`, `CognitoDomain`, `GoogleRedirectUri`).

> [!TIP]
> If you signed in with `aws login` and CloudFormation fails with *"The security token included in the request is invalid"*, create an IAM role that only CloudFormation can use, then deploy with `sam package` + `aws cloudformation deploy --role-arn <that role>`. That is how our live app is deployed.

</details>

<details>
<summary><b>👤 3. Create the demo login in Cognito</b></summary>

<br/>

```bash
cd backend
set USER_POOL_ID=<UserPoolId from outputs>
set AWS_REGION=ap-southeast-2
npm run seed:aws-demo
```

</details>

<details>
<summary><b>🔑 4. Google login (optional but recommended)</b></summary>

<br/>

1. Go to https://console.cloud.google.com → **APIs & Services → Credentials → Create OAuth client ID → Web application**.
2. **Authorized JavaScript origins:** `https://<CognitoDomain>`
3. **Authorized redirect URI:** the `GoogleRedirectUri` output (`https://<CognitoDomain>/oauth2/idpresponse`).
4. Redeploy with the keys:

```bash
sam deploy --parameter-overrides CognitoDomainPrefix=fogmode-shubham GoogleClientId=xxx.apps.googleusercontent.com GoogleClientSecret=xxxx
```

</details>

<details>
<summary><b>🌐 5. Host the frontend on AWS Amplify</b></summary>

<br/>

1. Push this folder to GitHub.
2. AWS Console → **Amplify → Create app → GitHub** → pick the repo. It finds `amplify.yml` (frontend folder) automatically.
3. Add environment variables (from the outputs, see `frontend/.env.production.example`):

```env
VITE_AUTH_MODE=cognito
VITE_API_URL=<ApiUrl>
VITE_COGNITO_USER_POOL_ID=<UserPoolId>
VITE_COGNITO_CLIENT_ID=<UserPoolClientId>
VITE_COGNITO_DOMAIN=<CognitoDomain>
VITE_GOOGLE_ENABLED=true
VITE_DEMO_EMAIL=demo@fogmode.app
VITE_DEMO_PASSWORD=FogDemo@2026
```

4. **Rewrites and redirects** → add: source `</^[^.]+$|\.(?!(css|gif|ico|jpg|js|png|txt|svg|woff|woff2|ttf|map|json)$)([^.]+$)/>` → target `/index.html` → type `200 (Rewrite)` (so page refresh works).
5. Deploy, then redeploy the backend with your Amplify URL so Google login can redirect back:

```bash
sam deploy --parameter-overrides CognitoDomainPrefix=fogmode-shubham AppUrl=https://main.xxxx.amplifyapp.com/ GoogleClientId=... GoogleClientSecret=...
```

</details>

<details>
<summary><b>📣 6. Alerts</b></summary>

<br/>

- **Email:** the first time an email is used on a trip, Amazon SNS sends *"AWS Notification - Subscription Confirmation"*. Click **Confirm subscription**.
- **SMS:** new AWS accounts are in the SMS sandbox. Add and verify your number in **SNS → Text messaging (SMS) → Sandbox destination phone numbers**.

</details>

<details>
<summary><b>🧠 7. AI helper with Amazon Bedrock (optional)</b></summary>

<br/>

In the Bedrock console, enable access to a model your region supports. Then:

```bash
sam deploy --parameter-overrides ... BedrockModelId=<model or inference profile id>
```

With no model set, the helper uses built-in rules, so the feature still works.

</details>

<details>
<summary><b>📡 8. Live data (optional)</b></summary>

<br/>

- **Fog forecast:** on by default. Every check reads the real visibility forecast for the start and change stations from [Open-Meteo](https://open-meteo.com/) (free, no key, non-commercial use, about once every 30 min per trip). Set `LIVE_WEATHER=off` to turn it off.
- **Train delays:** needs a key. Sign up at [railradar.in](https://railradar.in/docs) (free plan: 500 requests a month) and redeploy with:

```bash
sam deploy --parameter-overrides ... RailRadarApiKey=<your key>
```

- **For local mode:** put `RAILRADAR_API_KEY=<your key>` in `backend/.env` (ignored by Git, never sent to AWS). `npm run dev` reads it. Only real train numbers you type use it. Each train is asked about at most every 15 min, and only while it is running.

</details>

> [!IMPORTANT]
> **💰 Cost:** everything here fits the AWS Free Tier / new-account credits for a hackathon (Lambda, DynamoDB on-demand, EventBridge, a few SNS messages).

<br/>

## 📁 Project structure

```
fog-mode/
├─ template.yaml           AWS SAM: DynamoDB, SNS, Cognito, API Gateway, Lambdas, EventBridge
├─ amplify.yml             Amplify Hosting build
├─ backend/
│  ├─ src/lib/riskEngine.js    ⭐ status math (trend, freshness, transfer)
│  ├─ src/lib/alertPolicy.js   ⭐ when to alert
│  ├─ src/lib/feed.js          live feed (RailRadar) + Fog Simulator
│  ├─ src/lib/messages.js      alert text (English + Hindi)
│  ├─ src/lib/tripService.js   create / check / deliver alerts / demo trips
│  ├─ src/handlers/            Lambda: api, checker (EventBridge), preSignUp (Cognito)
│  ├─ src/store/               memory (local) + DynamoDB
│  ├─ src/notify/              local console + Amazon SNS
│  ├─ src/local/server.js      local Express server (runs checker every 30 s)
│  └─ test/                    unit tests for the hard part
└─ frontend/               React + Vite + Tailwind + Framer Motion
   └─ src/pages/           Landing, Login/Signup, Dashboard, NewTrip, TripDetail, SharePage
```

<br/>

## 🔌 Live data sources

Fog Mode uses **two live APIs**. They do two different jobs, and together they give the full picture.

| | 🌫️ [Open-Meteo](https://open-meteo.com/) | 🚆 [RailRadar](https://railradar.in/) |
|:--|:--|:--|
| **What it tells you** | Weather: fog and how far you can see | Train: where it is and how late it is |
| **Question it answers** | *"Will it be foggy at the change station?"* | *"How late is my first train right now?"* |
| **In Fog Mode** | Powers the **Fog risk** card with a real forecast | Gives the **real train delay** that drives Safe / At risk / Likely miss |
| **Sign-up** | ✅ No key needed, free for non-commercial use | 🔑 Needs a sign-up and an **API key** |

**Example:** you travel on one train and change at Kanpur to another.

- 🚆 **RailRadar** says: *"Your first train is 40 minutes late."* Fog Mode can then warn you that you may miss the second train.
- 🌫️ **Open-Meteo** says: *"Dense fog is expected at Kanpur tonight."* That warns you delays may happen, but it can't tell how late your train is.

<br/>

## 🙏 Credits and licences

- 🌫️ [Open-Meteo](https://open-meteo.com/): weather forecast and geocoding API, data under CC BY 4.0 (free for non-commercial use). Credited in the app's Fog card.
- 🚆 [RailRadar](https://railradar.in/): live train running status and trains between stations (free developer plan).
- 📚 Open-source libraries: React, Vite, Tailwind CSS, Framer Motion, React Router, lucide-react, Express, AWS SDK for JavaScript v3, amazon-cognito-identity-js (see `package.json` files).

<br/>

## 👥 Authors

**Ayushi Kumari** and **Shubham Kumar**

Built for **WeMakeDevs × AWS Winter Hacks 2026** (Fog Mode idea).

<br/>

<div align="center">

*Built with ❤️ on AWS using React, Node.js & Claude Code*

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:94A3B8,50:6366F1,100:0EA5E9&height=120&section=footer"/>

</div>
