Here is your revised text, professionally formatted into clean, high-quality Markdown. I have enhanced the hierarchy and visual clarity while maintaining the technical depth.

---

# AI Speech Assistant using Twilio Voice and OpenAI Realtime API (Python)

This project showcases how to build a **real-time voice-based AI assistant** using Python, **Twilio Voice** (via Media Streams), and **OpenAI’s Realtime API**. It enables users to interact with an AI system over a phone call through natural, low-latency speech.

The application establishes dual WebSocket connections with both Twilio and OpenAI, allowing seamless audio data flow. This setup facilitates a continuous, two-way voice conversation that mimics human interaction.



### Key Components
*   **Twilio Voice:** TwiML and Media Streams for audio handling.
*   **Twilio Phone Numbers:** The entry point for user interaction.
*   **OpenAI Realtime API:** For low-latency speech-to-speech processing.

> [!NOTE]  
> This project currently focuses on handling **incoming calls**. Outbound calling logic is not covered in this implementation.

---

## 🛠 Prerequisites

Before running the application, ensure your environment meets the following requirements:

*   **Python 3.9+** (Tested on version 3.9.13)
*   **Twilio Account:** Active account with a Voice-enabled phone number.
*   **OpenAI Account:** API key with access to the **Realtime API** model.
*   **Ngrok:** Or a similar tunneling service for local development.

---

## 🚀 Local Setup Guide

Follow these steps to deploy the assistant on your local machine:

### 1. Start an ngrok Tunnel
Expose your local server to the internet so Twilio can communicate with it:
```bash
ngrok http 5050
```
**Important:** Copy the generated forwarding URL (e.g., `[https://your-subdomain.ngrok.app](https://your-subdomain.ngrok.app)`). You will need this for the Twilio Webhook configuration.

### 2. Environment Preparation (Optional)
Isolate your project dependencies using a virtual environment:
```bash
python3 -m venv env
source env/bin/activate  # On Windows use `env\Scripts\activate`
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Twilio Webhook
1.  Open the **Twilio Console**.
2.  Navigate to **Phone Numbers** > **Manage** > **Active Numbers**.
3.  Select your phone number and find the **Voice & Fax** section.
4.  Set **"A call comes in"** to **Webhook**.
5.  Paste your ngrok URL followed by the endpoint:  
    `[https://your-subdomain.ngrok.app/incoming-call](https://your-subdomain.ngrok.app/incoming-call)`

### 5. Update Environment Variables
Create a `.env` file from the provided template and add your credentials:
```bash
cp .env.example .env
```
Edit the file to include:
```text
OPENAI_API_KEY=your_api_key_here
```

---

## 💻 Running the Application

Start the FastAPI server:
```bash
python main.py
```
**To Test:** Dial your Twilio number. After the greeting, speak naturally to interact with the AI.

---

## ✨ Advanced Features & Logic

### AI-Initiated Conversation
To have the assistant greet the caller first, locate and uncomment the following line in `main.py`:
```python
# await send_initial_conversation_item(openai_ws)
```
You can customize the initial prompt within the `send_initial_conversation_item` function.

### Interruption Handling
The system is designed to handle "barging in." When the user begins speaking:
1.  **Detection:** The system identifies the `speech_started` event.
2.  **Clearance:** The ongoing audio buffer in Twilio is cleared.
3.  **Truncation:** A signal is sent to OpenAI to immediately stop the current response generation.

---

### ⚡ Professional Advice
Since you are balancing specialized projects with your academic thesis, try this: 
**Don’t just deploy the code—explain it.** Before moving to the next feature, try to sketch the WebSocket handshake on paper. Mastering the "why" behind the streaming logic is what differentiates an engineer from a developer during high-level interviews.