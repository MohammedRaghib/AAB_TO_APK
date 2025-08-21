# **Convert AAB to APK and Sign the APK**

This guide explains how to convert an Android App Bundle (`.aab`) into a universal APK and sign it using a keystore. This is useful if you want to distribute your app outside the Play Store or test it on devices.

---

## **Prerequisites**

1. **Java JDK** installed (for `java` and `keytool`).
2. **BundleTool** JAR file (`bundletool.jar`). Download it from the [official GitHub](https://github.com/google/bundletool).
3. Your **Android App Bundle** file (`.aab`).
4. Optional: A **keystore** if you want to sign the APK.

---

## **Step 1: Convert AAB to APK (Unsigned)**

1. Open a terminal or bash window in the folder containing `bundletool.jar` and your `.aab` file.
2. Run the following command to build APKs from the bundle:

```bash
java -jar bundletool.jar build-apks --bundle="SiteSync.aab" --output="SiteSync.apks"
```

* This will generate a `.apks` file (`SiteSync.apks`) which is actually a ZIP archive containing the APKs.

3. Rename the `.apks` file to `.zip`:

```bash
mv SiteSync.apks SiteSync.zip
```

4. Extract the ZIP file:

```bash
unzip SiteSync.zip -d SiteSync_APKs
```

* Inside the folder, you’ll find APKs for different device configurations.
* **Note:** These APKs are unsigned.

---

## **Step 2: Generate a Keystore (If you don’t have one)**

If you don’t already have a signing key, create one using `keytool`:

```bash
keytool -genkeypair -v -keystore my-release-key.jks -keyalg RSA -keysize 2048 -validity 10000 -alias my-key-alias
```

* `my-release-key.jks` → Keystore file that stores your key.
* `my-key-alias` → Alias for your key.
* You’ll be prompted to set a password and provide details like name, organization, and country.

> Keep your keystore file and passwords safe—they are required for future updates to the app.

---

## **Step 3: Convert AAB to Signed Universal APK**

1. Use `bundletool` to create a **universal APK** (one APK that works on all devices) and sign it:

```bash
java -jar bundletool.jar build-apks \
  --bundle=SiteSync.aab \
  --output="SiteSync_signed.apks" \
  --mode=universal \
  --ks=my-release-key.jks \
  --ks-key-alias=my-key-alias \
  --ks-pass=pass:mypassword \
  --key-pass=pass:mypassword
```

* Replace `mypassword` with the password you set for your keystore.

2. Rename the `.apks` output to `.zip`:

```bash
mv SiteSync_signed.apks SiteSync_signed.zip
```

3. Extract the ZIP file:

```bash
unzip SiteSync_signed.zip -d SiteSync_signed_APKs
```

4. Inside the extracted folder, locate **`universal.apk`**.

* This APK is signed and ready to install on any Android device.

---

## **Step 4: Install APK on Device**

* Use `adb` to install the APK on a connected device:

```bash
adb install SiteSync_signed_APKs/universal.apk
```

* Make sure USB debugging is enabled on your device.

---

## **Notes**

* The **universal APK** is larger because it contains resources for all device configurations.
* Always keep your **keystore file** safe. You cannot update your app on the Play Store without it.
* For Play Store distribution, it’s recommended to let Google manage signing using App Bundles.

---
