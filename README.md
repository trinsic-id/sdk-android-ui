# Trinsic Android UI Library

The Trinsic Android UI Library provides ways to launch verification sessions directly from your Android application.

This library must be paired with an [api library](https://github.com/trinsic-id/sdk#api-libraries) as part of a full integration.

## Documentation

See the [Trinsic docs](https://docs.trinsic.id/docs/) for more detailed information on how to start integrating with our identity acceptance network.

## Supported Use Cases

### Hosted Provider Sessions

This library supports launching both [Hosted Provider](https://docs.trinsic.id/docs/hosted-provider-session) Sessions.

You _must_ specify a `redirectUrl` when creating either kind of Session, and that `redirectUrl` must be either a verified HTTPS App Link or a custom-scheme URL registered against your app (see below).

### Direct Provider Sessions

This library supports browser and native credential flows for [Direct Provider Sessions](https://docs.trinsic.id/docs/direct-provider-session).

For browser flows, it executes Sessions which return `nextStep.method` of `LaunchBrowser` and `resultCollection.method` of `CaptureRedirect`. For `PerformNativeChallenge` steps with `SubmitNativeChallengeResponse` result collection, use the [native credential API](#native-api).

All other interaction methods are not supported by this library and will require additional effort to implement; please contact Trinsic for guidance.

### Native credential exchanges

`TrinsicCredentials` launches Android Credential Manager using a native challenge returned by Trinsic's Direct Provider Session API. See [Native API](#native-api) for Java callbacks, Kotlin coroutines, cancellation, and errors. This flow does not use browser redirects or the `CallbackActivity` setup below.

## Installation (Gradle)

This library is delivered via Jitpack.

### 1. Add Jitpack to Gradle Repositories

Add jitpack to the `repositories` block in your Gradle build file:

```
repositories {
    google()
    mavenCentral()
    // Add jitpack below
    maven {
        url = URI("https://jitpack.io")
    }
}
```

### 2. Add library as dependency

Add the library as a Gradle dependency:

```
dependencies {
    ...
    implementation("com.github.trinsic-id:sdk-android-ui")
}
```

## Installation (others)

See the [library's page on Jitpack](https://jitpack.io/#trinsic-id/sdk-android-ui) for installation instructions for Maven and others.

## Setup

### 1. Choose a Custom Scheme

First, choose a custom scheme to register against your app. This is necessary for the library to hook into the final session redirect and pass the results back to your application.

The custom scheme can be any valid URL scheme, but it **must be globally unique**. No other app -- including any of your own -- should register against the same scheme.

An example of a good scheme is `acme-corp-shopping-app-trinsic-redirect`.

### 2. Register the `CallbackActivity` in your app's `AndroidManifest.xml`

Place the following snippet in your app's `AndroidManifest.xml`, replacing `[YOURCUSTOMSCHEME]` with the scheme you chose in step 1

```xml
<activity
    android:name="id.trinsic.android.ui.CallbackActivity"
    android:exported="true">
    <intent-filter android:label="trinsic">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />

        <data android:scheme="[YOURCUSTOMSCHEME]" />
    </intent-filter>
</activity>
```

### 3. (Optional) Setup Task Affinity

If your app's manifest specifies the `android:taskAffinity` property on any activity which calls this library, you must make some adjustments.

#### Custom Task Affinity

If your activity specifies a custom task affinity (which is _not_ an empty string), simply make the following changes:

**1. Change the `CallbackActivity` entry**

Modify the snippet above (which you pasted into your `AndroidManifest.xml`) to specify the _same_ `android:taskAffinity` property as you specify on your own app's activity.

**2. Add an entry for `InvokeActivity`**

Normally, your app does not need to add a manifest entry for `InvokeActivity` (which is provided by this library); however, to align task affinities, you will need to do so.

Simply paste the following snippet next to where you pasted the above snippet, replacing `[your.custom.affinity]` with the custom affinity you specified on your own app's activity.

```xml
<activity
    android:name="id.trinsic.android.ui.InvokeActivity"
    android:taskAffinity="whatever.custom" />
```

#### Empty Task Affinity

> [!WARNING]  
> A [security vulnerability](https://developer.android.com/privacy-and-security/risks/strandhogg) -- affecting all versions of Android below Android 9.0 / API 28 -- is partially mitigated by explicitly specifying an empty `taskAffinity`.
> Although the official recommendation is to change your app's minimum SDK version to `28` or higher, setting an empty `taskAffinity` offers some mitigation for older devices.
> However, since an empty `taskAffinity` breaks this library, think carefully about how you proceed.
>
> Note that this vulnerability is **not related to this library**: if your app's minimum SDK version is less than 28 then it is inherently vulnerable, as the issue exists within Android itself. This library has no effect on your app's security.
>
> Your options are:
>
> 1. (**Recommended**) Increase your app's minimum SDK version to `28` or higher
>    1. Unless your app requires it (which is uncommon), you can safely remove the `android:taskAffinity=""` property after this change
>    2. This will prevent your app from running on [roughly 9%](https://gs.statcounter.com/os-version-market-share/android) of Android devices
>    3. This is the only way to fully mitigate the aforementioned security issue.
> 2. Remove the `android:taskAffinity=""` field without changing your app's minimum SDK version
>    1. Your app may be vulnerable to activity hijacking on older Android devices

If you specify a custom task affinity of `""` (an empty string), this library cannot function.

This is because cross-task activity communication is not possible in the way this library requires, and an empty task affinity will cause one or more of the library's vital activities to launch in a separate task from your original activity.

## Usage

This library can be invoked in two ways:

1. (Recommended) Using Android's Activity Result API
2. Using `PendingIntent`

### 1. Activity Result API

This method is the simplest to implement, but requires that you can call the SDK *unconditionally* during `Activity` / `Fragment` initialization.

Create `TrinsicUI` while your Activity or Fragment is initializing, then use that instance to launch a Session:

```java
private TrinsicUI trinsicUi;

@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);

    // You must ALWAYS instantiate TrinsicUI unconditionally during `onCreate`
    trinsicUi = new TrinsicUI(this, result -> {
        // This callback will be called when a launched Session completes or is canceled by the user
        String sessionId = result.getSessionId();
        String redirectToken = result.getRedirectToken();
        String redirectReason = result.getRedirectReason();
        String callbackUrl = result.getCallbackUrl();
        boolean canceled = result.getCanceled();
        
        // Call your backend to handle Session results
    });
}

private void launchSession(String launchUrl) {
    trinsicUi.LaunchSession(this, launchUrl);
}
```

### 2. PendingIntent API

Use the `PendingIntent`-based API when you cannot instantiate `TrinsicUI` unconditionally during Activity/Fragment initialization.

You will need some way to receive the callback, eg a `BroadcastReceiver` defined in your Manifest XML:

```xml
<receiver
    android:name=".TrinsicResultReceiver"
    android:exported="false" />
```

Define the Receiver class:
```java
public final class TrinsicResultReceiver extends BroadcastReceiver {
    @Override
    public void onReceive(Context context, Intent intent) {
        AcceptanceSessionResult result = TrinsicPendingIntentHelper.GetAcceptanceSessionResult(intent);

        if (result != null) {
            String sessionId = result.getSessionId();
            String redirectToken = result.getRedirectToken();
            String redirectReason = result.getRedirectReason();
            String callbackUrl = result.getCallbackUrl();
            boolean canceled = result.getCanceled();
            
            // Handle results
        }
    }
}
```

Finally, create a `PendingIntent` against the Receiver and the current Activity context when you need to launch a Trinsic session:

```java
PendingIntent callbackPendingIntent = PendingIntent.getBroadcast(
        context,
        0,
        new Intent(context, TrinsicResultReceiver.class),
        TrinsicPendingIntentHelper.GetCallbackPendingIntentFlags()
);

TrinsicUI.LaunchSessionWithPendingIntent(context, launchUrl, callbackPendingIntent);
```


## HTTPS callbacks (Android App Links)

Use a dedicated callback URL, such as `https://example.com/session-complete`, as the Session's `redirectUrl` when creating it on your backend. Register that exact address in the Trinsic redirect allowlist for the relevant environment. The SDK does not change the Session's redirect URL.

Register the HTTPS callback on the SDK's **CallbackActivity**, using a separate intent filter from the custom scheme:

```xml
<activity
    android:name="id.trinsic.android.ui.CallbackActivity"
    android:exported="true">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https"
              android:host="example.com"
              android:path="/session-complete" />
    </intent-filter>
    <!-- Keep your custom-scheme intent filter here if you also use it. -->
</activity>
```

Serve `https://example.com/.well-known/assetlinks.json` as JSON without a redirect. Replace the package and fingerprint with the values for the installed app (use the Play App Signing certificate for Play-distributed builds):

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "YOUR_APPLICATION_ID",
    "sha256_cert_fingerprints": ["YOUR_SIGNING_CERTIFICATE_SHA256"]
  }
}]
```

Launch the Session using either existing API:

```java
trinsicUi.LaunchSession(this, launchUrl);

TrinsicUI.LaunchSessionWithPendingIntent(
    this, launchUrl, callbackPendingIntent
);
```

Android routes callbacks using your manifest configuration and, for HTTPS App Links, the verified domain association. Both APIs support HTTPS and custom-scheme callbacks. When the launch URL contains a non-empty `sessionId`, the SDK requires the callback to return the same ID; callbacks with a missing, empty, or different ID are ignored. Callbacks containing duplicate `sessionId` parameters are always ignored. The SDK does not validate the callback's scheme, host or path.

The SDK binds to the default browser's Custom Tabs service and launches with a `CustomTabsSession`. This lets compatible browsers recognize a delayed redirect back to the originating app after verification. Bound tabs also enable redirects to external default handlers so HTTPS handoffs to provider apps remain possible. The connection stays alive while the browser or wallet is open and across activity recreation; completion or cancellation releases it. No browser package is hard-coded, and the SDK does not prefetch the verification URL. Browser visibility queries include browsers without a Custom Tabs service, so an unsupported default browser is not silently replaced.

Session creation runs off the main thread. A two-second timeout covers waiting for the connection and session creation. If the default browser does not support the service, refuses the connection/session, or setup times out, the SDK falls back to the existing browser launch without a bound session. Late results cannot open another tab. Session work is limited to two concurrent calls without a queue; if both are occupied by stalled browser calls, new attempts fall back immediately. Unbinding and cancellation cannot force a stalled remote Binder call to return. Automatic callback routing in the unbound fallback remains subject to the browser's navigation restrictions. A bound session does not replace the HTTPS domain verification and callback intent filters described above. If no browser can be opened, the SDK returns a canceled result.

A browser may close the Custom Tab when its initial navigation automatically redirects to another app. This still triggers the SDK's existing cancellation handling; binding does not keep a closed tab alive. Validate your provider's actual handoff and return sequence, and retain pending verification state for backend recovery as described below.

The `launchUrl` parameter on both launch APIs should contain a non-empty `sessionId` query parameter for callback matching. If you wrap the launch flow in your own URL, expose the original Session ID on the URL passed to the SDK, for example `https://your-app.example/start?sessionId=123`. An ID appearing only inside a nested URL or a later browser redirect is not available for matching. Both APIs open the supplied URL unchanged; the SDK reads `sessionId` but does not add or inspect `launchMode`.

Launch URLs without a non-empty `sessionId` remain supported, including `clientToken` URLs. In that case, the SDK cannot match the callback to the launched Session; it takes the ID from the callback, or returns `null` if that ID is missing or empty. Retain the separately returned `sessionId` in your app/backend to correlate and verify results.

Both APIs return an `AcceptanceSessionResult` with `sessionId`, `redirectToken`, `redirectReason`, `callbackUrl`, and `canceled`. Accepted completion callbacks return their `sessionId`, `redirectToken`, and optional `redirectReason`, with missing or empty values represented as `null`. `callbackUrl` contains the complete callback URL as received, including all query parameters and any fragment. If you rely on individual callback fields beyond Trinsic's obsoletion period, prefer parsing this URL on your backend. Browser cancellation returns `canceled=true`, the launch URL's Session ID when known (otherwise `null`), and `null` for `redirectToken`, `redirectReason`, and `callbackUrl`. The deprecated `resultsAccessKey` and `success` properties have been removed; use your backend to determine the Session's outcome.

Active invocation state, the launch Session ID, and pending cancellation are retained when Android recreates the activity. A callback opened without a pending SDK invocation cannot resume a lost flow; your app must persist pending verification state and recover through your backend. `InvokeActivity` is internal and no longer exported; external links must target `CallbackActivity`.

Keep your app’s incoming links separate from verification completion links. Register the completion URL on `CallbackActivity`, and route other links to the appropriate activity in your app. Registering the same completion URL on multiple activities makes Android routing ambiguous.

### Validation

Run `./gradlew :library:testDebugUnitTest :library:lintDebug :library:assembleRelease` for browser binding and timeout handling, session-ID validation, activity recreation, result delivery and cancellation checks. Then install a signed app after publishing its association document:

```sh
adb shell pm verify-app-links --re-verify YOUR_APPLICATION_ID
adb shell pm get-app-links YOUR_APPLICATION_ID
```

Require the domain to show `verified`, then complete a real Session from a Custom Tab, including a completion after more than 15 seconds without browser interaction. Check HTTPS and custom-scheme handoffs to a separate provider app and the complete return journey, cancellation, activity recreation while binding and while the tab is open, and a default browser without Custom Tabs support. Explicitly targeting a component with `adb am start` does not prove domain verification. See [Android App Link setup](https://developer.android.com/training/app-links/add-applinks) and [verification](https://developer.android.com/training/app-links/verify-applinks).

## Native API

The native API lives in `id.trinsic.android.ui`. Create a Direct Provider Session on your backend with the `NativeChallenge` capability. When the response's `nextStep.method` is `PerformNativeChallenge`, pass its base64url `nextStep.content` to the SDK unchanged. Use an **Activity context** (or `Fragment.requireActivity()`) so Credential Manager can launch wallet UI. The library supports API 26+, but completing an exchange requires a compatible credential provider and matching credential on the device.

The SDK requires versioned envelopes whose top-level version keys match `v[1-9][0-9]*`. It selects the highest supported version (currently `v1`), which must contain a complete request object. Unknown versions are ignored when a supported version is present. Envelopes without a supported version, including unversioned legacy requests, produce `UNSUPPORTED_CHALLENGE_VERSION`. A malformed selected request produces `INVALID_CHALLENGE`; the SDK never merges fields or falls back to another version or legacy request.

The SDK validates the base64url/UTF-8 envelope and the inner JSON object. The selected v1 request requires nonblank strings for `exchangeId`, `providerId`, and `requestObject`. The SDK accepts any provider ID. Set `type` to `credentialRequest` and `exchangeMechanism` to `NativeApp`. The `requestObjectFormat` field must be exactly `OID4VP` or `18013Dash7AnnexC`. A missing or unsupported format produces `INVALID_CHALLENGE` with the message “This request format is unsupported.” Validation failures are delivered asynchronously before the SDK calls the provider.

The inner `requestObject` string goes to Android unchanged, including whitespace, unknown fields, document types, and signed request data. The SDK does not build document-specific descriptors, resolve request URLs, verify signatures, or validate document/protocol-specific fields. Those remain the responsibility of the Trinsic backend and credential provider. A successful response token is the **padded base64url encoding of the exact UTF-8 credential JSON** returned by Android, with no line breaks. Send the token and exchange ID to your backend without decoding or re-encoding them.

### Java: cancellable callback

```java
import id.trinsic.android.ui.CredentialExchangeCall;
import id.trinsic.android.ui.CredentialExchangeException;
import id.trinsic.android.ui.TrinsicCredentials;

private CredentialExchangeCall exchangeCall;

private void exchange(String requestObject) {
    exchangeCall = TrinsicCredentials.performCredentialExchangeAsync(this, requestObject, result -> {
        exchangeCall = null;
        if (isDestroyed()) return;
        if (result.getSuccess()) {
            sendToBackend(result.getExchangeId(), result.getToken());
        } else {
            // Stable category, nonblank text, and the original cause when available.
            CredentialExchangeException error = result.getError();
            showError(error.getErrorType(), error.getMessage());
            Throwable originalCause = error.getCause();
        }
    });
}

@Override
protected void onDestroy() {
    if (exchangeCall != null) {
        exchangeCall.cancel();
        exchangeCall = null;
    }
    super.onDestroy();
}
```

Start one exchange at a time per screen. The handle's `cancel()` is thread safe and idempotent. It cancels Android's `CancellationSignal` and delivers one `CANCELLED` result even if the provider never acknowledges cancellation. Cancellation requested before result delivery wins over a queued provider response; cancellation after completion does nothing. Late or duplicate provider callbacks are ignored.

Results and diagnostic events are posted to the main thread, including validation errors. Completion is delivered once per call. Exceptions thrown by your result callback remain application exceptions; they are not converted into another result. `TrinsicCredentials.performCredentialExchange(context, requestObject, callback)` uses this completion path without exposing a cancellation handle.

### Kotlin: suspending API

```kotlin
import androidx.lifecycle.lifecycleScope
import id.trinsic.android.ui.TrinsicCredentials
import kotlinx.coroutines.launch

// Inside an Activity. lifecycleScope cancels when the Activity is destroyed.
lifecycleScope.launch {
    val result = TrinsicCredentials.awaitCredentialExchange(this@MainActivity, requestObject)
    if (result.success) {
        sendToBackend(result.exchangeId, result.token)
    } else {
        val error = requireNotNull(result.error)
        showError(error.errorType, error.message)
    }
}
```

Wallet dismissal returns a result with `CANCELLED`. Cancelling the calling coroutine (including a timeout or lifecycle cancellation) cancels the Android operation and **propagates `CancellationException`**, following normal structured concurrency; it does not return a failure result to a cancelled coroutine. Do not swallow `CancellationException` in a broad `catch`. Android UI work runs on the main thread and the suspending call resumes on the caller's dispatcher.

### Result and error contract

On success, `success` is true, `token` is non-null, and `error`/`exception` are null. On failure, `success` is false, `token` is null, and `error` is a `CredentialExchangeException`. `getException()` returns the same SDK exception as `getError()`; the original Android exception is available through `getCause()`. The selected request's exchange ID is retained once parsed, including on validation failures; it can be null when input cannot be decoded, no version is supported, its ID is invalid, or cancellation happens before parsing.

| `CredentialExchangeErrorType` | Meaning |
| --- | --- |
| `CANCELLED` | Wallet dismissal or explicit callback-handle cancellation. |
| `NO_MATCHING_CREDENTIAL` | Android returned `NoCredentialException`. |
| `INVALID_CHALLENGE` | Invalid envelope, unsupported routing values, or invalid inner JSON/request construction. |
| `UNSUPPORTED_CHALLENGE_VERSION` | The envelope has no supported version, including when version keys are missing. |
| `PROVIDER_FAILURE` | Other Android/provider failures, including unavailable/unsupported providers, interruption, and synchronous provider exceptions. |
| `UNEXPECTED_RESPONSE` | A non-digital credential or failure while converting the credential response. |

Provider exceptions are preserved as the cause, including their Android type and message. The SDK supplies useful fallback text when a provider message is null, empty, or whitespace. Use the enum for program logic, not message matching. Causes and provider messages can contain sensitive information; they are not included in SDK diagnostic events.

### Optional diagnostics

Pass a `CredentialExchangeDiagnosticListener` as the fourth argument to `performCredentialExchangeAsync`, or as the `diagnostics` argument to `awaitCredentialExchange`:

```java
exchangeCall = TrinsicCredentials.performCredentialExchangeAsync(this, requestObject, result -> {
    // Handle the result as above.
}, event -> {
    recordDiagnostic(event.getStage(), event.getExchangeId(),
            event.getSdkVersion(), event.getErrorType());
});
```

Events contain only `stage`, nullable `exchangeId`, `sdkVersion` (the published library version), and nullable `errorType`. Stages progress through `VALIDATING_REQUEST`, `REQUESTING_CREDENTIAL`, `ENCODING_RESPONSE`, and `COMPLETED`; failures/cancellation can skip stages. Every operation emits one terminal `COMPLETED` event, whose error type is null on success. The validation event has no exchange ID yet. Coroutine cancellation after an operation has already completed does not replace its terminal event.

Diagnostics are disabled unless a listener is supplied, stay local to that listener, and contain no request JSON, credential contents, tokens, exception messages, or causes. Listener exceptions are ignored so diagnostics cannot prevent completion. Listeners run on the main thread and should return quickly.

The implementation uses Android's [callback API with CancellationSignal](https://developer.android.com/reference/androidx/credentials/CredentialManager) and Kotlin's [suspendCancellableCoroutine](https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-core/kotlinx.coroutines/suspend-cancellable-coroutine.html).
