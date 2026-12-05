# Handle iCloud Not Available

When iCloud is not available, `NSUbiquitousKeyValueStore` stores `.ubiquitous` settings locally, without involving `SettingsService`. Decide whether the service should handle this case.
