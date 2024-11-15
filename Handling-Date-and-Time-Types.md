## DateTime

In **Sharp ORM**, `DateTime` objects have special behavior related to time zones:

- The time zone is **automatically adjusted** based on the configuration defined in the **Translation Registry**.
- This behavior ensures that database operations are aligned with the expected time zone for the application.

### Example:
```csharp
var registry = new TranslationRegistry
{
    DbTimeZone = TimeZoneInfo.Utc, // Database time zone is set to UTC
    TimeZone = TimeZoneInfo.FindSystemTimeZoneById("Europe/Lisbon") // Application time zone is set to a random time zone (e.g., Europe/Lisbon)
};
```

---

## TimeSpan, DateOnly, and TimeOnly

For `TimeSpan`, `DateOnly`, and `TimeOnly` types:

- **No time zone is applied**.
- These types are handled as neutral, preserving the exact values provided or stored without any transformations related to time zones.