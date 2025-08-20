# RStudio Files Pane Auto-Update Implementation

## Overview

The RStudio Files pane automatically updates when filesystem changes occur through a sophisticated file monitoring system that bridges the C++ backend with the GWT/Java frontend. This document describes the complete implementation flow.

## Architecture Components

### Frontend (GWT/Java)

- **FilesPane.java** (`src/gwt/src/org/rstudio/studio/client/workbench/views/files/FilesPane.java`)
  - Main UI container for the Files pane
  - Manages the file path toolbar and files list widget
  - Handles the `updateDirectoryListing()` method for applying file changes

- **FilesList.java** (`src/gwt/src/org/rstudio/studio/client/workbench/views/files/ui/FilesList.java`)
  - Renders the actual file list using a data grid
  - Implements `updateWithAction()` to handle ADD, DELETE, and MODIFIED file changes
  - Manages file selection and sorting

- **Files.java** (`src/gwt/src/org/rstudio/studio/client/workbench/views/files/Files.java`)
  - Presenter/controller that coordinates file operations
  - Implements `FileChangeEvent.Handler` interface
  - Routes file change events to the view

- **FileChangeEvent.java** (`src/gwt/src/org/rstudio/studio/client/workbench/views/files/events/FileChangeEvent.java`)
  - Event class that carries file change information
  - Contains FileChange object with type (ADD/DELETE/MODIFIED) and file info

### Backend (C++)

- **FileMonitor.cpp** (`src/cpp/core/system/file_monitor/FileMonitor.cpp`)
  - Core file monitoring infrastructure
  - Platform-agnostic interface for file system monitoring
  - Manages registration/unregistration of monitors

- **SessionFilesListingMonitor.cpp** (`src/cpp/session/modules/SessionFilesListingMonitor.cpp`)
  - Session-specific file monitoring for the Files pane
  - Registers callbacks for file changes: `module_context::enqueFileChangedEvents()`
  - Handles filtering (hidden files, object files, etc.)

- **SessionModuleContext.cpp** (`src/cpp/session/SessionModuleContext.cpp`)
  - Contains `enqueFileChangedEvent()` and `enqueFileChangedEvents()` functions
  - Creates client events with type `kFileChanged` ("file_changed")
  - Adds VCS decoration information if auto-refresh is enabled

- **Platform-specific implementations**
  - Uses FSEvents on macOS
  - Uses inotify on Linux
  - Uses Windows file notification APIs on Windows

## Message Flow

### 1. Directory Monitoring Setup

When a user navigates to a directory in the Files pane:

1. Client sends `list_files` RPC request with parameters:
   - `path`: Directory path to list
   - `monitor`: true (to enable monitoring)
   - `includeHidden`: Whether to show hidden files

2. Backend (`SessionFiles.cpp`) processes the request:
   - Creates or resets `FilesListingMonitor` instance
   - Calls `FilesListingMonitor::start()` with the directory path

3. Monitor registration:
   - Registers file monitor with callbacks using `core::system::file_monitor::registerMonitor()`
   - Sets up callback: `cb.onFilesChanged = boost::bind(module_context::enqueFileChangedEvents, filePath, _1)`

### 2. File Change Detection

When filesystem changes occur:

1. Platform-specific file monitor detects changes (add/modify/delete)
2. Triggers the registered callback with a vector of `FileChangeEvent` objects
3. Callback invokes `module_context::enqueFileChangedEvents()`
4. For each change, creates a JSON object with:
   - `type`: Change type (1=ADD, 3=DELETE, 4=MODIFIED)
   - `file`: FileSystemItem with path, name, size, modified time, etc.
   - Optional VCS decoration information

### 3. Client Event Dispatch

The backend sends events to the frontend:

1. Creates `ClientEvent` with:
   - Type: `client_events::kFileChanged` (maps to "file_changed" string)
   - Data: JSON object with file change information

2. Event is enqueued using `module_context::enqueClientEvent()`

3. Sent to client via WebSocket or long-polling connection

### 4. UI Update

The frontend processes and displays the changes:

1. `ClientEventDispatcher.java` receives the "file_changed" event
2. Creates a `FileChangeEvent` from the JSON data
3. Dispatches event on the application event bus
4. `Files.java` handles the event in `onFileChange()` method
5. Calls `view_.updateDirectoryListing(event.getFileChange())`
6. `FilesPane.updateDirectoryListing()` forwards to `FilesList`
7. `FilesList.updateWithAction()` updates the display:
   - ADD: Inserts new file in sorted position
   - DELETE: Removes file from list
   - MODIFIED: Updates file metadata (size, modified time)

## Key Implementation Details

### Monitoring Lifecycle

- Monitoring starts when navigating to a directory with `monitor=true`
- Previous monitor is always stopped before starting a new one
- Monitoring stops when navigating away or closing the Files pane
- Project directories have separate persistent monitoring

### Filtering and Options

- Respects user preference for showing/hiding hidden files
- Filters object files based on user preferences (`hideObjectFiles`)
- Handles symlinks by traversing to actual file/directory

### Performance Considerations

- Only monitors the currently displayed directory (not recursive by default)
- Batches multiple file changes into single client event when possible
- Uses platform-native file monitoring APIs for efficiency
- Deduplicates events to avoid redundant updates

### VCS Integration

- If `vcsAutorefresh` preference is enabled, file changes trigger VCS status updates
- VCS decoration (git status indicators) is added to file change events
- Common parent path is calculated for batched changes to optimize VCS queries

## File Change Types

The system recognizes three types of file changes:

1. **ADD (1)**: New file or directory created
2. **DELETE (3)**: File or directory removed
3. **MODIFIED (4)**: File contents or metadata changed

Note: RENAME was previously type 2 but has been removed; renames are now handled as DELETE + ADD operations.

## Error Handling

- Monitor registration errors are logged but don't prevent file listing
- If monitoring fails, the Files pane continues to work without auto-updates
- Users can manually refresh by navigating away and back
- Monitoring automatically restarts after session suspend/resume