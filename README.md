# Language Companion

Language Companion is a phone-based language practice companion built with Flask, Twilio Programmable Voice, and Google Cloud Speech-to-Text. A caller selects English, Spanish, or French, records a short spoken response, and receives feedback on pronunciation confidence, estimated speaking rate, and long pauses.

## Technical article
This application has an accompanying [technical walkthrough published on the Twilio blog](https://www.twilio.com/en-us/blog/developers/community/python-programmable-voice-language-learning-speech-recognition-app) with detailed instructions on how to set it up.

## How it works

1. Twilio sends the incoming call to the Flask `/gather` webhook.
2. The caller presses `1`, `2`, or `3` to choose English, Spanish, or French.
3. Twilio prompts the caller and records up to 10 seconds of audio.
4. Flask downloads the authenticated Twilio recording and uploads it to a Google Cloud Storage bucket.
5. Google Cloud Speech-to-Text transcribes the recording and returns word-level timing and confidence data.
6. The app calculates simple feedback for word confidence, approximate words per minute, and pauses longer than one second.
7. Twilio speaks the feedback and lets the caller record again or hang up.

```mermaid
flowchart TD
    Caller["Telephone caller"] --> Twilio["Twilio Programmable Voice"]
    Twilio -->|HTTPS webhooks| Flask["Flask app<br/>app.py"]
    Flask -->|TwiML| Twilio
    Twilio -->|Recording URL callback| Flask
    Flask -->|HTTP basic auth download| Twilio
    Flask -->|WAV upload| GCS["Google Cloud Storage<br/>recordings/"]
    GCS -->|gs:// audio URI| Speech["Google Cloud Speech-to-Text"]
    Speech -->|words, timing, confidence| Analysis["Feedback analysis<br/>feedback.py"]
    Analysis -->|spoken summary| Flask
```

## Features

- DTMF language selection for English (`en-US`), Spanish (`es-ES`), and French (`fr-FR`)
- TwiML prompts, voice recording, feedback playback, and repeat/hang-up controls
- Twilio recording download using account credentials
- Google Cloud Storage staging of call recordings
- Google Speech-to-Text recognition with word timestamps and confidence scores
- Heuristic feedback:
  - Words below a 0.80 confidence threshold
  - Speaking rate outside 100-150 words per minute
  - Pauses longer than one second

## Requirements

- Python 3.9 or newer
- A Twilio account with a voice-capable phone number
- A publicly reachable HTTPS URL for local development or hosting
- A Google Cloud project with:
  - Google Cloud Storage enabled
  - Cloud Speech-to-Text enabled
  - A storage bucket and application credentials

## Getting started

### 1. Install dependencies

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure Google Cloud

Create a bucket and authenticate the application using Application Default Credentials:

```bash
gcloud auth application-default login
gcloud auth application-default set-quota-project YOUR_PROJECT_ID
```

The current implementation expects the bucket name `lang-recordings`. Recordings are uploaded as `gs://lang-recordings/recordings/<RecordingSid>.wav`. Create that bucket or update `upload_to_gcs("lang-recordings", filename)` in `feedback.py`.

### 3. Configure Twilio credentials

Create a `.env` file in the project root:

```dotenv
TWILIO_ACCOUNT_SID=your_account_sid
TWILIO_AUTH_TOKEN=your_auth_token
```

### 4. Run the app

```bash
python app.py
```

The development server listens on `http://127.0.0.1:5000`. Twilio must reach it over a public HTTPS URL. For local development, follow the [ngrok quick start](https://ngrok.com/docs/start) to start a tunnel:

```bash
ngrok http 5000
```

Configure the voice webhook for your Twilio phone number as described in [Configure Twilio Webhooks](https://www.twilio.com/en-us/blog/developers/community/python-programmable-voice-language-learning-speech-recognition-app#configure-twilio-webhooks):

```text
https://YOUR_PUBLIC_HOST/gather
```

Use HTTP `POST` where the webhook configuration allows it.

### 5. Make a call

Call the configured Twilio number, choose a language by pressing `1`, `2`, or `3`, and speak for up to 10 seconds after the prompt. The app downloads the Twilio recording, sends it to Google Cloud, and reports its feedback.

## Project structure

```text
app.py              Flask routes and TwiML call flow
feedback.py         Twilio recording download, GCS upload,
                    Google transcription, and feedback heuristics
requirements.txt    Python dependencies
```

## Configuration

| Setting                          | Source        | Purpose                            |
| -------------------------------- | ------------- | ---------------------------------- |
| `TWILIO_ACCOUNT_SID`             | `.env`        | Authenticates recording downloads  |
| `TWILIO_AUTH_TOKEN`              | `.env`        | Supplies HTTP basic authentication |

The language and prompt mapping is in `language_mapping` in `app.py`. Google Speech-to-Text recognition and feedback thresholds are defined in `feedback.py`.

## Deployment notes

- Use a production WSGI server rather than `flask run` or `app.run(debug=True)`.
- The application does not manage recording cleanup. Add a lifecycle policy or deletion process to avoid unbounded storage costs.
- Serve the app behind HTTPS, keep Twilio credentials out of source control, and restrict Google service account permissions to the required bucket and Speech-to-Text API.
- Set `TWILIO_ACCOUNT_SID` and `TWILIO_AUTH_TOKEN` in the hosting environment when deploying outside local `.env` files.

## License

MIT. See [LICENSE](LICENSE).
