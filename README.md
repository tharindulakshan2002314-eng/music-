# Bass EQ

Equalizer + Bass Boost + 3D Surround + Loudness app (Android 7.0+).

## APK එක හදාගන්න ක්‍රම

### 1. Phone එකෙන්ම (GitHub Actions, PC එපා)
1. github.com එකේ account එකක් හදලා අලුත් repository එකක් (private වුනත් හරි) හදන්න.
2. මේ folder එකේ files ඔක්කොම upload කරන්න (.github folder එකත් එක්ක).
3. Repository එකේ **Actions** tab -> **Build APK** -> **Run workflow**.
4. විනාඩි 3-5කින් අවසන් වෙලා, run එක ඇතුලේ **BassEQ-apk** artifact එක download කරන්න. ඒක zip එකක්, ඇතුලේ `app-debug.apk`.
5. APK එක install කරන්න ("Install unknown apps" allow කරන්න ඕන වෙයි).

### 2. Android Studio (PC)
Folder එක open කරලා **Build -> Build APK(s)**.

## භාවිතය
- App එක open කරලා preset එකක් තෝරන්න, නැත්නම් sliders වලින් හදාගන්න.
- Notification එක තියෙන තාක් effects ක්‍රියාත්මකයි.
- Spotify, YouTube Music වගේ app වලට effects attach වෙන්නේ ඒවා audio session එක broadcast කරන නිසා. සමහර phone වල (විශේෂයෙන් අලුත් Android) global session එක effects නොසලකා හරිනවා. එහෙම වුනොත් ඒ app එකේ session එක attach වෙලා තියෙනවද බලන්න (music එක play කරලා app එක open කරන්න).
