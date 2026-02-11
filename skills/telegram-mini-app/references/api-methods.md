# Telegram Mini Apps — Methods Reference

All methods are called by the Mini App to communicate with the Telegram client.

## Table of Contents

- [Initialization & Lifecycle](#initialization--lifecycle)
- [Window & Viewport](#window--viewport)
- [Navigation & Links](#navigation--links)
- [UI Buttons](#ui-buttons)
- [Popups & Dialogs](#popups--dialogs)
- [Colors & Theming](#colors--theming)
- [Storage](#storage)
- [User Permissions & Data](#user-permissions--data)
- [Sharing & Media](#sharing--media)
- [Sensors & Device](#sensors--device)
- [Biometrics](#biometrics)
- [QR Scanner & Clipboard](#qr-scanner--clipboard)
- [Home Screen](#home-screen)
- [Fullscreen & Orientation](#fullscreen--orientation)
- [Inline Queries](#inline-queries)
- [Payments](#payments)

---

## Initialization & Lifecycle

### `web_app_ready`
Signal that the app is ready to display. Call after initial render.
```js
Telegram.WebApp.ready()
```

### `web_app_close`
Close the Mini App.
```js
Telegram.WebApp.close()
```

### `web_app_expand`
Expand to maximum available height. On mobile, Mini Apps open in a bottom sheet — call this to maximize.
```js
Telegram.WebApp.expand()
```

### `web_app_setup_closing_behavior`
Control close confirmation dialog.
```js
Telegram.WebApp.enableClosingConfirmation()
Telegram.WebApp.disableClosingConfirmation()
```

### `iframe_ready` (Web only)
Notify parent iframe the app is ready. Parameter: `reload_supported` (boolean).

### `iframe_will_reload` (Web only)
Signal that the iframe is about to reload.

---

## Window & Viewport

### `web_app_request_viewport`
Request current viewport dimensions. Triggers `viewport_changed` event.

### `web_app_request_safe_area`
Request device safe area insets. Triggers `safe_area_changed` event. (v8.0+)

### `web_app_request_content_safe_area`
Request Telegram UI safe area insets. Triggers `content_safe_area_changed` event. (v8.0+)

```js
// Access viewport dimensions
const height = Telegram.WebApp.viewportHeight
const stableHeight = Telegram.WebApp.viewportStableHeight
const isExpanded = Telegram.WebApp.isExpanded

// Listen for changes
Telegram.WebApp.onEvent('viewportChanged', ({ isStateStable }) => {
  if (isStateStable) {
    // Safe to resize content
  }
})
```

### `web_app_hide_keyboard` (v9.1+)
Hide the on-screen keyboard.

---

## Navigation & Links

### `web_app_open_link`
Open URL in external browser.
- `url` (string) — URL to open
- `try_instant_view` (boolean, optional) — attempt Telegram Instant View

```js
Telegram.WebApp.openLink('https://example.com', { try_instant_view: true })
```

### `web_app_open_tg_link` (v6.1+)
Open a Telegram deep link within the app.
- `path_full` (string) — path portion of t.me URL

```js
Telegram.WebApp.openTelegramLink('https://t.me/username')
```

### `web_app_data_send`
Send data to the bot (keyboard button launch only). Max 4096 bytes. Closes the Mini App.
```js
Telegram.WebApp.sendData(JSON.stringify({ action: 'submit', value: 42 }))
```

---

## UI Buttons

### `web_app_setup_back_button` (v6.1+)
Show/hide the back button in header.
```js
Telegram.WebApp.BackButton.show()
Telegram.WebApp.BackButton.hide()
Telegram.WebApp.BackButton.onClick(() => {
  // Navigate back
})
```

### `web_app_setup_main_button`
Configure the main action button at screen bottom.

Parameters: `is_visible`, `is_active`, `is_progress_visible`, `text`, `color`, `text_color`, `has_shine_effect`.

```js
const btn = Telegram.WebApp.MainButton
btn.setText('Submit')
btn.setParams({
  color: '#2481cc',
  text_color: '#ffffff',
  has_shine_effect: true,
})
btn.show()
btn.onClick(() => {
  btn.showProgress(true) // keep button active while loading
  submitForm().finally(() => btn.hideProgress())
})
```

### `web_app_setup_secondary_button` (v7.10+)
Configure secondary button. Same parameters as main button plus `position` ("left", "right", "top", "bottom").

```js
const sec = Telegram.WebApp.SecondaryButton
sec.setParams({ text: 'Cancel', position: 'left' })
sec.show()
sec.onClick(() => Telegram.WebApp.close())
```

### `web_app_setup_settings_button` (v6.10+)
Show/hide settings item in context menu.
```js
Telegram.WebApp.SettingsButton.show()
Telegram.WebApp.SettingsButton.onClick(() => {
  // Show settings UI
})
```

---

## Popups & Dialogs

### `web_app_open_popup` (v6.2+)
Show native popup dialog.
- `title` (string, optional, max 64 chars)
- `message` (string, required, max 256 chars)
- `buttons` (array, 1-3 items): `{ id, type, text }`
  - Types: `default`, `ok`, `close`, `cancel`, `destructive`

```js
Telegram.WebApp.showPopup({
  title: 'Confirm',
  message: 'Delete this item?',
  buttons: [
    { id: 'delete', type: 'destructive', text: 'Delete' },
    { id: 'cancel', type: 'cancel' },
  ]
}, (buttonId) => {
  if (buttonId === 'delete') handleDelete()
})
```

### `web_app_show_alert`
Simple alert with OK button.
```js
Telegram.WebApp.showAlert('Operation complete', () => {
  // After dismiss
})
```

### `web_app_show_confirm`
Confirmation dialog with OK/Cancel.
```js
Telegram.WebApp.showConfirm('Are you sure?', (confirmed) => {
  if (confirmed) proceed()
})
```

---

## Colors & Theming

### `web_app_set_header_color` (v6.1+)
Set header background color. Accepts theme key (`bg_color`, `secondary_bg_color`) or `#RRGGBB`.
```js
Telegram.WebApp.setHeaderColor('#1a1a2e')
```

### `web_app_set_background_color` (v6.1+)
Set body background color.
```js
Telegram.WebApp.setBackgroundColor('#0f0f23')
```

### `web_app_set_bottom_bar_color` (v7.10+)
Set bottom bar background color.
```js
Telegram.WebApp.setBottomBarColor('#1a1a2e')
```

### `web_app_request_theme`
Request current theme parameters. Triggers `theme_changed` event.

### CSS Variables
All theme params are available as CSS variables:
```css
.card {
  background: var(--tg-theme-bg_color);
  color: var(--tg-theme-text_color);
  border: 1px solid var(--tg-theme-section_separator_color);
}
.card-header {
  color: var(--tg-theme-section_header_text_color);
}
button {
  background: var(--tg-theme-button_color);
  color: var(--tg-theme-button_text_color);
}
a { color: var(--tg-theme-link_color); }
.hint { color: var(--tg-theme-hint_color); }
.danger { color: var(--tg-theme-destructive_text_color); }
```

Full list of CSS variables:
- `--tg-theme-bg_color`
- `--tg-theme-secondary_bg_color`
- `--tg-theme-text_color`
- `--tg-theme-hint_color`
- `--tg-theme-link_color`
- `--tg-theme-button_color`
- `--tg-theme-button_text_color`
- `--tg-theme-accent_text_color`
- `--tg-theme-subtitle_text_color`
- `--tg-theme-destructive_text_color`
- `--tg-theme-header_bg_color`
- `--tg-theme-bottom_bar_bg_color`
- `--tg-theme-section_bg_color`
- `--tg-theme-section_header_text_color`
- `--tg-theme-section_separator_color`

---

## Storage

### CloudStorage (v6.9+)
Server-synced storage. Max 1024 keys, 4096 bytes per value.

```js
const cs = Telegram.WebApp.CloudStorage

cs.setItem('key', 'value', (err, stored) => {})
cs.getItem('key', (err, value) => {})
cs.getItems(['k1', 'k2'], (err, values) => {})
cs.removeItem('key', (err) => {})
cs.removeItems(['k1', 'k2'], (err) => {})
cs.getKeys((err, keys) => {})
```

### DeviceStorage (v9.0+)
Local persistent storage. 5MB per bot.

Methods: `web_app_device_storage_save_key`, `web_app_device_storage_get_key`, `web_app_device_storage_clear`

```js
const ds = Telegram.WebApp.DeviceStorage

ds.setItem('theme', 'dark', (err) => {})
ds.getItem('theme', (err, value) => {})
ds.removeItem('theme', (err) => {})
ds.clear((err) => {})
```

### SecureStorage (v9.0+)
Encrypted storage via OS Keychain/Keystore. Max 10 items.

Methods: `web_app_secure_storage_save_key`, `web_app_secure_storage_get_key`, `web_app_secure_storage_restore_key`, `web_app_secure_storage_clear`

```js
const ss = Telegram.WebApp.SecureStorage

ss.setItem('token', 'abc123', (err) => {})
ss.getItem('token', (err, value) => {})
ss.restoreItem('token', (err, value) => {}) // restore previously saved
ss.removeItem('token', (err) => {})
ss.clear((err) => {})
```

---

## User Permissions & Data

### `web_app_request_write_access` (v6.9+)
Request permission to send messages to the user.
```js
Telegram.WebApp.requestWriteAccess((granted) => {
  if (granted) sendNotification()
})
```

### `web_app_request_phone` (v6.9+)
Request user's phone number.
```js
Telegram.WebApp.requestContact((sent) => {
  if (sent) console.log('Contact shared')
})
```

### `web_app_request_emoji_status_access` (v8.0+)
Request permission to set user's emoji status.
```js
Telegram.WebApp.requestEmojiStatusAccess((granted) => {})
```

### `web_app_set_emoji_status` (v8.0+)
Set user's emoji status.
- `custom_emoji_id` (string)
- `duration` (number, optional, seconds)

```js
Telegram.WebApp.setEmojiStatus('5368324170671202286', { duration: 3600 })
```

---

## Sharing & Media

### `web_app_send_prepared_message` (v8.0+)
Share a prepared inline message.
```js
Telegram.WebApp.shareMessage(preparedMessageId, (sent) => {
  if (sent) showSuccess()
})
```

### `web_app_share_to_story` (v7.8+)
Share media to Telegram Stories.
- `media_url` (string) — HTTPS URL of image/video
- `text` (string, optional)
- `widget_link` (object, optional): `{ url, name }`

```js
Telegram.WebApp.shareToStory('https://example.com/image.jpg', {
  text: 'Check this out!',
  widget_link: { url: 'https://t.me/mybot/app', name: 'Open App' }
})
```

### `web_app_request_file_download` (v8.0+)
Prompt user to download a file.
- `url` (string) — HTTPS file URL
- `file_name` (string)

```js
Telegram.WebApp.downloadFile({
  url: 'https://example.com/report.pdf',
  file_name: 'report.pdf'
}, (accepted) => {})
```

---

## Sensors & Device

### Accelerometer (v8.0+)
```js
const acc = Telegram.WebApp.Accelerometer
acc.start({ refresh_rate: 100 }, (started) => {
  if (started) console.log('Tracking acceleration')
})
Telegram.WebApp.onEvent('accelerometerChanged', () => {
  console.log(acc.x, acc.y, acc.z) // m/s²
})
acc.stop()
```

### Gyroscope (v8.0+)
```js
const gyro = Telegram.WebApp.Gyroscope
gyro.start({ refresh_rate: 100 }, (started) => {})
Telegram.WebApp.onEvent('gyroscopeChanged', () => {
  console.log(gyro.x, gyro.y, gyro.z) // rad/s
})
gyro.stop()
```

### DeviceOrientation (v8.0+)
```js
const orient = Telegram.WebApp.DeviceOrientation
orient.start({ refresh_rate: 100, need_absolute: true }, (started) => {})
Telegram.WebApp.onEvent('deviceOrientationChanged', () => {
  console.log(orient.alpha, orient.beta, orient.gamma) // radians
})
orient.stop()
```

### LocationManager (v8.0+)
```js
const loc = Telegram.WebApp.LocationManager
loc.init((inited) => {
  if (!loc.isLocationAvailable) return
  loc.getLocation((data) => {
    if (data) {
      console.log(data.latitude, data.longitude, data.accuracy)
    }
  })
})
loc.openSettings() // let user change permissions
```

### HapticFeedback (v6.1+)
```js
const hf = Telegram.WebApp.HapticFeedback

hf.impactOccurred('medium')   // light | medium | heavy | rigid | soft
hf.notificationOccurred('success') // success | error | warning
hf.selectionChanged()
```

---

## Biometrics

### BiometricManager (v7.2+)
```js
const bio = Telegram.WebApp.BiometricManager

bio.init(() => {
  if (!bio.isBiometricAvailable) return
  console.log(bio.biometricType) // "finger" | "face"

  bio.requestAccess({ reason: 'Secure login' }, (granted) => {
    if (!granted) return

    bio.authenticate({ reason: 'Verify identity' }, (success, token) => {
      if (success) useToken(token)
    })
  })
})

bio.updateBiometricToken('newToken', (updated) => {})
bio.openSettings()

// Properties
bio.deviceId        // unique hardware ID
bio.isAccessGranted
bio.isBiometricTokenSaved
```

---

## QR Scanner & Clipboard

### `web_app_open_scan_qr_popup` (v6.4+)
Open QR code scanner.
- `text` (string, optional) — helper text shown to user

```js
Telegram.WebApp.showScanQrPopup({ text: 'Scan ticket QR' }, (data) => {
  if (data) {
    processQR(data)
    Telegram.WebApp.closeScanQrPopup()
    return true // close scanner
  }
})
```

### `web_app_close_scan_qr_popup` (v6.4+)
Programmatically close the QR scanner.

### `web_app_read_text_from_clipboard` (v6.4+)
Read text from clipboard.
```js
Telegram.WebApp.readTextFromClipboard((text) => {
  if (text) handlePaste(text)
})
```

---

## Home Screen

### `web_app_add_to_home_screen` (v8.0+)
Prompt user to add the Mini App to their device home screen.
```js
Telegram.WebApp.addToHomeScreen()
```

### `web_app_check_home_screen` (v8.0+)
Check if the app is added to the home screen.
```js
Telegram.WebApp.checkHomeScreenStatus((status) => {
  // status: "unsupported" | "unknown" | "added" | "missed"
})
```

---

## Fullscreen & Orientation

### `web_app_request_fullscreen` (v8.0+)
Enter fullscreen mode (removes Telegram header and bottom bar).
```js
Telegram.WebApp.requestFullscreen()
```

### `web_app_exit_fullscreen` (v8.0+)
Exit fullscreen mode.
```js
Telegram.WebApp.exitFullscreen()
```

### `web_app_toggle_orientation_lock` (v8.0+)
Lock/unlock screen orientation.
```js
Telegram.WebApp.lockOrientation()
Telegram.WebApp.unlockOrientation()
```

---

## Inline Queries

### `web_app_switch_inline_query` (v6.7+)
Switch to inline query mode.
- `query` (string) — prefilled query text
- `chat_types` (array) — `["users", "bots", "groups", "channels"]`

```js
Telegram.WebApp.switchInlineQuery('search term', ['users', 'groups'])
```

---

## Payments

### `web_app_open_invoice` (v6.1+)
Open a payment invoice.
- `slug` (string) — invoice link slug

```js
Telegram.WebApp.openInvoice('invoice_slug', (status) => {
  // status: "paid" | "cancelled" | "failed" | "pending"
  if (status === 'paid') onPaymentSuccess()
})
```

---

## Swipe Behavior

### `web_app_setup_swipe_behavior` (v7.7+)
Control vertical swipe-to-close gesture.
```js
Telegram.WebApp.disableVerticalSwipes() // prevent accidental close during scrollable content
Telegram.WebApp.enableVerticalSwipes()
```

---

## Custom Methods

### `web_app_invoke_custom_method` (v6.9+)
Invoke custom Bot API methods. Used internally by CloudStorage, etc.
- `req_id` (string)
- `method` (string)
- `params` (object)
