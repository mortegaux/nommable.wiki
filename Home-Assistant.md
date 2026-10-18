# Home Assistant

Nommable exposes four read-only endpoints that return small JSON summaries for automation — for example, showing tonight's dinner or low-stock items on a Home Assistant dashboard. They only read data; they never change anything.

All four endpoints require authentication, and they use Nommable's existing session auth. There are no separate API tokens yet — personal API tokens are a planned follow-up (issue #34).

## Authenticate

Two ways to authenticate:

- **Browser / same-origin requests:** sign in via the web UI. Login sets the signed `nommable.session_token` cookie, and same-origin requests (including direct navigation to the endpoint URLs) authenticate with it.
- **Home Assistant / API clients:** send `Authorization: Bearer <session token>`, where the session token is the `token` from the `POST /api/auth/login` JSON response. Alternatively, send the signed cookie itself as a `Cookie: nommable.session_token=<value>` header (copy the value from browser devtools after signing in) — but note the cookie value is HMAC-signed and is **not** a Bearer token; sending it as `Authorization: Bearer` will fail.

Session tokens expire — if a sensor starts returning 401, sign in again and refresh the token.

## Endpoints

`GET`, all require auth:

- `/api/home-assistant/tonights-dinner` — today's dinner if one is planned, otherwise all of today's meals: `{ date, meals: [{ planId, planName, mealId, mealType, recipeId, recipeTitle, time, notes }], count }`
- `/api/home-assistant/low-stock` — `{ items: [{ id, name, quantity, unit, category, location }], count }`
- `/api/home-assistant/expiring?days=7` — items expiring within the window (default 7, clamped 1–30), soonest first: `{ windowDays, items: [{ id, name, quantity, unit, category, location, expirationDate, daysUntilExpiry }], count }`
- `/api/home-assistant/shopping-lists` — lists with unchecked items: `{ lists: [{ id, name, uncheckedCount, totalCount, items: [{ name, quantity, unit, category }] }], count, totalUnchecked }`

Derivation matches the Kitchen Today screen (same 7-day expiry window, same dinner-preferred rule, same local-calendar-day math).

## Home Assistant configuration

Add one REST sensor per summary to your `configuration.yaml`. Copy the block below verbatim from the Nommable README.

Note: the first sensor in the README block contains a duplicated `Authorization` line. It is preserved here exactly as it appears in the README; the duplicate is harmless (the second line wins), but you may delete one of the two identical lines.

```yaml
# configuration.yaml — one REST sensor per summary
# Bearer token = `token` from the POST /api/auth/login JSON response
rest:
  - resource: http://localhost:8992/api/home-assistant/tonights-dinner
    headers:
      Authorization: 'Bearer <session token from login response>'
      Authorization: 'Bearer <session token from login response>'
    sensor:
      - name: "Tonight's Dinner"
        value_template: "{{ value_json.meals[0].recipeTitle if value_json.count > 0 else 'Nothing planned' }}"
        json_attributes:
          - meals
          - count
  - resource: http://localhost:8992/api/home-assistant/low-stock
    headers:
      Authorization: 'Bearer <session token from login response>'
    sensor:
      - name: 'Low Stock Items'
        value_template: '{{ value_json.count }}'
        json_attributes:
          - items
  - resource: http://localhost:8992/api/home-assistant/expiring
    headers:
      Authorization: 'Bearer <session token from login response>'
    sensor:
      - name: 'Expiring Items'
        value_template: '{{ value_json.count }}'
        json_attributes:
          - items
  - resource: http://localhost:8992/api/home-assistant/shopping-lists
    headers:
      Authorization: 'Bearer <session token from login response>'
    sensor:
      - name: 'Active Shopping Lists'
        value_template: '{{ value_json.totalUnchecked }}'
        json_attributes:
          - lists
```

Replace `http://localhost:8992` with your Nommable URL, and replace `<session token from login response>` with the `token` from the `POST /api/auth/login` JSON response. After reloading the REST integration, the sensors `Tonight's Dinner`, `Low Stock Items`, `Expiring Items`, and `Active Shopping Lists` appear in Home Assistant.

## See also

- [Meal Planning](https://github.com/mortegaux/nommable/wiki/Meal-Planning)
- [Pantry](https://github.com/mortegaux/nommable/wiki/Pantry)
- [Shopping Lists](https://github.com/mortegaux/nommable/wiki/Shopping-Lists)
- [Getting Started](https://github.com/mortegaux/nommable/wiki/Getting-Started)