# Telegram Mini Apps — Init Data Reference

Init data is cryptographically signed parameters passed to Mini Apps at launch. Use it for user identification and authorization.

## Table of Contents

- [Retrieving Init Data](#retrieving-init-data)
- [WebAppInitData Structure](#webappinitdata-structure)
- [WebAppUser Object](#webappuser-object)
- [WebAppChat Object](#webappchat-object)
- [Validation via Bot Token (HMAC-SHA256)](#validation-via-bot-token)
- [Validation via Public Key (Ed25519)](#validation-via-public-key)
- [Sending to Server](#sending-to-server)
- [Security Best Practices](#security-best-practices)

---

## Retrieving Init Data

### Via `Telegram.WebApp`
```js
// Raw query string (for server validation)
const raw = Telegram.WebApp.initData

// Parsed object (NOT validated — client-side only)
const data = Telegram.WebApp.initDataUnsafe
const user = data.user
console.log(user.id, user.first_name, user.language_code)
```

### Via `@tma.js/sdk`
```js
import { retrieveLaunchParams, retrieveRawInitData } from '@tma.js/sdk'

const raw = retrieveRawInitData() // string for server
const { initData } = retrieveLaunchParams() // parsed
```

---

## WebAppInitData Structure

| Field | Type | Description |
|-------|------|-------------|
| `query_id` | string? | Unique session ID. Present when launched from inline button. Use with `answerWebAppQuery()` |
| `user` | WebAppUser? | Current user info. Available in most contexts |
| `receiver` | WebAppUser? | Bot or chat partner. Available in attachment menu |
| `chat` | WebAppChat? | Chat info. Available in attachment menu launched from groups/channels |
| `chat_type` | string? | `"sender"`, `"private"`, `"group"`, `"supergroup"`, `"channel"` |
| `chat_instance` | string? | Unique identifier for the chat session |
| `start_param` | string? | Value from `startapp` URL parameter (direct link launch) |
| `can_send_after` | number? | Unix timestamp after which `sendData` is allowed (rate limit) |
| `auth_date` | number | Unix timestamp when init data was created |
| `hash` | string | HMAC-SHA256 signature for bot token validation |
| `signature` | string? | Ed25519 signature for third-party validation |

---

## WebAppUser Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | number | Unique Telegram user ID |
| `is_bot` | boolean? | True if user is a bot |
| `first_name` | string | User's first name |
| `last_name` | string? | User's last name |
| `username` | string? | Username without @ |
| `language_code` | string? | IETF language tag (e.g. `"en"`, `"ru"`) |
| `is_premium` | boolean? | True if Telegram Premium subscriber |
| `added_to_attachment_menu` | boolean? | True if user added bot to attachment menu |
| `allows_write_to_pm` | boolean? | True if user allows the bot to write messages |
| `photo_url` | string? | User's profile photo URL |

---

## WebAppChat Object

| Field | Type | Description |
|-------|------|-------------|
| `id` | number | Chat ID |
| `type` | string | `"group"`, `"supergroup"`, `"channel"` |
| `title` | string | Chat title |
| `username` | string? | Chat username |
| `photo_url` | string? | Chat photo URL |

---

## Validation via Bot Token

HMAC-SHA256 validation using your bot's secret token. Use when your server has the bot token.

### Algorithm
1. Parse `initData` as query string
2. Extract and remove `hash` parameter
3. Sort remaining key=value pairs alphabetically
4. Join with `\n` to create `data_check_string`
5. Compute `secret_key = HMAC-SHA256("WebAppData", bot_token)`
6. Compute `check_hash = HMAC-SHA256(secret_key, data_check_string)`
7. Compare `check_hash` hex digest with extracted `hash`

### Node.js Example
```js
import crypto from 'crypto'

function validateInitData(initDataRaw, botToken) {
  const params = new URLSearchParams(initDataRaw)
  const hash = params.get('hash')
  params.delete('hash')

  const pairs = [...params.entries()]
    .sort(([a], [b]) => a.localeCompare(b))
    .map(([k, v]) => `${k}=${v}`)
    .join('\n')

  const secretKey = crypto
    .createHmac('sha256', 'WebAppData')
    .update(botToken)
    .digest()

  const checkHash = crypto
    .createHmac('sha256', secretKey)
    .update(pairs)
    .digest('hex')

  return checkHash === hash
}
```

### With `@tma.js/init-data-node`
```js
import { validate, parse } from '@tma.js/init-data-node'

// Throws if invalid or expired
validate(initDataRaw, botToken, { expiresIn: 3600 })

const data = parse(initDataRaw)
console.log(data.user.id)
```

---

## Validation via Public Key

Ed25519 signature validation. Use for third-party services that don't have the bot token.

### Algorithm
1. Parse `initData` as query string
2. Extract and remove `hash` and `signature` parameters
3. Sort remaining key=value pairs alphabetically
4. Create data_check_string: `{bot_id}:WebAppData\n{sorted_pairs}`
5. Verify Ed25519 signature against Telegram's public key

### Public Key (Production)
```
e7bf03a2fa4602af4580703d88dda5bb59f32ed8b02a56c187fe7d34caed242d
```

---

## Sending to Server

Convention: send raw init data in `Authorization` header with `tma` prefix.

```js
const raw = Telegram.WebApp.initData

fetch('/api/data', {
  headers: { Authorization: `tma ${raw}` }
})
```

Server extracts and validates:
```js
app.use((req, res, next) => {
  const auth = req.headers.authorization || ''
  const [type, data] = auth.split(' ')
  if (type !== 'tma' || !data) return res.status(401).end()

  try {
    validate(data, BOT_TOKEN, { expiresIn: 3600 })
    req.initData = parse(data)
    next()
  } catch {
    res.status(401).end()
  }
})
```

---

## Security Best Practices

- **Always validate server-side** — `initDataUnsafe` is NOT authenticated
- **Check `auth_date` expiry** — reject stale init data (recommended: 1 hour)
- **Use HTTPS** in production — init data is transmitted in headers
- **Never trust client-side parsed data** for authorization decisions
- **Store `user.id`** as the primary identifier — it's stable across sessions
