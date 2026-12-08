# Android App Security: Topic-wise Lessons

For each topic: **the idea**, **bad**, **good** and **architect's note**. Snippets show the key lines, not complete programs.

## Topics
1. Security mindset
2. Secure storage
3. Android Keystore and encryption
4. Hashing and passwords
5. Authentication and tokens
6. Biometrics
7. Network security
8. Certificate pinning
9. API keys and secrets
10. Exported components
11. Intents and PendingIntent
12. Deep links and App Links
13. WebView
14. Input, database and files
15. Logging and data leakage
16. Screen protection
17. Permissions and privacy
18. Root, emulator and integrity checks
19. Obfuscation and tamper resistance
20. Dependencies, testing and release

---

## 1. Security mindset
**Idea:** assume the phone, network and app package can be inspected or changed by an attacker. The app is a client; **the server makes the final decision.**

- **Bad:** `if (user.isPremium) transfer()` with the rule enforced only in the app.
- **Good:** the app sends a request, and the server checks identity, permission, limits and input.

Ask four questions for each feature: What are we protecting? Who might attack? How? What reduces the risk?

**Architect's note:** use **OWASP MASVS** as the requirements checklist and **OWASP MASTG** for testing. Add layers; no single control is enough.

### In more detail
**How it goes wrong:** A developer assumes users only do what the screens allow. An attacker can call your API directly with a script, change a request in transit on their own device, or modify the app and reinstall it. Hidden buttons and client-side checks then offer no protection.

**How the fix works:** Threat modelling lists **assets** (money, tokens, personal data), **entry points** (screens, links, exported components, APIs) and **trust boundaries** (where data passes from something you do not control). Put a control at each boundary. A common method is STRIDE: spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege.

**Common mistakes**
- Adding security only before release
- Treating every risk as equally important
- Having no owner for a known risk

**Interview answer:** "I rank risks by impact and likelihood, enforce rules on the server and add client controls as extra layers."

---

## 2. Secure storage
**Idea:** the safest data is data you do not store.

| Data | Where |
|---|---|
| Passwords | Do not store them |
| Tokens | Encrypted with a Keystore key, in app-private storage |
| Sensitive database | Encrypted, for example with SQLCipher |
| Non-sensitive settings | DataStore |

```kotlin
// Bad: plain text
prefs.edit().putString("token", token).apply()
File(getExternalFilesDir(null), "statement.txt").writeText(statement)

// Good: encrypt first, keep it in private storage
val encrypted = crypto.encrypt(token.toByteArray())   // see topic 3
tokenStore.save(encrypted)
```

Exclude secrets from backup with `android:dataExtractionRules` (and `fullBackupContent` for older versions).

**Architect's note:** Jetpack `security-crypto` (`EncryptedSharedPreferences`) is **deprecated**. For new code, use DataStore or files with encryption backed by Android Keystore, directly or through a maintained library such as Tink. Plan migration for existing users.

### In more detail
**How it goes wrong:** App-private storage is protected by the Android sandbox, but it can be read on a rooted or compromised device, through a careless backup or a debuggable build. External storage is more exposed.

**How the fix works:** Encryption means a copied file is unreadable without the key, and the key stays in Keystore. This is **defence at rest**. It does not protect data while your running app is under an attacker's control.

**Common mistakes**
- Treating Base64 as encryption
- Encrypting data but storing the key beside it
- Forgetting cached responses, WebView data and temporary files
- Not clearing data on logout

**Interview answer:** "First I ask whether we need to store it. If so, I encrypt it with a Keystore-protected key, set a lifetime and exclude it from backup."

---

## 3. Android Keystore and encryption
**Idea:** Keystore is a locker for keys. Your app can use a key without reading it.

```kotlin
// Bad: hardcoded key and ECB mode
val key = SecretKeySpec("1234567890123456".toByteArray(), "AES")
val cipher = Cipher.getInstance("AES/ECB/PKCS5Padding")
```

```kotlin
// Good: AES-256-GCM with a Keystore key
private const val ALIAS = "data_key"

private fun getKey(): SecretKey {
    val store = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
    (store.getKey(ALIAS, null) as? SecretKey)?.let { return it }

    val spec = KeyGenParameterSpec.Builder(
        ALIAS, KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT
    )
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setKeySize(256)
        .build()

    return KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }
        .generateKey()
}

fun encrypt(data: ByteArray): Pair<ByteArray, ByteArray> {
    val cipher = Cipher.getInstance("AES/GCM/NoPadding")
    cipher.init(Cipher.ENCRYPT_MODE, getKey())      // a new IV is generated
    return cipher.iv to cipher.doFinal(data)        // store both
}

fun decrypt(iv: ByteArray, data: ByteArray): ByteArray {
    val cipher = Cipher.getInstance("AES/GCM/NoPadding")
    cipher.init(Cipher.DECRYPT_MODE, getKey(), GCMParameterSpec(128, iv))
    return cipher.doFinal(data)
}
```

**Architect's note:** hardware backing (TEE or StrongBox) depends on the device. Decide what happens when a key is lost or invalidated: usually clear the data and sign in again.

### In more detail
**How it goes wrong:** A key written in code can be found by decompiling the APK, and it is the same for every user. ECB mode encrypts equal blocks to equal output, so patterns stay visible.

**How the fix works:** **AES** is symmetric: one key encrypts and decrypts. **GCM** also produces an authentication tag, so changed data fails to decrypt. The **IV** is not secret, but must never repeat with the same key. For large or frequent data, use **envelope encryption**: a random data key encrypts the data, and a Keystore key encrypts that data key.

**Common mistakes**
- Reusing an IV
- Forgetting to save the IV
- Ignoring decryption exceptions
- Doing encryption on the main thread

**Interview answer:** "Keystore keeps the key material away from the app, AES-GCM gives confidentiality and integrity, and I design for key loss."

---

## 4. Hashing and passwords
**Idea:** encryption can be reversed with a key; hashing is one-way.

| Need | Use |
|---|---|
| Hide data and read it later | Encryption (AES-GCM) |
| Check data is unchanged | SHA-256 |
| Prove it came from someone with a shared secret | HMAC |
| Sign with a private key | Digital signature |
| Store passwords (server) | Argon2id, scrypt, bcrypt or PBKDF2 with a salt |

```kotlin
// Bad
MessageDigest.getInstance("MD5").digest(password.toByteArray())

// If local derivation is truly needed (API 26+)
val salt = ByteArray(16).also { SecureRandom().nextBytes(it) }
val spec = PBEKeySpec(passwordChars, salt, 600_000, 256)
val hash = SecretKeyFactory.getInstance("PBKDF2WithHmacSHA256").generateSecret(spec).encoded
spec.clearPassword()
```

Run it off the main thread. Use `SecureRandom`, never `Random`, for security values.

### In more detail
**How it goes wrong:** Fast hashes such as MD5 or SHA-256 let an attacker try enormous numbers of password guesses. Without a salt, equal passwords give equal hashes.

**How the fix works:** A **salt** is a random value per password, stored with the hash. A **password hashing function** is deliberately slow, which makes each guess costly. Verification repeats the calculation and compares the results.

**Common mistakes**
- Saying passwords are 'encrypted' on the server
- Using one salt for everyone
- Hashing in the app and treating the hash as safe to send: it then works like a password

**Interview answer:** "Passwords are sent over TLS and hashed on the server with a slow, salted algorithm."

---

## 5. Authentication and tokens
**Idea:** a token is a temporary visitor pass.

- **Bad:** save username and password; use long-lived tokens; log in inside your own WebView with OAuth.
- **Good:** **OAuth 2.0 Authorization Code with PKCE** in a Custom Tab, with short-lived access tokens and rotating refresh tokens.

```kotlin
// Good: one refresh at a time
class TokenAuthenticator(private val session: Session) : Authenticator {
    override fun authenticate(route: Route?, response: Response): Request? {
        if (response.priorResponse != null) return null          // already retried
        val failed = response.request.header("Authorization")
        val token = synchronized(this) {
            val current = session.accessToken()
            if (current != null && "Bearer $current" != failed) current
            else session.refreshBlocking()                       // runs on an OkHttp thread
        } ?: return null
        return response.request.newBuilder()
            .header("Authorization", "Bearer $token").build()
    }
}
```

On logout, revoke on the server and clear tokens, cache, database and cookies. Consider **Credential Manager** for passkeys and sign-in.

**Architect's note:** a mobile app is a public client, so do not ship a client secret.

### In more detail
**How it goes wrong:** A stolen long-lived token gives long access. In a login WebView, the host app can read what the user types.

**How the fix works:** With **PKCE** the app creates a random `code_verifier` and sends its hash (`code_challenge`) when login starts. To exchange the returned code for tokens it must show the original verifier, so an intercepted code alone is useless. The **access token** is short-lived; the **refresh token** obtains a new one and is rotated.

**Common mistakes**
- Treating a decoded JWT as proof without server verification
- Many requests refreshing at once
- Endless retry on 401
- Logging the Authorization header

**Interview answer:** "Authorization Code with PKCE in the system browser, short access tokens, rotating refresh tokens and server-side revocation."

---

## 6. Biometrics
**Idea:** a fingerprint should unlock a key, not just return "true".

```kotlin
// Bad: a boolean that can be bypassed on a tampered device
override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
    showAccount()
}
```

```kotlin
// Good: the key works only after authentication
val spec = KeyGenParameterSpec.Builder("bio_key",
    KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
    .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
    .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
    .setUserAuthenticationRequired(true)
    .setInvalidatedByBiometricEnrollment(true)
    .build()

prompt.authenticate(promptInfo, BiometricPrompt.CryptoObject(cipher))

// On success, use the unlocked cipher
val secret = result.cryptoObject?.cipher?.doFinal(encryptedSecret)
```

**Architect's note:** require strong (Class 3) biometrics for sensitive actions and plan a fallback. For payments, sign a server challenge with a Keystore private key.

### In more detail
**How it goes wrong:** A tool on a tampered device can call your success callback without any fingerprint.

**How the fix works:** With `CryptoObject`, the Keystore releases the key operation only after authentication. Faking the callback does not produce a working cipher or signature. Your app never receives the fingerprint itself.

**Common mistakes**
- Not handling lockout, no enrolled biometric or no hardware
- Ignoring key invalidation
- Using biometrics as the only way to sign in

**Interview answer:** "Biometrics unlock a local key. The server trusts a signature made with that key, not a true or false from the app."

---

## 7. Network security
**Idea:** HTTPS is a sealed envelope. Never accept a broken seal.

```kotlin
// Bad: accepts any server. Never ship this.
override fun checkServerTrusted(chain: Array<X509Certificate>, authType: String) {}
hostnameVerifier { _, _ -> true }
```

```xml
<!-- Good: res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false" />
</network-security-config>
```

```xml
<application android:networkSecurityConfig="@xml/network_security_config">
```

Do not put secrets or personal data in URLs. Enable body logging only in debug builds.

### In more detail
**How it goes wrong:** On public Wi-Fi an attacker may sit between app and server (man-in-the-middle). Plain HTTP can be read and changed. A trust-all manager makes HTTPS just as weak.

**How the fix works:** **TLS** checks that the certificate chains to a trusted authority, is valid and matches the host name, then encrypts the traffic. Apps targeting Android 9+ block cleartext by default, and apps targeting Android 7+ do not trust user-installed authorities by default.

**Common mistakes**
- Leaving a debug trust override in release
- Allowing cleartext for all domains to fix one
- Sending tokens in query parameters

**Interview answer:** "HTTPS everywhere, platform certificate validation left intact and no sensitive data in URLs or logs."

---

## 8. Certificate pinning
**Idea:** trust only the keys you expect, not every certificate authority.

```xml
<domain-config>
    <domain includeSubdomains="true">api.example.com</domain>
    <pin-set expiration="2027-12-31">
        <pin digest="SHA-256">PRIMARY_KEY_HASH_BASE64=</pin>
        <pin digest="SHA-256">BACKUP_KEY_HASH_BASE64=</pin>
    </pin-set>
</domain-config>
```

- **Bad:** one pin, no backup, no rotation plan.
- **Good:** at least one backup pin, a tested rotation runbook and monitoring.

**Architect's note:** pinning can lock users out after a certificate change. Android's guidance advises caution, so use it where the risk justifies it, such as banking. After the expiration date, pinning is no longer enforced.

### In more detail
**How it goes wrong:** A certificate wrongly issued by a trusted authority, or an authority added to the device, could be used to intercept traffic.

**How the fix works:** A pin is the SHA-256 hash of a certificate's **public key** (SubjectPublicKeyInfo). The connection succeeds only if a key in the chain matches a pin. Get the value with:

```bash
openssl x509 -in cert.pem -pubkey -noout | openssl pkey -pubin -outform der \
  | openssl dgst -sha256 -binary | openssl enc -base64
```

**Common mistakes**
- Pinning only the leaf key with no backup
- Never testing rotation
- Assuming pinning stops an attacker who controls the device

**Interview answer:** "I pin only high-risk domains, include a backup key held safely and agree a rotation plan with the server team."

---

## 9. API keys and secrets
**Idea:** anything inside the APK can be extracted.

```kotlin
// Bad
const val PAYMENT_SECRET = "sk_live_example"

// Also not safe: BuildConfig, strings.xml or NDK code still ship in the app
```

**Good:** `App → your backend (holds the secret) → third-party service`

Keys that must be in the app should be restricted (package name, signing certificate, quotas). Keep secrets out of Git, and rotate any that leak.

### In more detail
**How it goes wrong:** An APK is a package anyone can download and unpack. Strings, resources and native libraries can be inspected, and requests can be observed on a device the attacker controls.

**How the fix works:** A backend keeps the secret, authenticates your user, applies limits and calls the third party. The app only holds a credential for that user.

**Common mistakes**
- Splitting or Base64-encoding a secret
- Committing `.properties` files with keys
- Deleting a leaked key from Git without rotating it

**Interview answer:** "Anything shipped to a client is public. Secrets stay on the server."

---

## 10. Exported components
**Idea:** an exported component is an unlocked door that other apps can use.

```xml
<!-- Bad -->
<activity android:name=".AdminActivity" android:exported="true" />

<!-- Good -->
<activity android:name=".AdminActivity" android:exported="false" />

<!-- Shared only with your own apps -->
<permission android:name="com.example.SYNC" android:protectionLevel="signature" />
<service android:name=".SyncService" android:exported="true"
    android:permission="com.example.SYNC" />
```

```kotlin
ContextCompat.registerReceiver(context, receiver, filter, ContextCompat.RECEIVER_NOT_EXPORTED)
```

**Architect's note:** review the **merged** manifest, because libraries can add components.

### In more detail
**How it goes wrong:** Another installed app can start an exported Activity, bind to a Service, send a broadcast or query a Provider.

**How the fix works:** `exported=false` limits access to your own app (and the system). A **signature permission** admits only apps signed with the same certificate. Since Android 12, components with an intent filter must declare `exported` explicitly.

**Common mistakes**
- Exporting a component for testing and forgetting it
- Using `normal` permission level for sensitive access
- Exposing a ContentProvider without path limits

**Interview answer:** "Everything is private unless there is a clear reason, and exported entry points validate caller and input."

---

## 11. Intents and PendingIntent

```kotlin
// Bad: any app with a matching filter may receive the token
sendBroadcast(Intent("com.example.LOGIN").putExtra("token", token))

// Bad: launches whatever another app supplied
startActivity(intent.getParcelableExtra<Intent>("next")!!)

// Good: explicit and immutable
val target = Intent(context, PaymentActivity::class.java)
val pending = PendingIntent.getActivity(
    context, 0, target,
    PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT
)
```

Treat every incoming extra as untrusted.

### In more detail
**How it goes wrong:** An **implicit** intent names an action, so other apps may receive it. Forwarding a received intent lets an attacker use your app to open its private screens (intent redirection). A mutable PendingIntent can let the receiver fill in unset fields while acting with your identity.

**How the fix works:** An **explicit** intent names the exact component. `FLAG_IMMUTABLE` stops later changes. Android 12+ requires you to state mutability.

**Common mistakes**
- Using `FLAG_MUTABLE` without need
- Sending secrets in extras
- Trusting extras because 'only our app sends them'

**Interview answer:** "Explicit intents inside the app, immutable PendingIntents and no forwarding of untrusted intents."

---

## 12. Deep links and App Links
**Idea:** a link is a visitor's request, not an order.

```kotlin
// Bad
val url = intent.data?.getQueryParameter("url")
webView.loadUrl(url!!)

// Good
val id = intent.data?.getQueryParameter("id")
    ?.takeIf { it.matches(Regex("[0-9]{1,12}")) } ?: return
openOrder(id)   // server confirms this user owns the order
```

Use verified **App Links** (`autoVerify="true"` and `assetlinks.json`). Custom schemes can be claimed by other apps. Never perform a payment just because a link was opened.

### In more detail
**How it goes wrong:** Anyone can create a link and send it by message or web page. With a custom scheme, a malicious app can register the same scheme and receive the data.

**How the fix works:** **App Links** verify ownership: your domain hosts `/.well-known/assetlinks.json` listing the package name and signing certificate fingerprint. Verification protects who receives the link, **not** whether its parameters are safe.

**Common mistakes**
- Passing tokens in links
- Skipping the login check on deep-linked screens
- Forgetting the Play App Signing certificate in `assetlinks.json`

**Interview answer:** "I verify the domain, validate every parameter, check authentication and ask for confirmation before any action."

---

## 13. WebView

```kotlin
// Bad
webView.settings.javaScriptEnabled = true
webView.addJavascriptInterface(NativeBridge(), "Android")   // exposed to all loaded content
webView.loadUrl(anyUrl)
override fun onReceivedSslError(v: WebView, h: SslErrorHandler, e: SslError) = h.proceed()
```

```kotlin
// Good
webView.settings.allowFileAccess = false
webView.settings.allowContentAccess = false
webView.webViewClient = object : WebViewClient() {
    override fun shouldOverrideUrlLoading(view: WebView, request: WebResourceRequest): Boolean {
        val url = request.url
        val trusted = url.scheme == "https" && url.host == "app.example.com"
        return !trusted   // block everything else
    }
}
```

Enable JavaScript only if needed. For a bridge, prefer `WebViewCompat.addWebMessageListener` with exact allowed origins. Also check the URL before calling `loadUrl`, since the callback does not cover that call.

### In more detail
**How it goes wrong:** If untrusted content loads in a WebView with a JavaScript bridge, its scripts can call your native methods. Ignoring SSL errors allows interception.

**How the fix works:** An **allow list** of exact schemes and hosts keeps unknown content out. A message listener with allowed origins limits who can talk to native code.

**Common mistakes**
- Checking hosts with `contains("example.com")`, which `example.com.evil.com` passes
- Enabling universal file access
- Leaving WebView debugging on in release

**Interview answer:** "Load only trusted HTTPS content, keep the bridge minimal and open other links in the browser."

---

## 14. Input, database and files

```kotlin
// Bad: SQL injection
db.rawQuery("SELECT * FROM user WHERE name = '$name'", null)

// Good
@Query("SELECT * FROM user WHERE name = :name")
suspend fun find(name: String): List<User>
```

```kotlin
// Bad: path traversal using a name from another app or server
File(filesDir, receivedName).writeBytes(bytes)

// Good
val target = File(filesDir, receivedName).canonicalFile
require(target.path.startsWith(filesDir.canonicalPath + File.separator))
```

Share files with `FileProvider` and temporary URI permission, exposing only the needed folder.

### In more detail
**How it goes wrong:** Input that is joined into a query or path becomes part of the command. `' OR '1'='1` can return all rows, and `../` can escape a folder.

**How the fix works:** **Parameters** keep data separate from SQL. **Canonicalising** resolves `..` before you check that the path is still inside the allowed folder.

**Common mistakes**
- Validating only in the UI
- Trusting file names from a ContentProvider
- Sharing a whole directory through FileProvider

**Interview answer:** "I treat all external data as untrusted, validate by allow list and use parameterised APIs."

---

## 15. Logging and data leakage

```kotlin
// Bad
Log.d("Auth", "token=$token card=$cardNumber")

// Good
logger.event("login_failed", mapOf("code" to errorCode))
```

Also check crash reports, analytics, clipboard, notifications, keyboard suggestions and the recent-apps preview.

### In more detail
**How it goes wrong:** Data leaks quietly: logs in bug reports, analytics events, crash attachments, clipboard contents and notification text on the lock screen.

**How the fix works:** Log **event names and codes**, not values. Redact in one central logger. For copied secrets, mark the clip as sensitive on Android 13+ (`ClipDescription.EXTRA_IS_SENSITIVE`).

**Common mistakes**
- Logging whole request objects
- `data class` `toString()` printing every field
- Debug logging left in release

**Interview answer:** "Logging goes through one wrapper that redacts by default."

---

## 16. Screen protection

```kotlin
// Blocks screenshots and recording of this window
window.setFlags(
    WindowManager.LayoutParams.FLAG_SECURE,
    WindowManager.LayoutParams.FLAG_SECURE
)

// Ignore taps when another window covers the view
confirmButton.filterTouchesWhenObscured = true
```

On Android 12+, `setHideOverlayWindows(true)` can hide overlays (needs the `HIDE_OVERLAY_WINDOWS` permission). Mask card and account numbers by default.

### In more detail
**How it goes wrong:** Malware may record the screen or draw a fake layer over your button so the user taps something unintended (**tapjacking**).

**How the fix works:** `FLAG_SECURE` marks the window so its content is left out of screenshots and recordings. Touch filtering drops taps when the view is covered.

**Common mistakes**
- Forgetting dialogs and other separate windows
- Believing it stops a second phone's camera

**Interview answer:** "I protect sensitive screens, mask values and accept that no setting stops every form of capture."

---

## 17. Permissions and privacy
- **Bad:** ask for location, contacts and storage at first launch.
- **Good:** ask when the feature is used, explain why, and work sensibly if denied.

Prefer the **Photo Picker** over broad media access, and approximate location when enough. Collect the minimum, set retention periods and keep the Play Data safety form accurate, including what SDKs collect.

### In more detail
**How it goes wrong:** Extra permissions widen the damage if your app or an SDK is compromised, and users are more likely to refuse or uninstall.

**How the fix works:** **Runtime permissions** are requested in context. System pickers give access to only what the user chooses, often with no permission at all.

**Common mistakes**
- Not handling permanent denial
- Assuming a permission once granted stays granted
- Ignoring SDK data collection

**Interview answer:** "Data minimisation first: every permission needs a feature and a justification."

---

## 18. Root, emulator and integrity checks
**Idea:** these are warning signals, not a lock.

```kotlin
// Bad: one local check decides everything
if (File("/system/xbin/su").exists()) exitProcess(0)
```

**Good:** use the **Play Integrity API** and let the server decide.

1. App requests an integrity token tied to the request (`requestHash` or `nonce`).
2. App sends it to your server.
3. Server gets the verdict and checks app, device and request details.
4. Server allows, limits, asks for extra verification or blocks.

Local root and emulator checks can add signals but can be bypassed. Plan for devices without Google Play services.

### In more detail
**How it goes wrong:** A rooted or hooked device can hide root and alter your checks' results.

**How the fix works:** Play Integrity returns Google's signals about the app, device and account licence. Verifying on the **server** keeps the decision away from the attacker. Binding the token to the request stops it being reused for another one.

**Common mistakes**
- Decoding and trusting the verdict in the app
- Calling it on every request and hitting quota
- Blocking users outright on a temporary error

**Interview answer:** "I treat integrity as a risk signal combined with others, with a graded server response."

---

## 19. Obfuscation and tamper resistance

```kotlin
release {
    isMinifyEnabled = true
    isShrinkResources = true
}
```

- **Bad:** rely on obfuscation to hide secrets; use broad `-keep class ** { *; }`.
- **Good:** narrow keep rules, protected signing keys, Play App Signing, `debuggable` off in release.

**Architect's note:** obfuscation slows reverse engineering but does not prevent it.

### In more detail
**How it goes wrong:** Decompilers can turn an APK back into readable code, which helps attackers study checks and repackage the app.

**How the fix works:** **R8** removes unused code and shortens names. Android requires an update to be signed with a compatible key, so a modified copy cannot replace your installed app.

**Common mistakes**
- Not keeping the mapping file for crash reports
- Not testing the release build
- Storing signing passwords in the repository

**Interview answer:** "Obfuscation raises effort; real protection comes from server checks."

---

## 20. Dependencies, testing and release

```kotlin
// Bad: unpredictable
implementation("com.example:sdk:+")

// Good: fixed and reviewed
implementation("com.example:sdk:2.4.1")
```

| When | Check |
|---|---|
| Design | Threat model |
| Pull request | Security checklist, secret scanning, lint |
| CI | Dependency vulnerability scan, static analysis (for example MobSF) |
| Before release | Penetration test for high-risk apps |
| Production | Monitoring, incident plan, forced update path |

### In more detail
**How it goes wrong:** A library with a known flaw, or a compromised one, runs with all of your app's permissions.

**How the fix works:** Fixed versions make builds predictable. **Dependency verification** and **version catalogs** in Gradle help control what enters. Scanning in CI finds known issues early.

**Common mistakes**
- Never updating pinned versions
- Not knowing which SDK owns which data
- Having no way to force users off a vulnerable version

**Interview answer:** "Security is continuous: review, scan, monitor and be able to respond quickly."

---

# 20 Scenario-Based Questions for a Mobile Architect

Structure each answer as **risk → solution → trade-off → follow-up**.

### 1. Design secure token handling for a banking app.
**Risk:** A stolen token lets someone act as the customer without knowing the password.

**What I would do**
1. Sign in with OAuth Authorization Code and PKCE in a Custom Tab.
2. Keep the access token short-lived, in memory where possible.
3. Encrypt the refresh token with a Keystore key.
4. Refresh in one place so parallel requests do not refresh many times.
5. Rotate refresh tokens; the server revokes the session if an old one is reused.
6. On logout, revoke on the server, then clear tokens, cache, database and cookies.

**Trade-off:** Shorter lifetimes reduce misuse but add network calls and the chance of unexpected sign-outs.

**Follow-up:** *What if refresh fails because there is no network?*
Do not log the user out. A network error is not an invalid token. Show an offline state and retry; sign out only when the server rejects the refresh token.

### 2. A penetration test finds the token in plain `SharedPreferences`. What is your plan?
**Risk:** Anyone who obtains the app's private files, for example from a compromised device or backup, can reuse the session.

**What I would do**
1. Confirm what is stored, in which versions, and whether it is backed up or logged.
2. Create encrypted storage using a Keystore key.
3. On first launch after update, read the old value, encrypt it, verify, then delete the old one.
4. Exclude the file from backup.
5. Agree with the security team whether to revoke existing sessions.
6. Add a test and a review rule so it does not return.

**Trade-off:** Revoking all sessions is safest but forces every user to sign in again. Base the choice on evidence of exposure.

**Follow-up:** *What about users who never update?*
The server can shorten token lifetimes and, for serious exposure, require a minimum app version.

### 3. A third-party payment secret is found in the released APK.
**Risk:** Old APKs stay available, so the secret must be considered public.

**What I would do**
1. Raise a security incident.
2. Rotate or revoke the secret with the provider, planning around the live app that uses it.
3. Check provider logs for unusual use.
4. Move the call behind your backend, with authentication and limits.
5. Release the update and require it if old versions would stop working.
6. Add secret scanning to CI.

**Trade-off:** Immediate revocation stops abuse but may break payments in the current app. Where risk allows, deploy the backend route and update first, but do not delay if misuse is seen.

**Follow-up:** *Would moving the secret into native code help?*
No. It only takes slightly more effort to extract.

### 4. The server certificate changes and pinned app versions stop working.
**Risk:** All users of those versions lose access, and the broken connection may also block a remote fix.

**What I would do**
1. Confirm the cause is a pin mismatch from logs.
2. Ask the server team to serve a certificate for a pinned or backup key.
3. If impossible, release an app update with correct pins urgently and inform users.
4. Afterwards, add backup pins, expiry alerts and a rotation test in a staging environment.

**Trade-off:** A pin expiry date avoids permanent lock-out but turns pinning off after that date.

**Follow-up:** *Can you control pins remotely?*
Yes, if the configuration is signed and verified in the app. An unprotected remote switch lets an attacker turn pinning off.

### 5. Business wants to block all rooted devices.
**Risk:** Rooted devices can weaken protection, but detection can be wrong or bypassed.

**What I would do**
1. Ask which loss they want to prevent.
2. Collect Play Integrity verdicts and local signals.
3. Send them to the server for a risk decision.
4. Respond in grades: allow viewing, limit transfers, ask for extra verification or block.
5. Measure how many genuine users are affected before enforcing.

**Trade-off:** Strict blocking lowers some risk but locks out genuine users and increases support calls.

**Follow-up:** *How do you roll this out?*
Start in monitor-only mode, review the data, then enforce by risk level behind a server flag. Regulatory or company policy may still require blocking.

### 6. An attacker changes the amount in a request using a modified app.
**Risk:** If the server trusts the app, money can be moved incorrectly.

**What I would do**
1. Check identity, account ownership, amount, currency and limits on the server.
2. Calculate fees and totals on the server.
3. Use an idempotency key so a repeated request is not processed twice.
4. For high-value transfers, sign the transaction details with a biometric-protected key and verify on the server.
5. Alert on unusual patterns.

**Trade-off:** Extra signing and confirmation add friction, so apply them by value and risk.

**Follow-up:** *Does TLS pinning solve this?*
No. The attacker controls the app or device. Only server validation settles it.

### 7. Fingerprint login can be bypassed with a hooking tool.
**Risk:** The app opens protected content because it trusts a callback.

**What I would do**
1. Generate a Keystore key pair requiring strong biometric authentication.
2. Register the public key with the server.
3. At login, the server sends a one-time challenge.
4. The app signs it using `BiometricPrompt` with `CryptoObject`.
5. The server verifies the signature before creating a session.

**Trade-off:** This needs backend work, device registration and recovery for lost keys.

**Follow-up:** *What if the attacker replays an old signature?*
Each challenge is random, single-use and short-lived.

### 8. A user adds a new fingerprint. What happens to protected data?
**Risk:** Someone who knows the device PIN could add their fingerprint and open the app.

**What I would do**
1. Create keys with invalidation on new biometric enrolment.
2. Catch `KeyPermanentlyInvalidatedException` when initialising the cipher.
3. Delete the old key and the data it protected.
4. Ask for full sign-in with the account credentials or multi-factor.
5. Offer to enable biometrics again and create a new key.

**Trade-off:** Users must sign in again, so explain why in a clear message.

**Follow-up:** *How is this different from a temporary lockout?*
A lockout is temporary and the key remains. Invalidation is permanent.

### 9. A deep link can open the transfer screen with prefilled values.
**Risk:** A phishing message could lead a user to send money to an attacker.

**What I would do**
1. Use verified App Links.
2. Require sign-in before showing the screen.
3. Accept only expected parameters and validate them.
4. Show payee and amount clearly, marked as coming from a link.
5. Require explicit confirmation and step-up authentication.
6. Apply server checks such as new-payee limits.

**Trade-off:** Prefill is convenient; for high-risk flows it may be better to drop it.

**Follow-up:** *Does `autoVerify` make the link trustworthy?*
No. It proves which app may open your domain's links, not who created the link or its values.

### 10. Another app can launch your internal Activity.
**Risk:** It could skip login or pass crafted data.

**What I would do**
1. Check the merged manifest for exported components.
2. Set `exported="false"` where outside access is not needed.
3. Use a signature permission for your own app family.
4. Check the session inside the screen too.
5. Validate all extras.
6. Test with `adb shell am start`.

**Trade-off:** Closing a component can break a partner integration, so confirm who uses it.

**Follow-up:** *Why check the merged manifest?*
Libraries add entries that do not appear in your own manifest file.

### 11. A partner's web page needs to call native functions.
**Risk:** A flaw or script injection on the partner's site could reach your app's features.

**What I would do**
1. Question whether a bridge is needed; a deep link or API may do.
2. Load only exact HTTPS origins.
3. Use a message listener with an origin allow list.
4. Offer a few specific actions, each with strict message validation.
5. Never return tokens or personal data by default.
6. Confirm sensitive actions on a native screen and keep a remote off switch.

**Trade-off:** A narrow interface is safer but slower to extend.

**Follow-up:** *What if the partner page loads third-party frames?*
Check the origin and whether the message came from the main frame, and ask the partner to set a Content Security Policy.

### 12. Sensitive data appears in crash reports.
**Risk:** Data has been copied to another system with more people able to see it.

**What I would do**
1. Stop further collection, using a flag if one exists.
2. Find which fields, versions and time period are affected.
3. Restrict access and delete stored reports where the tool allows.
4. Inform security and privacy teams, who decide on notification duties.
5. Redact in one logging layer and fix `toString()` of sensitive classes.
6. If tokens leaked, revoke them.

**Trade-off:** Aggressive redaction can make debugging harder, so keep safe identifiers such as a request ID.

**Follow-up:** *How do you stop it recurring?*
Wrap sensitive values in a type whose `toString()` is masked, and add review and automated checks.

### 13. You are building a security SDK used by many apps. What matters?
**Risk:** One weakness or breaking change affects every app that uses it.

**What I would do**
1. Define the threat model and what the SDK does not protect against.
2. Keep a small API with safe defaults.
3. Version key aliases and encrypted data formats.
4. Use semantic versioning and deprecate before removing.
5. Return typed errors and never log secrets.
6. Test across Android versions and device makers, and publish integration guidance.

**Trade-off:** More configuration helps adoption but lets teams weaken security. Allow policy choices within safe limits.

**Follow-up:** *How do you change an encryption algorithm later?*
Store a format version with the data, read old formats, write the new one and retire the old after migration.

### 14. You must migrate from `EncryptedSharedPreferences`.
**Risk:** A faulty migration can sign users out or lose data.

**What I would do**
1. List what is stored and drop anything unnecessary.
2. Build the new encrypted store.
3. Read old, write new, read back to verify, then delete old.
4. Make the steps safe to repeat if the app is killed.
5. Handle decryption failures by clearing and asking for sign-in.
6. Roll out in stages and monitor failures.

**Trade-off:** The old library must stay until most users have migrated.

**Follow-up:** *What about someone updating a year later?*
Keep the migration path for a decided period. After that, those users sign in again.

### 15. How do you protect offline data in a field-banking app?
**Risk:** A lost device may hold customer records for a long time.

**What I would do**
1. Download only the records needed for the task.
2. Encrypt the database with a random key protected by Keystore.
3. Require local authentication and lock after inactivity.
4. Expire records and delete them once synced.
5. Encrypt queued actions and have the server validate them again.
6. Wipe on logout and on a server instruction when next connected.

**Trade-off:** More offline data helps staff work but increases exposure.

**Follow-up:** *Can you remote wipe an offline phone?*
Not until it connects. Local expiry and lock cover the gap, along with device management on company phones.

### 16. A critical vulnerability is found in a third-party SDK.
**Risk:** It runs inside your app with your permissions.

**What I would do**
1. Check which app versions include it and whether the vulnerable feature is used.
2. Disable it remotely if possible.
3. Upgrade, replace or remove it.
4. Run regression tests and release quickly.
5. Rotate any exposed credentials and record the incident.

**Trade-off:** A rushed release can introduce faults, so test the affected journeys and stage the rollout at a pace matching the risk.

**Follow-up:** *What if the vendor has no fix?*
Remove or isolate the feature, or replace the vendor.

### 17. How do you stop fake or modified apps from calling your API?
**Risk:** Attackers can copy your requests and automate them.

**What I would do**
1. Authenticate users and authorise every call.
2. Verify Play Integrity tokens on the server for sensitive actions.
3. Bind the token to the request and reject reuse.
4. Rate limit by account, device and network.
5. Watch for unusual behaviour and respond in grades.

**Trade-off:** Integrity checks add delay and have quotas, so use them at important moments.

**Follow-up:** *Is an API key in a header enough?*
No. It can be copied from the app.

### 18. Product wants screenshots for support, security wants them blocked.
**Risk:** Screenshots can spread account data; blocking everything frustrates users.

**What I would do**
1. Classify screens by sensitivity.
2. Apply `FLAG_SECURE` to credentials, card and account screens.
3. Allow screenshots elsewhere.
4. Add an in-app support report with screen name, error code and masked data.

**Trade-off:** The support report costs development time but meets both needs.

**Follow-up:** *How do you handle navigation in a single-Activity app?*
The flag belongs to the window, so manage it centrally by destination and avoid one screen clearing it while another still needs it.

### 19. A user's phone is stolen while the app is signed in.
**Risk:** The thief may see data or start transactions.

**What I would do**
1. Lock the app after inactivity.
2. Require authentication for payments and profile changes.
3. Let the customer revoke the device by web or support.
4. Invalidate its tokens and push registration on the server.
5. Review recent activity.

**Trade-off:** Frequent re-authentication protects but annoys, so base it on risk.

**Follow-up:** *What if the thief knows the device PIN?*
Use an app-level PIN or strong biometrics with invalidation on enrolment, and extra server checks for changing credentials or adding payees.

### 20. How would you build security into the delivery process?
**Risk:** Late findings are expensive and may delay or follow a release.

**What I would do**
1. Add a short threat model to feature design.
2. Write MASVS-based acceptance criteria.
3. Use a pull request security checklist.
4. Scan secrets and dependencies in CI.
5. Test high-risk releases independently.
6. Monitor, keep an incident plan and train the team.

**Trade-off:** Too many blocking checks slow delivery. Block on high-severity findings and track the rest with owners and dates.

**Follow-up:** *How do you show it is working?*
Track time to fix, findings that reach production and overdue vulnerable dependencies.

---

## Quick revision
1. The server decides.
2. Store less.
3. Keys stay in Keystore.
4. Never trust input.
5. No secrets in the APK.
6. Use layers of protection.

## Official references
- [Android security checklist](https://developer.android.com/privacy-and-security/security-tips)
- [Jetpack Security releases](https://developer.android.com/jetpack/androidx/releases/security)
- [OWASP Mobile Application Security](https://mas.owasp.org/)
