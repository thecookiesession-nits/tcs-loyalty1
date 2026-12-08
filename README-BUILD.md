# TCS Loyalty — Android app (Capacitor)
The app loads the live page https://thecookiesession.netlify.app (see capacitor.config.json),
so web updates reach the app automatically. Build runs in GitHub Actions
(.github/workflows/build-apk.yml): every push to main, or Actions tab -> Run workflow.
Download the result: Actions -> latest run -> Artifacts -> tcs-loyalty-apk (app-debug.apk).
Contains no secrets (the Supabase publishable key is public by design and lives in the hosted page).
