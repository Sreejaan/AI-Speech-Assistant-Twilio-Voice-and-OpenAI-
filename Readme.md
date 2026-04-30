# AI Speech Assistant using Twilio Voice and OpenAI Realtime API (Python)

This project showcases how to build a real-time voice-based AI assistant using Python, Twilio Voice (including Media Streams), and OpenAI’s Realtime API. It enables users to interact with an AI system over a phone call through natural speech.

The application establishes WebSocket connections with both Twilio and OpenAI, allowing audio data to flow between them. This setup enables a continuous, two-way voice conversation.

For a detailed walkthrough of the implementation, refer to the official tutorial.

This solution utilizes the following Twilio services alongside OpenAI’s Realtime API:
- Voice (TwiML and Media Streams)
- Phone Numbers

> **Note**  
> This project focuses only on handling incoming calls. Outbound calling is not covered here, although alternative approaches are available in external resources.

## Prerequisites

Before running the application, ensure you have:

- **Python 3.9 or newer** (development was done using version 3.9.13)
- A **Twilio account** (free trial available)
- A **Twilio phone number** with voice support enabled
- An **OpenAI account** with a valid API key  
  - Access to the **OpenAI Realtime API**

## Local Setup Guide

To run the application locally for testing and development, follow these steps:

1. Set up a tunneling tool (like ngrok) to expose your local server  
2. (Optional) Create a virtual environment  
3. Install required dependencies  
4. Configure Twilio settings  
5. Update environment variables  

### Step 1: Start an ngrok Tunnel

When testing locally, you need to expose your server to the internet. Use ngrok for this purpose.

Run the following command in your terminal:
```bash
ngrok http 5050
````

After starting ngrok, copy the generated forwarding URL. It will look similar to:

```
https://your-subdomain.ngrok.app
```

This URL will be required during Twilio configuration.

> Note: If you change the server port in your application, update the ngrok command accordingly. Each time you restart ngrok, a new URL is generated, so remember to update it wherever needed.

### Step 2 (Optional): Create a Virtual Environment

To keep dependencies isolated, you can create a virtual environment:

```bash
python3 -m venv env
source env/bin/activate
```

### Step 3: Install Dependencies

Install all required Python packages:

```bash
pip install -r requirements.txt
```

### Step 4: Configure Twilio

#### Link Your Phone Number to the Application

1. Open the Twilio Console
2. Navigate to **Phone Numbers → Manage → Active Numbers**
3. Select the phone number you purchased

In the configuration settings:

* Set **“A call comes in”** to **Webhook**
* Enter your ngrok URL followed by `/incoming-call`

Example:

```
https://your-subdomain.ngrok.app/incoming-call
```

Save the changes once done.

### Step 5: Update Environment Variables

Create a `.env` file by copying the example:

```bash
cp .env.example .env
```

Then add your OpenAI API key:

```
OPENAI_API_KEY=your_api_key_here
```

## Running the Application

Once everything is configured, start the server:

```bash
python main.py
```

## Testing the Application

Call the Twilio number you configured. After the initial greeting, you should be able to converse with the AI assistant in real time.

## Additional Features

### AI-Initiated Conversation

If you want the assistant to speak first, uncomment the following line in the code:

```python
# await send_initial_conversation_item(openai_ws)
```

You can modify the greeting inside the `send_initial_conversation_item` function.

### Handling Interruptions

When the user begins speaking, the system detects this event and clears the ongoing audio stream from Twilio. It then sends a truncation signal to OpenAI to stop the current response.

Depending on your use case, you may choose to handle either:

* `speech_started` event
* `speech_stopped` event
* Or a combination of both

---

```

---

If you want next level improvement, I can:
- Make this **GitHub README level (top 1%)**
- Add **badges, architecture diagram, and screenshots**
- Or tailor it for **internship/job applications**

---

### ⚡ Daily Efficiency Tip
Since you're working on projects + thesis:  
👉 *Don’t just copy projects — pause after every function and ask:*  
“Can I explain this without looking?”  
That single habit will 10x your retention.
