# **High-Level Development Plan**

## Version 0.1

1. **Core Go Script**

   - **File Organization:** Implement functions to move files based on type.
   - **Desktop Cleaning:** Function to trigger cleanup, targeting the user's desktop.
   - **Download Monitoring:** Function to watch download folder, move files on completion.
   - **Basic PC Cleaning:** Function to scan directories and identify unused files (based on timeframe and size criteria).

2. **Config File Handling**

- **Read/Load:** Implement a function to load and parse the JSON config file.
- **Data Structure:** Design in-memory data structures (Go structs) to hold config data for easy use by the script functionalities.

3.  **Error Handling**

    - **Logging:** Set up logging (consider a simple file logger to start).
    - **Basic Notifications (Future):** Lay the groundwork for how the script might push notifications to the UI. (Placeholders initially)

4.  **Svelte UI Foundations**
    - **"Skeleton" UI:** Create the basic layout (table, settings area).
    - **Config Integration:** Connect the UI to display initial config settings.
    - **File Action Table:** Display actions taken by the script in the table.

**JSON Config File**

```json
{
"desktop_cleaning": {
    "enabled": true,
    "frequency": "on_demand",
    "file_mappings": {
      "audio": [".mp3", ".wav", ".aac", ".flac", ".ogg", ".wma"],
      "video": [".mp4", ".avi", ".mov", ".mkv", ".webm", ".wmv"],
      "images": [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".tiff", ".webp"],
      "documents": {
        "text": [".doc", ".docx", ".odt", ".txt", ".rtf"],
        "pdf": [".pdf"],
        "presentations": [".ppt", ".pptx", ".odp", ".key"]
      },
      "code": [".py", ".java", ".js", ".cpp", ".cs", ".html", ".css", ".php", ".rb"],
      "spreadsheets": [".xls", ".xlsx", ".ods", ".csv"],
      "databases": [".db", ".sql", ".mdb", ".accdb"],
      "executables": [".exe", ".sh", ".bat", ".app", ".dmg", ".deb", ".rpm"],
      "installations": [".msi", ".dmg", ".rpm", ".deb"],
      "configuration": [".ini", ".conf", ".yaml", ".json", ".properties", ".xml"],
      "backups": [".bak", ".dump", ".zip", ".tar.gz"],
      "fonts": [".ttf", ".otf", ".woff", ".woff2"],
      "logs": [".log", ".csv", ".xml", ".json"],
      "temporary": [".tmp", ".bak", ".swp"],
      "default": "C:\\Users\\<username>\\Documents\\Others"
    }
  },
  "download_monitoring": {
    "enabled": true,
    "target_folder": "C:\\Users\\<username>\\Downloads",
    "file_mappings": {
      "audio": [".mp3", ".wav", ".aac", ".flac", ".ogg", ".wma"],
      "video": [".mp4", ".avi", ".mov", ".mkv", ".webm", ".wmv"],
      "images": [".jpg", ".jpeg", ".png", ".gif", ".bmp", ".tiff", ".webp"],
      "documents": {
        "text": [".doc", ".docx", ".odt", ".txt", ".rtf"],
        "pdf": [".pdf"],
        "presentations": [".ppt", ".pptx", ".odp", ".key"]
      },
      "code": [".py", ".java", ".js", ".cpp", ".cs", ".html", ".css", ".php", ".rb"],
      "spreadsheets": [".xls", ".xlsx", ".ods", ".csv"],
      "databases": [".db", ".sql", ".mdb", ".accdb"],
      "executables": [".exe", ".sh", ".bat", ".app", ".dmg", ".deb", ".rpm"],
      "installations": [".msi", ".dmg", ".rpm", ".deb"],
      "configuration": [".ini", ".conf", ".yaml", ".json", ".properties", ".xml"],
      "backups": [".bak", ".dump", ".zip", ".tar.gz"],
      "fonts": [".ttf", ".otf", ".woff", ".woff2"],
      "logs": [".log", ".csv", ".xml", ".json"],
      "temporary": [".tmp", ".bak", ".swp"],
      "default": "C:\\Users\\<username>\\Documents\\Others"
    }
  },
  "pc_cleaner": {
    "enabled": true,
    "search_scopes": ["C:\\Users\\<username>\\Documents", "C:\\Users\\<username>\\Downloads"],
    "unused_criteria": {
      "timeframe_days": 30,
      "min_size_kb": 1024
    }
  }
}
```

## Version 0.2

```json
{
  "desktop_cleaning": {
    "enabled": true,
    "frequency": "on_demand",
    "file_mappings": {
      "images": "C:\\Users\\<username>\\Documents\\Images",
      // ... other mappings
      "default": "C:\\Users\\<username>\\Documents\\Others"
    }
  },
  "download_monitoring": {
    // Same structure as desktop_cleaning
  },
  "pc_cleaner": {
    "enabled": true,
    "search_scopes": [
      "C:\\Users\\<username>\\Documents",
      "C:\\Users\\<username>\\Downloads"
    ],
    "unused_criteria": {
      "timeframe_months": 6,
      "min_size_kb": 1024
    }
  },
  "ui_settings": {
    "show_progress": true,
    "error_notifications": "popup"
  },
  "advanced_actions": {
    "file_types": {
      ".exe": ["execute"],
      ".zip": ["unzip"]
    }
  }
}
```

**New Additions**

- **ui_settings:** Basic UI settings (progress indicators, error notification types).
- **advanced_actions:** Here, we map file types to an array of allowed actions for future implementation.

## Version 0.3

1. **Core Golang Script** (Same as before)

2. **Config File Handling** (Same as before)

3. **Error Handling**

   - **Logging:** Essential for debugging and troubleshooting.
   - **Error Reporting to UI:** Since the UI is embedded, potentially add an API endpoint in the Go script that can expose the log or recent errors to be fetched by the UI.

4. **Svelte UI**
   - **Build Standalone:** Build the Svelte UI as a separate static web app.
   - **Embed UI Files:** Use Go's embed feature ([https://pkg.go.dev/embed](https://pkg.go.dev/embed)) to include the built UI files directly in the executable.
   - **Config Access:** When the Svelte UI initializes, it'll fetch the config via an API call to the Go back-end.
   - **UI Updates:** The Svelte UI will regularly poll the Go back-end for updates on file actions or to retrieve any error messages.

**API Considerations**

The Go script will need to provide at least these basic API endpoints:

- `/config` (GET): Return the current JSON configuration.
- `/file-actions` (GET): Return recent file actions taken for the UI table.
- `/errors` (GET): Return a list of recent errors or log entries.

**JSON File Updates**

We'll likely need a function in the Go script to modify and re save the JSON config file when the user makes changes in the UI.
