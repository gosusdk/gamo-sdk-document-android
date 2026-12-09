# GameSDK for Android v2.1.1

GameSDK is a comprehensive solution for authentication, in-app billing, and advanced analytics tracking. It provides out-of-the-box support for Firebase Analytics, AppsFlyer, and ITS tracking, along with a built-in Consent Management Policy (CMP) to ensure global privacy compliance (GDPR/CCPA).


## 🚀 New in v2.1.1: Consent Management Policy (CMP)

### Consent Management Policy (CMP) Integration
- **Compliance Ready**: The SDK now supports Consent Management Policy (CMP) to help your app comply with GDPR and global privacy regulations.
- **Automated Consent UI**: Built-in consent dialog that automatically collects user preferences for tracking.
- **Granular Tracking Control**: Firebase Analytics and AppsFlyer are activated only if the user explicitly consents to "App analytics" and "Advertising measurement". ITS tracking is enabled based on your SDK configuration but dynamically updates its consent status.
- **Real-time Revoke**: If users change their mind via the "Privacy Settings" in your app, the SDK automatically revokes tracking permissions for Firebase and AppsFlyer in real-time.

### 🔧 How to Configure CMP
To enable the CMP feature, simply configure the `SDKOptions` during initialization.

```java
SDKOptions options = SDKOptions.builderWithDefaultOption()
        .enableIts(true/false)        // Control ITS Tracking
        .enableAppsflyer(true/false)  // Control AppsFlyer Tracking
        .enableFirebase(true/false)   // Control Firebase Analytics
        .enableCmp(true/false)        // Control CMP 
        .build();

GameSDK.sdkInitialize(this, new IGameInitListener() {
    @Override
    public void onSuccess() {
        // Initialization successful. The CMP dialog will appear automatically if required.
    }
    @Override
    public void onError(GameException exception) {
        // Handle initialization  error
    }
}, options);
```
## Important Note :
**If enableCmp is set to true, the user will be prompted to accept or reject tracking policies automatically before the SDK completes initialization. If they reject, Firebase and AppsFlyer will not be initialized or will be disabled to protect user privacy.**


### 🔧 System Requirements
- **Minimum SDK**: Android API 26+
- **Target SDK**: Android API 36+
- **Compile SDK**: Android API 36+
- **Java Version**: Java 17+
- **Gradle**: 8.7+
- **Android Gradle Plugin**: 8.5.1+
- **Updated Dependencies**: Android Billing Client 8.0.0, Firebase latest versions
- **ITS SDK 1.1.3**: Enhanced analytics and tracking capabilities

---
📦 Installation Guide
---

**- Download the official version: [click here](https://github.com/gosusdk/android-gamosdk/releases)**

#### Project-level build.gradle configuration
- Add the required repositories and build tools to your root <project>/build.gradle:
```gradle
allprojects {
    repositories {
        google()
        mavenCentral()
    }
}
dependencies {
    // ...
    // google service (use firebase tracking & firebase analytic)
    classpath 'com.android.tools.build:gradle:8.5.1'  // Updated for v2.0.1
    classpath "com.google.protobuf:protobuf-gradle-plugin:0.9.4"
    classpath 'com.google.gms:google-services:4.4.2'
    classpath 'com.google.firebase:firebase-crashlytics-gradle:2.9.0'
}
```

#### 2. App-level build.gradle configuration
- Apply the plugins and add the required dependencies in your module `<project>/<app-module>/build.gradle` :

```gradle
// google service plugin (use firebase tracking)
apply plugin: 'com.google.gms.google-services'
apply plugin: 'com.google.firebase.crashlytics'

android {
    compileSdk 36
    defaultConfig {
        targetSdk 36
        minSdkVersion 26
        // ...
    }
    
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
    namespace 'your.package.name'
}

dependencies {
    // ...
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
    testImplementation 'junit:junit:4.13.2'
    androidTestImplementation 'androidx.test.ext:junit:1.1.5'
    androidTestImplementation 'androidx.test.espresso:espresso-core:3.5.1'

    // Add all SDK Library (include: GamoSDK & ItsSDK)
    implementation fileTree(dir: "libs", include: ["*.aar"])

    // Facebook Login
    implementation 'com.facebook.android:facebook-android-sdk:latest.release'
    
    // Google Sign-In
    implementation 'com.google.android.gms:play-services-auth:20.6.0'
    
    // In-App Billing
    implementation 'com.android.billingclient:billing:8.0.0'  // Updated for v2.0.0
    implementation 'com.google.guava:guava:31.1-android'

    // Firebase
    implementation platform('com.google.firebase:firebase-bom:31.1.0')
    implementation 'com.google.firebase:firebase-analytics:21.3.0'
    implementation 'com.google.firebase:firebase-messaging:23.2.1'
    implementation("com.google.firebase:firebase-analytics")
    implementation("com.google.firebase:firebase-crashlytics")
    
    // Biometric
    implementation "androidx.biometric:biometric:1.1.0"
 
    // GRPC & Core Dependencies
    implementation 'io.grpc:grpc-okhttp:1.57.1'
    implementation 'io.grpc:grpc-protobuf-lite:1.57.1'
    implementation 'io.grpc:grpc-stub:1.57.1'
    compileOnly 'org.apache.tomcat:annotations-api:6.0.53' // necessary for Java 9+
    implementation 'com.google.android.material:material:1.9.0'
    implementation("com.google.android.play:review:2.0.1")
    implementation 'androidx.core:core:1.10.1'
    
    // Database & Security
    implementation "net.zetetic:sqlcipher-android:4.10.0@aar"  // Updated for v2.0.1 (16KB page size compatibility)
    implementation "androidx.sqlite:sqlite:2.3.1"
    
    // Lifecycle & Browser
    implementation 'androidx.lifecycle:lifecycle-process:2.6.1'
    implementation 'androidx.lifecycle:lifecycle-common:2.6.1'
    implementation 'androidx.browser:browser:1.8.0'
    
    // ITS Tracking (RudderStack)
    implementation 'com.rudderstack.android.sdk:core:1.25.1'
    implementation 'com.android.installreferrer:installreferrer:2.2'
    
    // AppsFlyer Tracking
    implementation('com.appsflyer:af-android-sdk:6.17.0')
}
```

#### 3. Configuration Files Setup
- Firebase Setup: Move config file (google-services.json) into the module (app-level) root directory of your app.**
```
app/
  google-services.json
```

- SDK Setup: Add gosu-service.json file to folder app/src/main/assets/
  This file information will be sent separately by email by the product operator.
```json
{
  "server_address": "sample_value",
  "server_port": 0,
  "negotiation_type": "sample_value",
  "client_id": "sample_value",
  "its_app_write_key": "sample_value",
  "its_app_signing_key": "sample_value"
}
```

#### 4. Manifest & Resources
**Add Facebook strings to /app/res/values/strings.xml file.**

```xml
<string name="facebook_app_id">1234</string>
<string name="fb_login_protocol_scheme">fb1234</string>
<string name="facebook_client_token">56789</string>
```
**Add Backup Rules:**
- Create /app/src/main/res/xml/gamo_backup_rules_11.xml** and /app/src/main/res/xml/gamo_backup_rules_12.xml** s follows to exclude tracking preferences from auto-backup:
```xml
<!-- gamo_backup_rules_11.xml -->
<full-backup-content>
<exclude domain="sharedpref" path="its_prefs.xml"/>
<exclude domain="sharedpref" path="rl_prefs.xml"/>
</full-backup-content>
```

```xml
<!-- gamo_backup_rules_12.xml -->
<data-extraction-rules>
<cloud-backup>
<exclude domain="sharedpref" path="its_prefs.xml"/>
<exclude domain="sharedpref" path="rl_prefs.xml"/>
</cloud-backup>
</data-extraction-rules>
```

**Update AndroidManifest.xml : Open the /app/manifest/AndroidManifest.xml file.**
```xml
<application
         tools:replace="android:fullBackupContent,android:dataExtractionRules"
        android:allowBackup = "true"
        android:fullBackupContent="@xml/gamo_backup_rules_11"
        android:dataExtractionRules="@xml/gamo_backup_rules_12"
/>

<!-- ============ PERMISSION ============== -->
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_WIFI_STATE" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<!-- use for Push GSM -->
<uses-permission android:name="android.permission.WAKE_LOCK" />
<uses-permission android:name="com.google.android.c2dm.permission.RECEIVE" />
<!-- use for iab -->
<uses-permission android:name="com.android.vending.BILLING" />
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />

<!-- ============ Facebook META config ============== -->
<activity android:name="com.facebook.FacebookActivity"
    android:configChanges=
        "keyboard|keyboardHidden|screenLayout|screenSize|orientation"
    android:label="@string/app_name" />
<activity
    android:name="com.facebook.CustomTabActivity"
    android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="@string/fb_login_protocol_scheme" />
    </intent-filter>
</activity>

<meta-data
    android:name="com.facebook.sdk.ApplicationId"
    android:value="@string/facebook_app_id"/>
<meta-data
    android:name="com.facebook.sdk.ClientToken"
    android:value="@string/facebook_client_token" />
<provider android:authorities="com.facebook.app.FacebookContentProvider116350609033094"
    android:name="com.facebook.FacebookContentProvider"
    android:exported="true"/>
```

---
# 📖 SDK Usage
---
#### 1. Initialize SDK
---
```java
@Override
protected void onCreate(Bundle savedInstanceState)() {
    // ...
    // Configure tracking and CMP features
    SDKOptions options = SDKOptions.builderWithDefaultOption()
            .enableIts(true)
            .enableAppsflyer(true)
            .enableFirebase(true)
            .enableCmp(true)
            .build();

    // Initialize SDK
    GameSDK.sdkInitialize(this, new IGameInitListener() {
        @Override
        public void onSuccess() {
            // Initialization successful. 
            // You can now call GameSDK.showLogin() to display the login screen.
            setupLoginListener();
        }
        @Override
        public void onError(GameException exception) {
            // Handle initialization error
            Log.e("GameSDK", "Init failed: " + exception.getMessage());
        }
    });
}

@Override
protected void onActivityResult(int requestCode, int resultCode, Intent data) {
    GameSDK.onActivityResult(requestCode, resultCode, data);
    super.onActivityResult(requestCode, resultCode, data);
}
```
#### 2. Handle Login & Logout (GameSDK.onLogin)
---
```java
private void setupLoginListener() {
    GameSDK.onLogin(new IGameOauthListener() {
        @Override
        public void onLoginSuccess(JSONObject loginData) {
            //  Triggered when the user logs in successfully.
            try {
                String userId = loginData.getString("user_id");
                String userName = loginData.getString("user_name");
                String accessToken = loginData.getString("auth_token");
                String checksum = loginData.getString("auth_checksum");
                String timestamp = loginData.getString("auth_timestamp");
                // Your code here
            } catch (JSONException e) {
                // Handle JSON parsing error
            }
        }
        @Override
        public void onLogout() {
            // Triggered when the user logs out.
            // Re-display the login screen
            GameSDK.showLogin();
        }

        @Override
        public void onError() {
            // Triggered when login fails.
        }
    });
}

//  Login
// To manually show the login UI (e.g., from a "Play" button):
public void onPlayButtonClicked() {
    GameSDK.showLogin();
}

//  Logout
// To manually logout account (e.g., from a "Logout" button):
public void onLogoutButtonClicked() {
    GameSDK.logout();
}
```
**NOTE**
* Login with Google: You send SHA-1 us [click here](https://developers.google.com/android/guides/client-auth)
* Login with Facebook: You send hash key us [more here](https://developers.facebook.com/docs/facebook-login/android)


#### 3. In-App Billing
---
```java
public void call_billing() {

    String productID = "thb.stand.gg.pack8";
    String productName = "Mua gói 100KNB";
    String currencyUnit = "USD";
    String amount = "22000";
    String serverID       = "S1";
    String characterID    = "Character_ID";
    String extraInfo    = "";

    GameItemIAPObject gosuItemIAPObject = new GameItemIAPObject(
            productID,
            productName,
            currencyUnit,
            amount,
            serverID,
            characterID,
            extraInfo
    );
    GameSDK.payment(gosuItemIAPObject, new IGamePaymentListener() {
        @Override
        public void onPaymentSuccess(String message) {
            /* Handle success */
        }

        @Override
        public void onPaymentError(String message) {
            /* Handle error */
        }
    });

    /**
     * productID:ID of the product
     * productName:Name of the product
     * currencyUnit:currency unit
     * amount:	Price of the item
     * serverID: ID of the server
     * characterID: ID of the character
     * extraInfo: Additional information that partners can send, which will be sent to the API to add gold after IAP payment.
     */
}
```

#### 4. USAGE GOSU TRACKING SDK
```java
// Basic tracking events
GTrackingManger.getInstance().completeRegistration("User_id");
GTrackingManger.getInstance().completeTutorial();

// Gaming-specific events  
GTrackingManger.getInstance().createNewCharacter("server_info", "char_id", "char_name");
GTrackingManger.getInstance().enterGame("user_id", "char_id", "char_name", "server_info");
GTrackingManger.getInstance().levelUp("char_id", "server_info", level);
GTrackingManger.getInstance().vipUp("char_id", "server_info", vipLevel);

// Custom events
JSONObject customData = new JSONObject();
customData.put("key", "value");
GTrackingManger.getInstance().trackCustomEvent("event_name", customData);
```

For detailed information on tracking events, please refer to the [Tracking Guide](./TRACKING_GUIDE.md).

---

## Support & Documentation

- **Changelog**: [CHANGELOG.md](./CHANGELOG.md)
- **Tracking Guide**: [TRACKING_GUIDE.md](./TRACKING_GUIDE.md)
- **Download**: [Latest Release](https://github.com/gosusdk/android-gamosdk/releases)

