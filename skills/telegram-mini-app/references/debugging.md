# Telegram Mini Apps — Debugging Reference

## Enabling Debug Mode

### Telegram Desktop (Windows/Linux)
1. Download Beta Version
2. Settings > Advanced > Experimental settings
3. Enable "Enable webview inspecting"
4. Right-click inside Mini App > "Inspect"

### Telegram for macOS
1. Download Beta Version
2. Click Settings icon 5 times quickly to open Debug Menu
3. Enable "Debug Mini Apps"
4. Right-click inside Mini App > "Inspect Element"

### Telegram for Android
1. Enable USB Debugging on device
2. In Telegram: Settings > long-press version number twice
3. Select "Enable WebView Debug"
4. Connect device to computer
5. Open `chrome://inspect/#devices` in Chrome
6. Find the Mini App webview and click "inspect"

### Telegram for iOS
1. iOS device: Settings > Safari > Advanced > Enable "Web Inspector"
2. macOS: Safari > Settings > Advanced > "Show features for web developers"
3. Connect iOS device via USB cable
4. Open Mini App in Telegram
5. Safari menu: Develop > [iPhone name] > select the webview URL

## In-App Debugging with Eruda

When native dev tools aren't available, inject Eruda — a lightweight in-browser console.

### Via CDN
```html
<script src="https://cdn.jsdelivr.net/npm/eruda"></script>
<script>eruda.init()</script>
```

### Via npm
```js
import eruda from 'eruda'
eruda.init()
```

Shows interactive console, network inspector, DOM explorer, and more as a floating widget.

## Test Environment

Use Telegram's test environment for development. Benefits:
- Allows HTTP URLs (no HTTPS required)
- Allows direct IP addresses
- Separate from production — no risk to live users

Access test environment:
- **iOS**: Settings > tap version 10 times > select test environment
- **Android**: Create a new account on `149.154.167.40:443`
- **Desktop**: Use `--test-dc` launch flag
- **macOS**: Click Settings icon 10 times

Create a **separate bot** in the test environment via `@BotFather` there.

## Common Issues

**Mini App not loading**: Verify URL is HTTPS in production, accessible publicly, and not blocked by CORS.

**`initData` empty**: Only populated when launched from Telegram (not direct browser access). Use test environment for development.

**Theme variables undefined**: App loaded outside Telegram context. Add fallback values:
```css
body {
  background: var(--tg-theme-bg_color, #ffffff);
  color: var(--tg-theme-text_color, #000000);
}
```

**Viewport height jumps**: Wait for `is_state_stable: true` before adjusting layout. Mobile bottom sheet causes unstable viewport during drag.

**`sendData` not working**: Only works when launched via keyboard button. Use CloudStorage or server API for other launch methods.

**Buttons not showing**: Call `.show()` after configuring. Buttons are hidden by default.

**Events not firing**: Check Bot API version compatibility. Use `Telegram.WebApp.version` to verify.
