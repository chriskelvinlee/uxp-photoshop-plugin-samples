# Adobe UXP Plugin: User Action Logger to XML

## Overview
Create an Adobe UXP plugin that monitors and logs all user actions in Photoshop to an XML file. The plugin will capture user interactions, menu commands, tool usage, layer operations, and other Photoshop actions, then serialize them to a structured XML format.

## Project Structure

```
user-action-logger/
├── manifest.json          # Plugin manifest configuration
├── index.js               # Main plugin entry point
├── package.json           # Node.js dependencies (if needed)
├── src/
│   ├── ActionLogger.js   # Core logging functionality
│   ├── XMLFormatter.js   # XML serialization utilities
│   └── EventListener.js  # Photoshop event listeners
├── icons/
│   ├── plugin-icon.png   # Plugin icon (48x48, @1x and @2x)
│   ├── dark.png          # Dark theme icon (23x23, @1x and @2x)
│   └── light.png         # Light theme icon (23x23, @1x and @2x)
└── README.md             # Documentation
```

## Technical Approach

### 1. Plugin Type: Invisible Plugin with Optional Panel
- **Primary**: Invisible plugin that runs in the background
- **Optional**: Add a minimal panel for:
  - Start/Stop logging toggle
  - View log file location
  - Clear/reset log
  - Export log settings

### 2. Action Capture Strategy

#### Method A: BatchPlay Interception (Primary)
- Hook into `photoshop.action.batchPlay` calls
- Intercept actions before/after execution
- Capture action descriptors and parameters

#### Method B: Event Listeners (Secondary)
- Listen to document events (layer changes, selection changes, etc.)
- Monitor app-level events (document open/close, etc.)
- Track tool usage through state changes

#### Method C: History State Monitoring (Tertiary)
- Monitor history state changes
- Track undo/redo operations
- Capture document modification events

### 3. XML Structure

```xml
<?xml version="1.0" encoding="UTF-8"?>
<actionLog>
  <session id="session-uuid" startTime="2024-01-01T12:00:00Z" endTime="...">
    <metadata>
      <photoshopVersion>...</photoshopVersion>
      <pluginVersion>1.0.0</pluginVersion>
      <hostApp>PS</hostApp>
    </metadata>
    <actions>
      <action id="1" timestamp="2024-01-01T12:00:01.123Z" type="batchPlay">
        <command>make</command>
        <target>textLayer</target>
        <parameters>
          <textKey>Hello World</textKey>
          <bounds>
            <top>100</top>
            <left>100</left>
            <bottom>400</bottom>
            <right>500</right>
          </bounds>
        </parameters>
        <document>
          <id>...</id>
          <title>Document.psd</title>
        </document>
        <result>success</result>
      </action>
      <action id="2" timestamp="..." type="event">
        <eventType>documentOpened</eventType>
        <document>
          <title>New Document.psd</title>
        </document>
      </action>
      <!-- More actions... -->
    </actions>
  </session>
</actionLog>
```

## Implementation Phases

### Phase 1: Basic Plugin Setup
**Tasks:**
1. Create `manifest.json` with:
   - Plugin ID: `com.adobe.user-action-logger`
   - Manifest version 4
   - Host: Photoshop (minVersion: 23.0.0)
   - Entry point: Invisible plugin with optional panel
   - Required permissions/APIs

2. Create basic `index.js`:
   - Set up entrypoints using `require("uxp").entrypoints`
   - Initialize plugin lifecycle hooks
   - Create plugin.create() handler

3. Add plugin icons (can reuse from examples)

**Deliverable:** Plugin loads in Photoshop without errors

### Phase 2: Action Interception Core
**Tasks:**
1. Create `src/ActionLogger.js`:
   - Singleton logger class
   - Action queue/buffer for batching writes
   - Session management (start/stop logging)
   - Action ID generation and sequencing

2. Implement BatchPlay interception:
   - Wrap `photoshop.action.batchPlay` calls
   - Capture action descriptors
   - Extract command names, targets, parameters
   - Capture execution results (success/error)

3. Add document context tracking:
   - Track active document
   - Capture document metadata (title, ID, dimensions)
   - Handle document open/close events

**Deliverable:** Plugin captures and stores action data in memory

### Phase 3: XML Serialization
**Tasks:**
1. Create `src/XMLFormatter.js`:
   - XML builder utility
   - Action-to-XML conversion
   - Proper XML escaping
   - Schema validation helpers

2. Implement XML structure:
   - Session wrapper with metadata
   - Action elements with attributes
   - Nested parameter structures
   - Timestamp formatting (ISO 8601)

3. Handle special cases:
   - Circular references in objects
   - Large binary data (skip or reference)
   - Nested objects/arrays
   - Error handling for malformed data

**Deliverable:** Actions can be serialized to valid XML

### Phase 4: File I/O
**Tasks:**
1. Implement log file management:
   - Default log location (user's Documents folder)
   - Configurable log path
   - File naming convention (with timestamps)
   - Log rotation (max file size, daily files)

2. Implement write operations:
   - Buffered writes for performance
   - Append mode for continuous logging
   - Flush mechanism (periodic or on close)
   - Error handling for disk full/permissions

3. Add file utilities:
   - Create log directory if needed
   - Check available disk space
   - Handle file locking

**Deliverable:** Actions are written to XML file on disk

### Phase 5: Event Listeners
**Tasks:**
1. Create `src/EventListener.js`:
   - Document event listeners
   - App-level event listeners
   - Tool change detection

2. Implement event capture:
   - Document open/close/save
   - Layer create/delete/modify
   - Selection changes
   - Tool switches
   - History state changes

3. Convert events to action log entries:
   - Normalize event format
   - Add context (document, timestamp)
   - Merge with BatchPlay actions

**Deliverable:** Plugin captures both programmatic actions and UI events

### Phase 6: Optional Control Panel
**Tasks:**
1. Create panel UI (`index.html`):
   - Start/Stop logging toggle
   - Log file path display
   - Current session stats (action count, duration)
   - Export/clear buttons

2. Implement panel controller:
   - React or vanilla JS
   - State management
   - Real-time updates

3. Add settings:
   - Log file location picker
   - Log level filtering
   - Action type filters
   - Auto-start on plugin load

**Deliverable:** User can control logging through UI

### Phase 7: Error Handling & Performance
**Tasks:**
1. Error handling:
   - Try-catch around all interception points
   - Graceful degradation if logging fails
   - Error logging to console
   - User notifications for critical errors

2. Performance optimization:
   - Action batching (write in chunks)
   - Async file writes
   - Memory management (prevent leaks)
   - Throttling for high-frequency events

3. Testing:
   - Test with various action types
   - Test with large documents
   - Test error scenarios
   - Performance profiling

**Deliverable:** Plugin is stable and performant

## Key Technical Considerations

### Limitations & Challenges

1. **BatchPlay Interception Limitations:**
   - Cannot directly intercept all BatchPlay calls
   - May need to wrap/modify action execution
   - Some actions may not be captured

2. **Event Availability:**
   - Not all Photoshop events are exposed via UXP
   - May need to poll for some state changes
   - Some actions may be internal only

3. **Performance Impact:**
   - Logging every action could impact performance
   - Need efficient XML serialization
   - Buffered writes essential

4. **File System Access:**
   - UXP has limited file system access
   - User may need to grant permissions
   - Log location may be restricted

5. **Action Descriptor Complexity:**
   - Some actions have complex nested structures
   - Need robust serialization
   - May need to truncate very large data

### Alternative Approaches

**If direct BatchPlay interception is not possible:**
- Use a proxy/wrapper pattern
- Monitor history states
- Poll document state periodically
- Use Photoshop's action recording feature (if accessible)

**If event listeners are limited:**
- Focus on BatchPlay actions only
- Document state snapshots
- Tool usage inference

## Dependencies

- **UXP APIs:**
  - `uxp` (entrypoints, storage)
  - `photoshop` (app, action, core)
  - `photoshop.action.batchPlay`
  - `photoshop.core.executeAsModal`

- **External Libraries (if needed):**
  - XML builder (or native implementation)
  - UUID generator for session IDs

## Testing Strategy

1. **Unit Tests:**
   - XML formatting functions
   - Action data extraction
   - File I/O operations

2. **Integration Tests:**
   - End-to-end action capture
   - File writing and reading
   - Multiple action types

3. **Manual Testing:**
   - Various Photoshop operations
   - Long-running sessions
   - Error scenarios
   - Performance under load

## Future Enhancements

1. **Filtering & Configuration:**
   - Filter by action type
   - Filter by document
   - Log level settings

2. **Export Formats:**
   - JSON export
   - CSV export
   - Custom formats

3. **Analytics:**
   - Action frequency analysis
   - Usage patterns
   - Performance metrics

4. **UI Improvements:**
   - Real-time log viewer
   - Search/filter in panel
   - Action replay (read-only)

## References

- Adobe UXP Documentation
- Sample plugins in this repository:
  - `invisible-plugin-sample` - For invisible plugin structure
  - `direct-action-js-sample` - For action execution patterns
  - `layer-creation-js-sample` - For BatchPlay examples
  - `ui-react-starter` - For panel UI (if needed)

## Estimated Timeline

- Phase 1: 2-4 hours
- Phase 2: 8-12 hours
- Phase 3: 4-6 hours
- Phase 4: 4-6 hours
- Phase 5: 6-8 hours
- Phase 6: 6-8 hours (optional)
- Phase 7: 4-6 hours

**Total: 34-50 hours** (or 20-30 hours without optional panel)

## Next Steps

1. Review and approve this plan
2. Set up project structure
3. Begin Phase 1 implementation
4. Iterate based on testing and limitations discovered
