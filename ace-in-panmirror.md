# How RStudio Incorporates the Visual Editor (Panmirror) and Creates Ace Editors for Code Chunks

## Overview

RStudio's Visual Editor (panmirror) is a sophisticated Markdown/R Markdown/Quarto visual editing system built on ProseMirror. When editing documents with code chunks in visual mode, RStudio creates individual Ace editor instances for each code chunk. This document explains how this integration works.

## Architecture

The Visual Editor consists of several key components:

1. **Panmirror JavaScript/TypeScript Library** - The core visual editor implementation (found in the quarto repository)
2. **RStudio GWT/Java Integration Layer** - Bridges between RStudio's Java/GWT codebase and the JavaScript panmirror library
3. **Ace Editor Instances** - Individual code editors created for each code chunk

## Integration Flow

### 1. Loading the Panmirror Library

The panmirror JavaScript library is loaded via the `Panmirror` class:

**File:** `src/gwt/src/org/rstudio/studio/client/panmirror/Panmirror.java`
```java
@JsOverlay
private static final ExternalJavaScriptLoader panmirrorLoader_ =
  new ExternalJavaScriptLoader("js/panmirror/panmirror.js");
```

The compiled JavaScript is located at `src/gwt/www/js/panmirror/panmirror.js`.

### 2. Creating the Panmirror Widget

When a document is opened in visual mode, RStudio creates a `PanmirrorWidget`:

**File:** `src/gwt/src/org/rstudio/studio/client/panmirror/PanmirrorWidget.java:127`
```java
Panmirror.load(() -> {
   // get format
   PanmirrorFormat format = formatSource.getFormat(new PanmirrorUITools().format);
   
   // create the editor
   new PromiseWithProgress<>(
      PanmirrorEditor.create(editorParent_.getElement(), context, format, options),
      ...
   );
});
```

### 3. Providing the Chunks Interface

RStudio provides a chunks interface to panmirror through the `PanmirrorContext`:

**File:** `src/gwt/src/org/rstudio/studio/client/workbench/views/source/editors/text/visualmode/VisualModePanmirrorContext.java:103-108`
```java
public PanmirrorContext createContext(PanmirrorUIDisplay.ShowContextMenu showContextMenu)
{
   return new PanmirrorContext(
      uiContext(),
      uiDisplay(showContextMenu),
      chunks_.uiChunks(),  // <-- The chunks interface
      spelling_.uiSpelling()
   );
}
```

### 4. The Chunks Implementation

The chunks interface is implemented in `VisualModeChunks`:

**File:** `src/gwt/src/org/rstudio/studio/client/workbench/views/source/editors/text/visualmode/VisualModeChunks.java:76-109`
```java
public PanmirrorUIChunks uiChunks()
{
   PanmirrorUIChunks chunks = new PanmirrorUIChunks();
   chunks.createChunkEditor = (type, ele, index, classes, callbacks) ->
   {
      // only know how to create ace instances right now
      if (!type.equals("ace"))
      {
         Debug.logToConsole("Unknown chunk editor type: " + type);
         return null;
      }

      // Create the visual mode chunk with an embedded Ace editor
      VisualModeChunk chunk = new VisualModeChunk(
            ele, index, expanded, classes, callbacks, sentinel_, target_, events_, fileTypes_, sync_);

      chunks_.add(chunk);
      return chunk.getEditor();
   };
   ...
}
```

### 5. Creating Individual Ace Editors

When a code chunk needs to be rendered, `VisualModeChunk` creates an Ace editor instance:

**File:** `src/gwt/src/org/rstudio/studio/client/workbench/views/source/editors/text/visualmode/VisualModeChunk.java:174-177`
```java
// Create a new AceEditor instance and allow access to the underlying
// native JavaScript object it represents (AceEditorNative)
editor_ = new AceEditor();
editor_.setEditorBehavior(EditorBehavior.AceBehaviorEmbedded);
final AceEditorNative chunkEditor = editor_.getWidget().getEditor();
chunk.editor = Js.uncheckedCast(chunkEditor);
```

### 6. Panmirror Requesting Ace Editors

On the panmirror side, when it encounters a code chunk node, it creates an `AceNodeView`:

**File:** `quarto/packages/editor/src/optional/ace/ace.ts:484-489`
```typescript
// call host factory to instantiate editor
this.chunk = this.chunks.createChunkEditor('ace', this.dom, this.node.attrs.md_index, this.node.attrs.classes, {
  getPos: () => this.getPos(),
  scrollIntoView: ele => this.scrollIntoView(ele),
  scrollCursorIntoView: () => this.scrollCursorIntoView(),
  getTextContent: () => this.node.textContent
});
```

## Key Components

### RStudio Side (Java/GWT)
- **PanmirrorWidget.java** - Main widget that hosts the visual editor
- **PanmirrorEditor.java** - JavaScript interface to the panmirror editor
- **VisualModePanmirrorContext.java** - Creates the context passed to panmirror
- **VisualModeChunks.java** - Manages the collection of code chunks
- **VisualModeChunk.java** - Represents an individual code chunk with its Ace editor
- **PanmirrorUIChunks.java** - Interface definition for chunk operations

### Panmirror Side (TypeScript/JavaScript)
- **ace.ts** - Contains the AceNodeView class that represents code chunks in ProseMirror
- **rmd_chunk.ts** - Defines the R Markdown chunk node type
- **ui-types.ts** - TypeScript interface definitions including ChunkEditor

## Communication Flow

1. When the visual editor (panmirror) needs to render a code chunk, it calls `chunks.createChunkEditor()`
2. This call crosses the JavaScript/Java boundary and is handled by `VisualModeChunks.uiChunks()`
3. RStudio creates a new `VisualModeChunk` with an embedded `AceEditor` instance
4. The `AceEditor` instance is wrapped in a `PanmirrorUIChunkEditor` object and returned to panmirror
5. Panmirror stores this reference and uses it to interact with the Ace editor (set content, handle events, etc.)

## Summary

The Visual Editor integration demonstrates a sophisticated architecture where:
- The panmirror JavaScript library handles the overall visual editing experience using ProseMirror
- RStudio provides UI services to panmirror through Java/GWT interfaces
- Each code chunk gets its own Ace editor instance, created on-demand by RStudio
- The two systems communicate through a well-defined interface (`PanmirrorUIChunks`)

This architecture allows the visual editor to leverage RStudio's existing Ace editor infrastructure for code editing while maintaining the rich WYSIWYG experience for the prose portions of documents.