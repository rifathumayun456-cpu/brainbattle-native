DUEL — BrainBattle-inspired Android UI
This is the redesigned native Android build of DUEL. It uses Kotlin + Jetpack Compose and keeps the app offline.
Design update
Clean light interface inspired by BrainBattle Arena: white surfaces, soft grey background, and blue primary (#087CF0).
Updated home dashboard with a blue hero panel, match statistics, and clearer primary actions.
Refined app bar, cards, fields, buttons, spacing, and result surfaces for mobile screens.
Android status/navigation bars now use the light appearance.
Features retained
2–10 contestants and 1–50 rounds
Correct / incorrect / no-answer scoring
Undo and answer correction while a match is active
Live scoreboard and ranking
Winner / joint-winner results
History search, sorting, and deletion
PDF share, save, and print
Local offline data, backup, and restore
Editable scoring settings
Build an APK with GitHub Actions
Upload duel-source.zip to the root of your GitHub repository. Do not extract it.
Create .github/workflows/build-apk.yml and paste the supplied build-apk.yml file contents.
Commit the files and open the repository's Actions tab.
Wait for Build DUEL APK to finish with a green check.
Open the workflow run, download the DUEL-apk artifact, and extract the downloaded ZIP.
Install app-debug.apk on your Android phone.
Important data note
Before uninstalling an older DUEL build, open Settings → Back up data and save the JSON backup. Restore it after installing the new APK. A debug build signed with a different key may require uninstalling the previous build first.
Technical details
Package: com.duel.arena
Minimum Android: 8.0 (API 26)
Compile SDK: 35
Gradle: 8.11.1
Java: 17
Build variant: Debug APK (not Play Store release-signed)
