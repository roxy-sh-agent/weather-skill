---
name: weather
description: Get current weather for your default location or any city. Use for (1) checking today's weather, (2) adding new locations with "weather add <city>", (3) getting weather for a specific city with "/weather <city>".
metadata: { "openclaw": { "emoji": "🌤️", "requires": { "bins": ["curl"] } } }
---

# Weather Skill

Manages multiple locations and fetches weather using wttr.in (no API key needed).

## Default Location

Berlin (stored in `skills/weather-locations/default`)

## Commands

### Get weather (default location)
```bash
curl -s "wttr.in/Berlin?format=3"
# Output: Berlin: ⛅️ +8°C
```

### Get weather for a specific city
```bash
curl -s "wttr.in/<City>?format=3"
# URL-encode spaces: New+York
```

### Add a new location
Store city names in `skills/weather-locations/locations.md`:

```markdown
# Weather Locations

## Default
- Berlin

## Additional
- New York
- Tokyo
- London
```

### Set new default
Update `skills/weather-locations/default` file with the city name.

## Format Options

- **Short**: `?format=3` → `London: ⛅️ +8°C`
- **Detailed**: `?format=%l:+%c+%t+%h+%w` → `London: ⛅️ +8°C 71% ↙5km/h`
- **Full**: `?T` (with colors)
- **PNG**: `wttr.in/Berlin.png`

## Tips

- URL-encode spaces: `New+York`
- Use airport codes: `JFK`
- Units: `?m` (metric), `?u` (USCS)
- Today only: `?1`, Current only: `?0`
