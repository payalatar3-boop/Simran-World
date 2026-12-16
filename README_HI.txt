SIMRAN WORLD – ANDROID APP PROJECT
===================================

Yeh Android Studio project aapke Simran World game ko Android app ke andar chalata hai.
Game ke HTML, character photo aur assets app ke andar bundled hain, isliye game chalane ke liye
internet connection ki zaroorat nahi hai.

IMPORTANT:
Is environment mein Android SDK / Gradle build tools available nahi hain, isliye yahan se
install karne layak APK file compile karke dena possible nahi hua. Yeh ZIP Android app ka
source project hai, APK nahi.

APK banane ka sabse aasaan tareeqa (GitHub Actions):
1. GitHub par ek naya repository banayein.
2. Is ZIP ko extract karke project ke saare files repository mein upload karein.
3. Repository mein Actions tab kholein. 'Build Simran World APK' workflow chalega.
4. Workflow complete hone par run ke Artifacts section se 'Simran-World-debug-apk' download karein.
5. ZIP extract karke app-debug.apk ko Android phone par install karein.
   Android settings mein is installation ke liye browser/file manager ko permission deni pad sakti hai.

Local build:
Android Studio mein is folder ko Open karein, Gradle sync hone dein, phir Build > Build Bundle(s) / APK(s) > Build APK(s).

This is a debug APK build configuration. It is suitable for testing and personal installation,
not a Play Store release. A Play Store release needs a separately signed release build.
