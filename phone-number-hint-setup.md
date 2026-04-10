# Android Phone Number Hint — Setup Guide

Auto-detect the user's phone number on Android (the same native bottom-sheet used by Blinkit, MyJio, etc.). No runtime permissions required.

---

## 1. Install the package

```bash
npm install @shayrn/react-native-android-phone-number-hint --legacy-peer-deps
```

---

## 2. Android native setup

### 2.1 Add Google Play Services dependency

In `android/app/build.gradle`, make sure this line exists inside `dependencies`:

```gradle
dependencies {
    // ...existing deps...
    implementation 'com.google.android.gms:play-services-auth:21.3.0'   // or newer
}
```

### 2.2 Minimum SDK

The library requires **Android API 24+**. Verify in `android/build.gradle`:

```properties
minSdkVersion=24
```

### 2.3 Rebuild

After adding the dependency, rebuild the Android app:

```bash
npx react-native run-android
```

> **Note:** This will NOT work in Expo Go — only in bare RN or custom dev builds.

---

## 3. Basic usage

```tsx
import { Platform } from 'react-native';
import {
  showPhoneNumberHint,
  PhoneNumberHintErrorCodes,
} from '@shayrn/react-native-android-phone-number-hint';

async function requestPhoneNumber() {
  if (Platform.OS !== 'android') return null;

  try {
    const phoneNumber = await showPhoneNumberHint();
    // phoneNumber looks like "+919876543210"
    return phoneNumber;
  } catch (error: any) {
    if (error?.code === PhoneNumberHintErrorCodes.USER_CANCELLED) {
      // user tapped "None of the above" — do nothing
      return null;
    }
    console.warn('Phone hint failed:', error?.code);
    return null;
  }
}
```

---

## 4. Parsing the returned number

The API returns the full international number (e.g. `+91 98765 43210`). Strip it down to local digits:

```tsx
function parsePhoneResult(raw: string, expectedCountryCode = '91'): string {
  const digits = raw.replace(/\D/g, '');
  if (digits.length > 10 && digits.startsWith(expectedCountryCode)) {
    return digits.slice(expectedCountryCode.length);
  }
  // fallback: take last 10 digits
  return digits.length > 10 ? digits.slice(digits.length - 10) : digits;
}
```

---

## 5. Integration pattern (show once on focus)

To show the picker only the **first time** the phone input is focused:

```tsx
const [hintShown, setHintShown] = useState(false);

const handlePhoneHint = useCallback(async () => {
  if (hintShown || Platform.OS !== 'android') return;
  setHintShown(true);

  try {
    const result = await showPhoneNumberHint();
    if (result) {
      const phone = parsePhoneResult(result);
      setPhoneNumber(phone);
    }
  } catch (error: any) {
    if (error?.code !== PhoneNumberHintErrorCodes.USER_CANCELLED) {
      console.log('Phone hint error:', error?.code);
    }
  }
}, [hintShown]);

// In JSX:
<TextInput onFocus={handlePhoneHint} />
```

---

## 6. Error codes reference

| Code | Meaning |
|------|---------|
| `USER_CANCELLED` | User dismissed the picker |
| `RESOLUTION_REQUIRED` | Phone number hints disabled in device settings |
| `API_NOT_CONNECTED` | Google Play Services unavailable |
| `NETWORK_ERROR` | No network connectivity |
| `SIGN_IN_REQUIRED` | No Google account signed in |
| `NO_ACTIVITY` | Called before the RN activity is ready |
| `ALREADY_IN_PROGRESS` | Another hint request is active |

---

## 7. Troubleshooting

| Problem | Solution |
|---------|----------|
| Picker doesn't appear | Ensure running on a **physical device** with a SIM card |
| `RESOLUTION_REQUIRED` | User needs to enable *Phone number sharing* in **Settings → Google → All services** |
| `API_NOT_CONNECTED` | Update Google Play Services on the device |
| No numbers shown | Device has no SIM or no numbers saved in Google account |
| Doesn't work on iOS | Expected — this API is Android-only. iOS has no equivalent native picker |

---

## 8. Platform notes

- **Android**: Full support via Google Identity Services (API 24+).
- **iOS**: Not supported. You can gate with `Platform.OS !== 'android'` to skip gracefully.

---

## Library

- npm: [`@shayrn/react-native-android-phone-number-hint`](https://www.npmjs.com/package/@shayrn/react-native-android-phone-number-hint)
- GitHub: [maheshmuttintidev/react-native-android-phone-number-hint](https://github.com/maheshmuttintidev/react-native-android-phone-number-hint)
- Google docs: [Phone Number Hint API](https://developers.google.com/identity/phone-number-hint/android)
