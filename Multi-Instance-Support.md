# Multi Instance Support

MBTOP v1.6.1 introduced **Multi Instance Support**, allowing you to run multiple mbtop instances simultaneously without configuration conflicts.

**New in v1.6.3**: Visual instance indicators (P/S) in panel headers show at a glance which instance can save settings.

---

## The Problem

When running multiple mbtop instances (e.g., monitoring different aspects of your system in different terminal windows), the last instance to close would overwrite the configuration file, potentially losing settings changes made in other instances.

**Example scenario:**
1. You open mbtop in Terminal 1 and change the theme
2. You open mbtop in Terminal 2 and adjust the update rate
3. You close Terminal 1 (saves theme + default update rate)
4. You close Terminal 2 (saves default theme + new update rate)
5. **Result**: Your theme change from Terminal 1 is lost!

---

## The Solution

A new **"Prevent AutoSave"** setting under **System > Multi Instance** marks instances as read-only.

### When Enabled:
- The instance will **not** save configuration changes on exit
- Your primary instance's settings remain protected
- You can still view and use all features
- Changes won't persist (intentionally)

### When Disabled (Default):
- Normal behavior - settings save on exit
- Use this for your primary/main instance

---

## How to Use It

### Step 1: Open Settings
Press `m` (menu) or `Esc` from the main interface.

### Step 2: Navigate to Multi Instance
1. Go to the **System** tab
2. Find the **Multi Instance** section

### Step 3: Enable Prevent AutoSave
Toggle **Prevent AutoSave** to `[✓]` (enabled) on secondary instances.

![Multi Instance Settings](https://raw.githubusercontent.com/marcoxyz123/mbtop/main/Img/MultiInstance-settngs.png)

> **Note**: Changes require a restart to take effect.

---

## Visual Demo

The animation below shows how the Multi Instance feature protects your configuration:

![Multi Instance Demo](https://raw.githubusercontent.com/marcoxyz123/mbtop/main/Img/MultiInstance-demo.gif)

When `Prevent AutoSave` is enabled, secondary instances won't overwrite your primary instance's settings.

---

## Recommended Workflow

```mermaid
flowchart TB
    subgraph Primary["Primary Instance (Main Terminal)"]
        P1["Start mbtop"]
        P2["Configure settings"]
        P3["Keep Prevent AutoSave: OFF"]
        P4["Settings save on exit ✓"]
    end

    subgraph Secondary["Secondary Instances (Other Terminals)"]
        S1["Start mbtop"]
        S2["Enable Prevent AutoSave"]
        S3["Use for monitoring"]
        S4["Close anytime - no save"]
    end

    P1 --> P2
    P2 --> P3
    P3 --> P4

    S1 --> S2
    S2 --> S3
    S3 --> S4

    style Primary fill:#16c79a,stroke:#0f3460
    style Secondary fill:#e94560,stroke:#0f3460
```

### Best Practices

| Instance Type | Prevent AutoSave | Purpose |
|---------------|------------------|---------|
| **Primary** | OFF (default) | Main configuration, make changes here |
| **Secondary** | ON | Read-only monitoring, safe to close anytime |

---

## Technical Details

### Configuration Location
Settings are stored in `~/.config/mbtop/mbtop.conf`

### How It Works
When `prevent_autosave = True`:
1. Configuration file is read on startup (normal)
2. All UI interactions work normally
3. On exit, the save step is **skipped**
4. Original configuration remains unchanged

### Read-Only Indicator
When Prevent AutoSave is enabled, you may see a brief notification that the instance is in read-only mode.

### Instance Indicator (v1.6.3+)

Each panel header now displays an instance indicator showing whether settings can be saved:

| Indicator | Meaning | Description |
|-----------|---------|-------------|
| **(P)** | Primary | Settings **will be saved** on exit |
| **(S)** | Secondary | Read-only mode, settings **will not be saved** |

![Instance Indicator](https://raw.githubusercontent.com/marcoxyz123/mbtop/main/Img/MultiInstance-Indicator.png)

This visual indicator helps you immediately identify which instance is your "primary" (where configuration changes persist) and which instances are "secondary" (read-only).

---

## Troubleshooting

### Changes Not Persisting
**Problem**: I made changes but they disappeared after restart.

**Solution**: Check if `Prevent AutoSave` is accidentally enabled. Open Settings > System > Multi Instance and ensure it's OFF for your primary instance.

### Setting Conflicts Between Instances
**Problem**: Different instances show different settings.

**Solution**:
1. Close all mbtop instances
2. Start one instance
3. Make your desired changes
4. Exit to save
5. Start secondary instances with `Prevent AutoSave` enabled

---

## See Also

- **[Settings Menu](Settings-Menu.md)** - Complete settings reference
- **[Preset Builder](Preset-Builder.md)** - Layout customization
