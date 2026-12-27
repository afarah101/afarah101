# Ahmed Farah

I'm Ahmed, a Systems Engineer in London and the founder of [Optomate](https://www.optomate.co.uk/). I help small businesses transform with AI. I've worked at startups, scaleups and enterprises, led AI rollouts across departments, and specialise in security and IAM.

[LinkedIn](https://www.linkedin.com/in/ahmed-farah-it/) · [optomate.co.uk](https://www.optomate.co.uk/)

## Selected work

The code for these projects is private. I can talk through how each one works.

### [Daar us Sunnah app](https://github.com/afarah101/daar-us-sunnah-app)

The app of Masjid Daar us Sunnah in Acton, London. Live on [iOS](https://apps.apple.com/app/id6770364527) and [Android](https://play.google.com/store/apps/details?id=com.dusunnah.app).

- **Firebase backend:** Firestore, Storage and scheduled Cloud Functions, with role-based security rules.
- **Automated notifications:** the server sends prayer, lesson, event and live audio alerts. A marker for each prayer alert prevents duplicates.
- **Qurʾān reader:** Arabic with English translation, full-text search, and audio that follows each verse.
- **YouTube:** three channels in the app. A scheduled job finds new videos and notifies users.
- **Articles:** a live feed from the masjid's WordPress site, with an in-app reader and an offline list.
- **AI timetable import:** a vision model reads a photo of the prayer timetable. Code then checks the times against the position of the sun.
- **Native widgets:** home screen on both platforms, and lock screen on iOS.

`React Native` `Expo` `Firebase` `Cloud Functions` `Swift` `Groq` `PostHog`

### [Daily Edge AI](https://github.com/afarah101/daily-edge-ai)

A daily AI news [website](https://agent-builder-daily.vercel.app) and a weekday email that run on a schedule.

- **Pipelines:** LangGraph pipelines read 18 news sources and arXiv, then score and summarise each story.
- **Fact checks:** ten rule checks in Python, then a Gemini judge that compares each summary with its source. A story that fails is held back.
- **Prompt injection defence:** the judge treats source text as data, between random markers for each request.
- **Observability:** Langfuse traces model calls, tokens and quality scores. A health agent sends an email alert when it finds a fault.
- **Cost control:** a 7-day response cache, fallback models and free API tiers.
- **CI/CD:** GitHub Actions runs the schedule, the tests and an AI code review.

`Python` `LangGraph` `Langfuse` `Groq` `Gemini` `GitHub Actions` `Vercel`

## Tools

- **Identity and devices:** Okta, SAML, SSO, SCIM, Google Workspace, Workspace ONE, macOS
- **AI and automation:** Python, LangGraph, Langfuse, Groq, GitHub Actions
