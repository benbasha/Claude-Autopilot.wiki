# Configuration Guide

ClaudeLoop offers extensive configuration options to customize its behavior for your specific workflow and environment.

## Accessing Settings

### VS Code Settings UI
1. Open Settings: `File → Preferences → Settings` (`Cmd/Ctrl + ,`)
2. Search for "ClaudeLoop" or navigate to `Extensions → ClaudeLoop`
3. Modify settings using the UI

### Settings JSON
Add configuration to your VS Code `settings.json`:
```json
{
  "claudeLoop.developmentMode": true,
  "claudeLoop.queue.maxSize": 500,
  "claudeLoop.session.autoStart": false
}
```

## Core Settings

### Development Mode
```json
{
  "claudeLoop.developmentMode": false
}
```
- **Type**: Boolean
- **Default**: `false`
- **Description**: Enable development mode with debug controls and testing features
- **When to use**: During development or when you need detailed logging

### Queue Configuration

#### Maximum Queue Size
```json
{
  "claudeLoop.queue.maxSize": 1000
}
```
- **Type**: Number
- **Default**: `1000`
- **Range**: 10 - 10,000
- **Description**: Maximum number of messages in queue before cleanup
- **Recommendation**: Increase for large batch operations, decrease for memory conservation

#### Maximum Message Size
```json
{
  "claudeLoop.queue.maxMessageSize": 50000
}
```
- **Type**: Number
- **Default**: `50000` bytes
- **Range**: 1,000 - 1,000,000 bytes
- **Description**: Maximum size of individual message text
- **Note**: Large messages may impact performance

#### Maximum Output Size
```json
{
  "claudeLoop.queue.maxOutputSize": 100000
}
```
- **Type**: Number
- **Default**: `100000` bytes
- **Range**: 1,000 - 1,000,000 bytes
- **Description**: Maximum size of message output
- **Note**: Limits memory usage for large outputs

#### Retention Period
```json
{
  "claudeLoop.queue.retentionHours": 24
}
```
- **Type**: Number
- **Default**: `24` hours
- **Range**: 1 - 168 hours (1 week)
- **Description**: Hours to keep completed messages before cleanup

#### Auto Maintenance
```json
{
  "claudeLoop.queue.autoMaintenance": true
}
```
- **Type**: Boolean
- **Default**: `true`
- **Description**: Enable automatic queue maintenance and cleanup
- **Recommendation**: Keep enabled unless you need manual control

## Session Management

### Auto Start
```json
{
  "claudeLoop.session.autoStart": false
}
```
- **Type**: Boolean
- **Default**: `false`
- **Description**: Automatically start Claude session when extension activates
- **Use case**: Enable for automated workflows

### Skip Permissions
```json
{
  "claudeLoop.session.skipPermissions": true
}
```
- **Type**: Boolean
- **Default**: `true`
- **Description**: Skip Claude CLI permission prompts using `--dangerously-skip-permissions`
- **⚠️ Security**: Only use in trusted development environments

### Health Check Interval
```json
{
  "claudeLoop.session.healthCheckInterval": 30000
}
```
- **Type**: Number
- **Default**: `30000` milliseconds (30 seconds)
- **Range**: 5,000 - 300,000 milliseconds
- **Description**: Interval for Claude process health checks
- **Performance**: Longer intervals reduce CPU usage but slower error detection

## Sleep Prevention

### Enable Sleep Prevention
```json
{
  "claudeLoop.sleepPrevention.enabled": true
}
```
- **Type**: Boolean
- **Default**: `true`
- **Description**: Prevent computer from sleeping while processing queue
- **Use case**: Essential for long-running batch operations

### Sleep Prevention Method
```json
{
  "claudeLoop.sleepPrevention.method": "auto"
}
```
- **Type**: String
- **Options**: 
  - `"auto"` - Automatically detect best method for your platform
  - `"caffeinate"` - macOS caffeinate command
  - `"powershell"` - Windows PowerShell method
  - `"systemd-inhibit"` - Linux systemd method
- **Default**: `"auto"`
- **Recommendation**: Use "auto" unless you have specific requirements

## History & Logging

### Maximum History Runs
```json
{
  "claudeLoop.history.maxRuns": 20
}
```
- **Type**: Number
- **Default**: `20`
- **Range**: 1 - 100
- **Description**: Maximum number of history runs to keep
- **Storage**: Higher values use more storage space

### Auto Save History
```json
{
  "claudeLoop.history.autoSave": true
}
```
- **Type**: Boolean
- **Default**: `true`
- **Description**: Automatically save workspace history
- **Recommendation**: Keep enabled for workflow continuity

### Enable Logging
```json
{
  "claudeLoop.logging.enabled": false
}
```
- **Type**: Boolean
- **Default**: `false`
- **Description**: Enable debug logging
- **Use case**: Enable when troubleshooting issues

### Logging Level
```json
{
  "claudeLoop.logging.level": "info"
}
```
- **Type**: String
- **Options**: `"error"`, `"warn"`, `"info"`, `"debug"`
- **Default**: `"info"`
- **Description**: Logging level for debug output
- **Performance**: "debug" level may impact performance

## Configuration Presets

### Development Preset
Optimized for development and testing:
```json
{
  "claudeLoop.developmentMode": true,
  "claudeLoop.logging.enabled": true,
  "claudeLoop.logging.level": "debug",
  "claudeLoop.session.autoStart": false,
  "claudeLoop.queue.maxSize": 100,
  "claudeLoop.history.maxRuns": 10
}
```

### Production Preset
Optimized for large-scale processing:
```json
{
  "claudeLoop.developmentMode": false,
  "claudeLoop.logging.enabled": false,
  "claudeLoop.session.autoStart": true,
  "claudeLoop.session.skipPermissions": true,
  "claudeLoop.queue.maxSize": 2000,
  "claudeLoop.queue.autoMaintenance": true,
  "claudeLoop.sleepPrevention.enabled": true,
  "claudeLoop.history.maxRuns": 50
}
```

### Minimal Preset
Lightweight configuration for basic usage:
```json
{
  "claudeLoop.queue.maxSize": 50,
  "claudeLoop.queue.retentionHours": 6,
  "claudeLoop.history.maxRuns": 5,
  "claudeLoop.sleepPrevention.enabled": false,
  "claudeLoop.logging.enabled": false
}
```

## Environment-Specific Configuration

### CI/CD Environment
```json
{
  "claudeLoop.session.skipPermissions": true,
  "claudeLoop.sleepPrevention.enabled": false,
  "claudeLoop.logging.enabled": true,
  "claudeLoop.logging.level": "info",
  "claudeLoop.history.autoSave": false
}
```

### Remote Development
```json
{
  "claudeLoop.session.healthCheckInterval": 60000,
  "claudeLoop.queue.maxMessageSize": 25000,
  "claudeLoop.queue.maxOutputSize": 50000,
  "claudeLoop.sleepPrevention.enabled": false
}
```

## Workspace-Specific Configuration

Add settings to your workspace `.vscode/settings.json`:

```json
{
  "claudeLoop.queue.maxSize": 500,
  "claudeLoop.session.skipPermissions": true,
  "claudeLoop.developmentMode": true
}
```

## Environment Variables

ClaudeLoop also supports environment variables for certain settings:

```bash
# Enable development mode
export CLAUDE_LOOP_DEV_MODE=true

# Set logging level
export CLAUDE_LOOP_LOG_LEVEL=debug

# Disable sleep prevention
export CLAUDE_LOOP_SLEEP_PREVENTION=false
```

## Configuration Validation

ClaudeLoop validates all configuration values:

### Common Validation Errors
- **Out of range values**: Numbers outside specified ranges
- **Invalid enum values**: Unsupported string options
- **Type mismatches**: Wrong data types (string instead of number)

### Validation Messages
Configuration errors appear in:
1. VS Code Problems panel
2. ClaudeLoop output channel
3. Extension host console (development mode)

## Performance Tuning

### For Large Queues
```json
{
  "claudeLoop.queue.maxSize": 5000,
  "claudeLoop.queue.autoMaintenance": true,
  "claudeLoop.session.healthCheckInterval": 60000
}
```

### For Memory Conservation
```json
{
  "claudeLoop.queue.maxMessageSize": 25000,
  "claudeLoop.queue.maxOutputSize": 50000,
  "claudeLoop.history.maxRuns": 10
}
```

### For Network-Constrained Environments
```json
{
  "claudeLoop.session.healthCheckInterval": 120000,
  "claudeLoop.queue.retentionHours": 6
}
```

## Security Considerations

### Trusted Environments Only
```json
{
  "claudeLoop.session.skipPermissions": true
}
```
⚠️ Only enable in trusted development environments

### Sensitive Data Handling
```json
{
  "claudeLoop.logging.enabled": false,
  "claudeLoop.history.autoSave": false
}
```
Disable logging and history for sensitive projects

## Troubleshooting Configuration

### Reset to Defaults
1. Open VS Code Settings
2. Search for "ClaudeLoop"
3. Click the gear icon next to each setting
4. Select "Reset Setting"

### Check Current Configuration
Enable development mode and check the ClaudeLoop output channel for current configuration values.

### Configuration Conflicts
Workspace settings override user settings. Check both:
- User settings: Global VS Code settings
- Workspace settings: `.vscode/settings.json`

## Advanced Configuration

For advanced use cases, see:
- [Advanced Configuration](Advanced-Configuration)
- [Environment Variables](Environment-Variables)
- [API Reference](API-Reference)

---

*Configuration guide last updated: July 2025*