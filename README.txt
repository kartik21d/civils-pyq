CIVILS PYQ — STARTER BUILD

WHAT THIS IS
A mobile-first Progressive Web App starter that works in modern browsers. It can be installed from Chrome on Android after it is hosted over HTTPS.

FEATURES
- Dashboard and subject list
- Prelims quiz with +2 / -1/3 marking
- Explanations after submission
- Subject/year question library (2011–2026 filters)
- Mains answer-writing workspace and local drafts
- Add your own MCQs
- Local browser storage
- Basic offline app-shell cache
- Android install icons (192px and 512px)

IMPORTANT LIMITATIONS
- The six included MCQs and three Mains prompts are ORIGINAL PRACTICE SAMPLES, not official UPSC PYQs.
- Added questions and drafts are stored in the current browser/device only. There is no login, cloud database, cross-device sync, admin security, or live PYQ import yet.
- Do not mark a question as an official PYQ unless you verify it against the original UPSC paper and record the source.
- This starter is a PWA, not a signed APK. Android installation: host it on HTTPS, open the URL in Chrome on Android, tap the browser menu, then choose Install app / Add to Home screen. A native APK can be packaged later with Capacitor after hosting and testing.

RUN LOCALLY
For basic preview, open index.html in a browser. Service worker/offline install requires HTTPS or localhost.

NEXT PRODUCTION STEPS
1. Put the project in a GitHub repository.
2. Deploy the repository to Vercel or another HTTPS static host.
3. Test installability on Android Chrome.
4. Create Supabase tables and authentication before adding cloud sync or public accounts.
5. Import verified PYQs with year, subject, paper, topic, question, options, answer, explanation, and official source reference.
