# Architecture (Android)

```
app  ──depends on──▶  core (pure Kotlin/JVM)
 │                     ├─ CivilDate rules on java.time.LocalDate, Jalali conversion
 │                     ├─ Money, MoneyFormatter (5 languages), price parsing
 │                     ├─ Subscription billing: renewals, price history, pause/resume, pastCharges
 │                     ├─ Insights, ReminderPlanner
 │                     └─ FileStore (atomic JSON), BackupCodec (JSON/CSV), ServiceCatalog
 ├─ data/TamdidRepository      StateFlow<AppData?>, mutex-guarded update + save, onChange → reminders
 ├─ reminders/                 AlarmManager (inexact, no special permission) + boot/time receivers
 └─ ui/                        Compose screens, one ViewModel per screen, AppFormat CompositionLocal
```

Key decisions (same as iOS, see docs/ARCHITECTURE.md in [tamdid-IOS](https://github.com/Ali-Asadi-Dev/tamdid-IOS) for the full reasoning):

- **Date-only billing** (`LocalDate`), renewals computed from the anchor so month-ends never drift.
- **Money in minor units** (`Long`); formatting and parsing done by the app, not the platform, and pinned by shared vectors.
- **One JSON document** instead of Room: tens of records, atomic writes, the file is the backup format, and it is identical to iOS so backups move between platforms.
- **Manual DI** (`AppContainer`): the graph is small enough that a framework would add more than it saves.
- **AppCompatActivity** so the in-app language picker works on every API level.
