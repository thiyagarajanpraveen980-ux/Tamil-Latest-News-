# தமிழ் உண்மைச் செய்திகள் — Android App & Google Play Store Project

இந்த Android App (`com.tamilunmai.seithigal`) நமது நேரலை இணையதளத்துடன் (**https://tamil-unmai-seithigal.ai.studio**) முழுமையாக ஒத்திசைக்கப்பட்டுள்ளது.

- **நேரலை ஒத்திசைவு (Live Auto-Sync):** இணையதளத்தில் நீங்கள் செய்யும் ஒவ்வொரு செய்தி, வானிலை, நேரலை YouTube மற்றும் வடிவமைப்பு மாற்றமும் செயலியை மீண்டும் அப்டேட் செய்யாமலேயே தானாகவே பிரதிபலிக்கும்.
- **Privacy Policy URL:** `https://tamil-unmai-seithigal.ai.studio/privacy-policy`
- **Contact ✉️ :** `thiyagarajanpraveen980@gmail.com`

## Google Play Store (AAB) & APK உருவாக்கும் வழிகள்

### முறை 1: Android Studio (Google Play Store கையொப்பமிட்ட `.aab` & `.apk`)
1. Android Studio-வில் இந்த `android-apk` கோப்புறையை (Open Folder) திறக்கவும்.
2. Gradle sync முடிந்ததும் **Build -> Generate Signed App Bundle / APK** என்பதைத் தேர்ந்தெடுத்து **Android App Bundle (.aab)** உருவாக்கவும்.
3. அந்த `.aab` கோப்பை Google Play Console-இல் நேரடியாகப் பதிவேற்றலாம் (`targetSdk = 35`).

### முறை 2: GitHub Actions (கணினியில் Android Studio இல்லாமல்)
1. இந்தக் கோப்புறையை ஒரு GitHub repository-ல் பதிவேற்றவும் (`.github/workflows/build-apk.yml` உள்ளே உள்ளது).
2. GitHub -> **Actions** தாவலில் **Run workflow** அழுத்தவும் — சில நிமிடங்களில் `.apk` மற்றும் `.aab` கோப்புகள் பதிவிறக்கத் தயாராகும்!
