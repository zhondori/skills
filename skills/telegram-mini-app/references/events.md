# Telegram Mini Apps — Events Reference

Events are sent from Telegram to the Mini App via `window.Telegram.WebView.receiveEvent()`.

## Table of Contents

- [Lifecycle](#lifecycle)
- [Button Presses](#button-presses)
- [Viewport & Layout](#viewport--layout)
- [Theme](#theme)
- [Popup & Dialog](#popup--dialog)
- [User Permissions](#user-permissions)
- [Sharing & Messages](#sharing--messages)
- [Payments](#payments)
- [QR & Clipboard](#qr--clipboard)
- [Biometrics](#biometrics)
- [Sensors](#sensors)
- [Location](#location)
- [Storage](#storage)
- [Home Screen](#home-screen)
- [Fullscreen](#fullscreen)
- [Other](#other)

---

## Lifecycle

### `activated`
App moved to foreground. `Telegram.WebApp.isActive` becomes `true`.

### `deactivated`
App moved to background. `Telegram.WebApp.isActive` becomes `false`.

### `visibility_changed`
App visibility state changed. Data: `{ is_visible: boolean }`.

```js
Telegram.WebApp.onEvent('activated', () => resumeAnimations())
Telegram.WebApp.onEvent('deactivated', () => pauseAnimations())
```

---

## Button Presses

### `main_button_pressed`
Main bottom button clicked.

### `secondary_button_pressed` (v7.10+)
Secondary button clicked.

### `back_button_pressed` (v6.1+)
Header back button clicked.

### `settings_button_pressed` (v6.1+)
Settings menu item clicked.

```js
Telegram.WebApp.onEvent('mainButtonClicked', handleSubmit)
Telegram.WebApp.onEvent('secondaryButtonClicked', handleCancel)
Telegram.WebApp.onEvent('backButtonClicked', handleBack)
Telegram.WebApp.onEvent('settingsButtonClicked', openSettings)
```

---

## Viewport & Layout

### `viewport_changed`
Viewport dimensions changed.
Data: `{ height, width, is_expanded, is_state_stable }`

```js
Telegram.WebApp.onEvent('viewportChanged', ({ isStateStable }) => {
  if (isStateStable) adjustLayout()
})
```

### `safe_area_changed` (v8.0+)
Device safe area insets changed.
Data: `{ top, bottom, left, right }` (pixels)

### `content_safe_area_changed` (v8.0+)
Telegram UI safe area insets changed.
Data: `{ top, bottom, left, right }` (pixels)

```css
/* CSS variables auto-updated */
.container {
  padding-top: var(--tg-safe-area-inset-top);
  padding-bottom: var(--tg-safe-area-inset-bottom);
  padding-left: var(--tg-content-safe-area-inset-left);
  padding-right: var(--tg-content-safe-area-inset-right);
}
```

---

## Theme

### `theme_changed`
Theme colors updated. Data: `{ theme_params: ThemeParams }`.

```js
Telegram.WebApp.onEvent('themeChanged', () => {
  const scheme = Telegram.WebApp.colorScheme // "light" | "dark"
  document.body.className = scheme
})
```

---

## Popup & Dialog

### `popup_closed`
Popup dismissed. Data: `{ button_id: string | null }`.

```js
Telegram.WebApp.onEvent('popupClosed', ({ button_id }) => {
  if (button_id === 'confirm') doAction()
})
```

---

## User Permissions

### `write_access_requested`
Response to write access request. Data: `{ status: "allowed" | "cancelled" }`.

### `phone_requested`
Response to phone request. Data: `{ status: "sent" | "cancelled" }`.

### `contact_requested`
Response to contact request. Data: `{ status: "sent" | "cancelled" }`.

### `emoji_status_set`
Emoji status successfully set.

### `emoji_status_failed`
Emoji status failed. Data: `{ error: "UNSUPPORTED" | "SUGGESTED_EMOJI_INVALID" | ... }`.

### `emoji_status_access_requested`
Response to emoji status permission. Data: `{ status: "allowed" | "cancelled" }`.

---

## Sharing & Messages

### `prepared_message_sent` (v8.0+)
Prepared message shared successfully.

### `prepared_message_failed` (v8.0+)
Prepared message sharing failed. Data: `{ error: string }`.

### `share_message_sent` / `share_message_failed`
WebApp wrapper event names for the above.

### `file_download_requested` (v8.0+)
Response to file download prompt. Data: `{ status: "downloading" | "cancelled" }`.

---

## Payments

### `invoice_closed`
Payment invoice closed.
Data: `{ slug: string, status: "paid" | "cancelled" | "failed" | "pending" }`.

```js
Telegram.WebApp.onEvent('invoiceClosed', ({ slug, status }) => {
  if (status === 'paid') unlockPremium()
})
```

---

## QR & Clipboard

### `qr_text_received` (v6.4+)
QR code scanned. Data: `{ data: string }`.

### `scan_qr_popup_closed` (v6.4+)
QR scanner popup closed by user.

### `clipboard_text_received` (v6.4+)
Clipboard text read. Data: `{ req_id: string, data: string | null }`.

---

## Biometrics

### `biometry_info_received` (v7.2+)
Biometry capabilities info.
Data: `{ available, type, access_requested, access_granted, token_saved, device_id }`.

### `biometry_auth_requested` (v7.2+)
Auth result. Data: `{ status: "authorized" | "failed", token?: string }`.

### `biometry_token_updated` (v7.2+)
Token update result. Data: `{ status: "updated" | "removed" | "failed" }`.

---

## Sensors

### Accelerometer (v8.0+)
- `accelerometer_started` / `accelerometer_stopped`
- `accelerometer_changed`: `{ x, y, z }` in m/s²
- `accelerometer_failed`: `{ error: string }`

### Gyroscope (v8.0+)
- `gyroscope_started` / `gyroscope_stopped`
- `gyroscope_changed`: `{ x, y, z }` in rad/s
- `gyroscope_failed`: `{ error: string }`

### DeviceOrientation (v8.0+)
- `device_orientation_started` / `device_orientation_stopped`
- `device_orientation_changed`: `{ alpha, beta, gamma, absolute }`
- `device_orientation_failed`: `{ error: string }`

---

## Location

### `location_requested` (v8.0+)
Location data received.
Data: `{ available: boolean, latitude?, longitude?, altitude?, course?, speed?, horizontal_accuracy?, vertical_accuracy?, course_accuracy?, speed_accuracy? }`

### `location_manager_updated` (v8.0+)
Location manager state changed. Signals re-read of `LocationManager` properties.

---

## Storage

### Device Storage (v9.0+)
- `device_storage_key_received`: `{ req_id, value }` or `{ req_id, error }`
- `device_storage_key_saved`: `{ req_id }` or `{ req_id, error }`
- `device_storage_cleared`: `{ req_id }` or `{ req_id, error }`

### Secure Storage (v9.0+)
- `secure_storage_key_received`: `{ req_id, value }` or `{ req_id, error }`
- `secure_storage_key_restored`: `{ req_id, value }` or `{ req_id, error }`
- `secure_storage_key_saved`: `{ req_id }` or `{ req_id, error }`
- `secure_storage_cleared`: `{ req_id }` or `{ req_id, error }`

---

## Home Screen

### `home_screen_added` (v8.0+)
App added to home screen by user.

### `home_screen_checked` (v8.0+)
Home screen status check result.
Data: `{ status: "unsupported" | "unknown" | "added" | "missed" }`

---

## Fullscreen

### `fullscreen_changed` (v8.0+)
Fullscreen state changed. Data: `{ is_fullscreen: boolean }`.

### `fullscreen_failed` (v8.0+)
Fullscreen request failed. Data: `{ error: "UNSUPPORTED" | "ALREADY_FULLSCREEN" }`.

---

## Other

### `reload_iframe`
Parent app requests iframe refresh (Web platform only).

---

## Event Listener API

```js
// Subscribe
Telegram.WebApp.onEvent(eventType, callback)

// Unsubscribe
Telegram.WebApp.offEvent(eventType, callback)
```

Using `@tma.js/sdk`:
```js
import { on, off } from '@tma.js/bridge'
const unsub = on('viewport_changed', (data) => { ... })
unsub() // unsubscribe
```
