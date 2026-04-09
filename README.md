# 📦 Home Assistant – HelloFresh Delivery Tracker

Track your HelloFresh delivery date, time, and tracking URL automatically in Home Assistant – **no API key, no login, no token headaches**. Just your inbox.

> Whenever HelloFresh sends a shipping notification, Home Assistant parses the email and updates your sensors automatically.

---

## How it works

1. HelloFresh sends a shipping email with delivery date, time window, and tracking number
2. Home Assistant's built-in **IMAP integration** detects the new email
3. An **automation** extracts date, time, and tracking URL via regex
4. **Template sensors** display the data and disappear automatically after delivery

---

## Prerequisites

- Home Assistant (2024.x or later)
- [Mushroom Cards](https://github.com/piitaya/lovelace-mushroom) (for the dashboard card)
- An email account that receives HelloFresh shipping notifications
- IMAP access to that account (iCloud: app-specific password via [appleid.apple.com](https://appleid.apple.com))

---

## Setup

### 1. IMAP Integration

Add to `configuration.yaml`:

```yaml
imap:
  username: your@email.com
  password: !secret imap_password
  server: imap.mail.me.com        # iCloud – adjust for your provider
  port: 993
  folder: INBOX
  search: UnSeen UnDeleted FROM "notifications@mail.hellofresh.de"
  max_message_size: 30000
  charset: utf-8
  event_message_data:
    - text
```

Add to `secrets.yaml`:

```yaml
imap_password: your-app-specific-password
```

**iCloud users:** Generate an app-specific password at [appleid.apple.com](https://appleid.apple.com) → Sign-In & Security → App-Specific Passwords.

---

### 2. Helpers

Go to **Settings → Devices & Services → Helpers → + Create**:

| Type | Name | Entity ID |
|------|------|-----------|
| Date and time | HelloFresh Lieferdatum | `input_datetime.hellofresh_lieferdatum` |
| Text | HelloFresh Tracking URL | `input_text.hellofresh_tracking_url` |

---

### 3. Template Sensors

Add to `configuration.yaml`:

```yaml
template:
  - sensor:
      - name: "HelloFresh Lieferdatum"
        unique_id: hellofresh_lieferdatum_sensor
        icon: mdi:package-variant-closed
        state: >
          {{ states('input_datetime.hellofresh_lieferdatum') 
             | as_datetime | as_local | as_timestamp
             | timestamp_custom('%d.%m.%Y') }}

      - name: "HelloFresh Lieferzeit"
        unique_id: hellofresh_lieferzeit_sensor
        icon: mdi:clock-outline
        state: >
          {{ states('input_datetime.hellofresh_lieferdatum') 
             | as_datetime | as_local | as_timestamp
             | timestamp_custom('%H:%M') }} Uhr

      - name: "HelloFresh Tage bis Lieferung"
        unique_id: hellofresh_tage_bis_lieferung
        icon: mdi:calendar-clock
        unit_of_measurement: "d"
        state: >
          {% set lieferung = states('input_datetime.hellofresh_lieferdatum') 
             | as_datetime | as_local %}
          {% set heute = now().replace(hour=0, minute=0, second=0, microsecond=0) %}
          {{ [((lieferung.replace(hour=0, minute=0, second=0, microsecond=0)) - heute).days, 0] | max }}

      - name: "HelloFresh Status"
        unique_id: hellofresh_status
        icon: mdi:truck-delivery-outline
        state: >
          {% set lieferung = states('input_datetime.hellofresh_lieferdatum') 
             | as_datetime | as_local %}
          {% set heute = now().replace(hour=0, minute=0, second=0, microsecond=0) %}
          {% set tage = ((lieferung.replace(hour=0, minute=0, second=0, microsecond=0)) - heute).days %}
          {% if tage < 0 %}
            Zugestellt
          {% elif tage == 0 %}
            Heute
          {% elif tage == 1 %}
            Morgen
          {% else %}
            In {{ tage }} Tagen
          {% endif %}
```

Reload template entities via **Developer Tools → YAML → Template Entities**.

---

### 4. Automation

Create a new automation via **Settings → Automations → + Create → Edit in YAML**:

```yaml
alias: HelloFresh Liefermail parsen
description: Extracts delivery date, time and tracking URL from HelloFresh shipping emails
trigger:
  - trigger: event
    event_type: imap_content
    event_data:
      sender: notifications@mail.hellofresh.de
condition: []
action:
  - variables:
      body: "{{ trigger.event.data.text }}"
      datum_match: >
        {{ body | regex_findall('(\d{1,2})\.\s*(Januar|Februar|März|April|Mai|Juni|Juli|August|September|Oktober|November|Dezember)\s*(\d{4})') }}
      uhrzeit_match: >
        {{ body | regex_findall('Lieferzeitraum:\s*(\d{1,2}:\d{2})\s*Uhr') }}
      tracking_match: >
        {{ body | regex_findall('Sendungsnummer:\s*([a-f0-9]+)_') }}
      tracking_url: >
        {% if tracking_match | length > 0 %}
          https://status.hellofresh.de/{{ tracking_match[0] }}
        {% else %}
          {% endif %}
  - if:
      - condition: template
        value_template: "{{ datum_match | length > 0 }}"
    then:
      - variables:
          tag: "{{ datum_match[0][0] }}"
          monat_name: "{{ datum_match[0][1] }}"
          jahr: "{{ datum_match[0][2] }}"
          monat: >
            {% set monate = {
              'Januar': '01', 'Februar': '02', 'März': '03',
              'April': '04', 'Mai': '05', 'Juni': '06',
              'Juli': '07', 'August': '08', 'September': '09',
              'Oktober': '10', 'November': '11', 'Dezember': '12'
            } %}
            {{ monate[monat_name] }}
          uhrzeit: >
            {{ uhrzeit_match[0] if uhrzeit_match | length > 0 else '08:00' }}
      - action: input_datetime.set_datetime
        target:
          entity_id: input_datetime.hellofresh_lieferdatum
        data:
          datetime: >
            {{ '%s-%s-%02d %s:00' | format(jahr, monat, tag | int, uhrzeit) }}
  - if:
      - condition: template
        value_template: "{{ tracking_match | length > 0 }}"
    then:
      - action: input_text.set_value
        target:
          entity_id: input_text.hellofresh_tracking_url
        data:
          value: "{{ tracking_url }}"
  - action: telegram_bot.send_message
    data:
      message: >
        📦 HelloFresh kommt am 
        {{ states('input_datetime.hellofresh_lieferdatum') 
           | as_datetime | as_local | as_timestamp
           | timestamp_custom('%A, %d.%m.%Y um %H:%M') }} Uhr!
mode: single
```

> **Note:** Remove or adjust the `telegram_bot.send_message` action if you don't use Telegram.

---

### 5. Automation: Delivery Day Reminder

```yaml
alias: HelloFresh Lieferung heute
description: Morning notification on delivery day
trigger:
  - trigger: time
    at: "07:30:00"
condition:
  - condition: template
    value_template: >
      {{ states('input_datetime.hellofresh_lieferdatum') | as_datetime | as_local 
         | timestamp_custom('%Y-%m-%d') == now().strftime('%Y-%m-%d') }}
action:
  - action: telegram_bot.send_message
    data:
      message: >
        🥘 Deine HelloFresh Box kommt heute um 
        {{ states('input_datetime.hellofresh_lieferdatum') 
           | as_datetime | as_local | as_timestamp
           | timestamp_custom('%H:%M') }} Uhr!
mode: single
```

---

### 6. Dashboard Card (Mushroom)

```yaml
type: custom:mushroom-template-card
primary: >
  🥘 HelloFresh – {{ states('sensor.hellofresh_status') }}
secondary: >
  {{ states('sensor.hellofresh_lieferdatum') }} um {{ states('sensor.hellofresh_lieferzeit') }}
icon: mdi:package-variant-closed
icon_color: >
  {% if states('sensor.hellofresh_status') == 'Heute' %}
    green
  {% elif states('sensor.hellofresh_status') == 'Morgen' %}
    orange
  {% else %}
    blue
  {% endif %}
badge_icon: mdi:truck-delivery-outline
badge_color: >
  {% if states('sensor.hellofresh_status') == 'Heute' %}
    green
  {% else %}
    grey
  {% endif %}
tap_action:
  action: url
  url_path: "{{ states('input_text.hellofresh_tracking_url') }}"
visibility:
  - condition: template
    value_template: >
      {{ states('sensor.hellofresh_status') not in ['Zugestellt', 'unavailable', 'unknown'] }}
```

---

## Sensors

| Entity | Description |
|--------|-------------|
| `sensor.hellofresh_lieferdatum` | Delivery date (e.g. `01.04.2026`) |
| `sensor.hellofresh_lieferzeit` | Delivery time window (e.g. `12:20 Uhr`) |
| `sensor.hellofresh_tage_bis_lieferung` | Days until delivery |
| `sensor.hellofresh_status` | `Heute` / `Morgen` / `In X Tagen` / `Zugestellt` |
| `input_text.hellofresh_tracking_url` | Clickable tracking link |

---

## Notes

- The dashboard card **disappears automatically** after delivery and reappears with the next shipping email
- Tapping the card opens the HelloFresh tracking page directly
- This integration works with any email provider that supports IMAP – not just iCloud
- Tested with German HelloFresh shipping emails (`notifications@mail.hellofresh.de`)

---

## Disclaimer

This project is not affiliated with, endorsed by, or in any way connected to HelloFresh. All product names and trademarks are the property of their respective owners.

---

## Credits

Built by [@flotomation](https://www.instagram.com/flotomation) – follow for more Home Assistant content.
