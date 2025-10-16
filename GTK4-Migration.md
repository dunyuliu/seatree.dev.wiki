SEATREE has been migrated from GTK2 to GTK4. This page documents the migration process, changes made, and remaining issues.

## Migration Status

✅ **Completed**: All core functionality migrated to GTK4
✅ **Tested**: Linux (Ubuntu 22.04)
⚠️ **Known Issues**: macOS-specific rendering problems (see below)

## Major Changes

### 1. Core GUI (SEATREE.py)

**Action Callbacks**:
```python
# GTK3 (old)
def save_plot(self, widget):
    ...

# GTK4 (new)
def savePlot(self, action, param):
    ...
```

All menu actions now use GTK4 signature: `(self, action, param)`

**Dialog Patterns**:
```python
# GTK3 (old) - Blocking
response = dialog.run()
dialog.destroy()

# GTK4 (new) - Async
dialog.connect("response", self.on_response)
dialog.show()

def on_response(self, dialog, response):
    # Handle response
    dialog.destroy()
```

**Signal Handling**:
```python
# Graceful Ctrl+C handling
signal.signal(signal.SIGINT, signal_handler)
```

### 2. File Chooser Dialogs

**GTK3 to GTK4 Changes**:

```python
# GTK3 (old)
chooser = Gtk.FileChooserDialog(
    title="Save file",
    parent=parent_window,
    action=Gtk.FileChooserAction.SAVE,
    buttons=("Cancel", Gtk.ResponseType.CANCEL,
             "Save", Gtk.ResponseType.OK)
)
response = chooser.run()
if response == Gtk.ResponseType.OK:
    filename = chooser.get_filename()
chooser.destroy()

# GTK4 (new)
chooser = Gtk.FileChooserDialog(
    title="Save file",
    action=Gtk.FileChooserAction.SAVE
)
chooser.set_transient_for(parent_window)
chooser.add_button("Cancel", Gtk.ResponseType.CANCEL)
chooser.add_button("Save", Gtk.ResponseType.OK)
chooser.connect("response", self.on_response)
chooser.show()

def on_response(self, dialog, response):
    if response == Gtk.ResponseType.OK:
        file = dialog.get_file()
        filename = file.get_path()
    dialog.destroy()
```

**Key Changes**:
- No `parent` parameter in constructor
- Use `set_transient_for()` instead
- No `buttons` parameter
- Use `add_button()` method
- `get_filename()` → `get_file().get_path()`
- Async pattern with `connect("response", ...)`

### 3. Widget Changes

**Deprecated Methods Replaced**:

```python
# GTK3 → GTK4
set_border_width(10)  →  set_margin_start(10), set_margin_end(10), etc.
get_children()        →  get_first_child(), get_next_sibling()
add()                 →  append()
show_all()           →  show()
destroy()            →  (automatic or explicit widget removal)
```

**Widget Iteration**:
```python
# GTK3 (old)
for child in container.get_children():
    container.remove(child)

# GTK4 (new)
child = container.get_first_child()
while child:
    next_child = child.get_next_sibling()
    container.remove(child)
    child = next_child
```

### 4. Module-Specific Changes

#### ConMan Module

**Circular Import Fix** (`sleepSignalThread.py`):
```python
# Import inside method to avoid circular dependency
def run(self):
    from . import conmanGUI
    GLib.idle_add(self.gui.emit, conmanGUI.CHANGED_SIGNAL)
```

**Matplotlib Integration Fix**:
```python
# GTK3 (old) - Caused TypeError
ax._aspect = 'equal'
ax.apply_aspect()

# GTK4 (new) - Proper API
ax.set_aspect('equal')
```

**Command Tracking**:
```python
# Added command tracking for script view
self.commandString = ""

def gawk(self, ...):
    cmd = "gawk ..."
    self.commandString += cmd + "\n"
    os.system(cmd)

def getOutput(self):
    return self.commandString

def clearOutput(self):
    self.commandString = ""
```

#### HC Module (flowGUI.py)

**File Dialog Fixes**:
```python
# Removed invalid GTK4 parameters
chooser = Gtk.FileChooserDialog(
    title="Save Compute Files",
    action=Gtk.FileChooserAction.SAVE
)
chooser.set_transient_for(parent_window)
```

**Widget Sizing**:
```python
# GTK3: set_size_request(375, -1)
# GTK4: set_size_request(375, 0)
```

#### Syn2D Module (syn2dGUI.py)

**Widget Removal Fix**:
```python
# Save next sibling before removing
child = container.get_first_child()
while child:
    next_child = child.get_next_sibling()  # Save before removal
    container.remove(child)
    child = next_child
```

### 5. Menu Architecture

**Redesigned Toolbar**:
```python
# Create horizontal toolbar box (allows future button additions)
self.toolbarBox = Gtk.Box(orientation=Gtk.Orientation.HORIZONTAL, spacing=6)
self.toolbarBox.append(self.menubar)

# Menu button is left-aligned with fixed width
self.menubar.set_size_request(120, -1)
self.menubar.set_hexpand(False)

# Add separator line below toolbar
separator = Gtk.Separator(orientation=Gtk.Orientation.HORIZONTAL)
self.mainBox.append(separator)
```

## Testing Checklist

All major functionality has been tested on Linux:

- ✅ Module loading and switching
- ✅ Settings save/load
- ✅ Plot saving (PNG, PDF, SVG)
- ✅ Script viewing with command history
- ✅ ConMan: input preparation, calculation, animation
- ✅ ConMan: load/save result files
- ✅ HC: solution file dialogs
- ✅ All file chooser dialogs
- ✅ Graceful exit with Ctrl+C

## Known Issues

### macOS-Specific Issues

⚠️ **Tiny Image Rendering**: Images display at a few pixels on macOS

**Cause**: GTK4's macOS (Quartz) backend doesn't properly handle image scaling

**Symptoms**:
- Startup SEATREE logo is tiny
- HC plot results are tiny (few pixels)
- Larry/Larry3D plots are tiny
- Works fine on Linux

**Attempted Fixes**:
- `set_size_request()` → Ignored by macOS backend
- Pixbuf explicit scaling → Still tiny
- `set_pixel_size()` → No effect
- Environment variables (`GDK_SCALE`, `GDK_DPI_SCALE`) → No effect

**Workaround**: Platform-specific scale factor
```python
import platform
self.scaleFactor = 3.0 if platform.system() == 'Darwin' else 1.0
```

Status: Still investigating. This is a GTK4 macOS backend limitation.

⚠️ **Syn2D Freeze on macOS**: Switching from HC/ConMan to Syn2D freezes GUI

**Cause**: Syn2D incorrectly inherited from `Gtk.ApplicationWindow`

**Fix Applied**:
```python
# Before (wrong)
class Syn2D(Gtk.ApplicationWindow, Module):

# After (correct)
class Syn2D(Module):
```

Status: ApplicationWindow removed, but freeze persists. Likely related to matplotlib GTK4 integration on macOS.

### CSS Warnings

Harmless CSS warnings from system theme files:
```
Gtk-WARNING **: Theme parsing error: ...
```

These originate from system themes, not SEATREE code. They're suppressed:
```python
warnings.filterwarnings("ignore", category=Warning, module="gi.repository.Gtk")
os.environ['G_MESSAGES_DEBUG'] = ''
```

## Migration Best Practices

For other GTK3 → GTK4 migrations:

1. **Start with dialogs**: Most breaking changes are in dialog APIs
2. **Use async patterns**: Replace `run()` with `connect("response", ...)`
3. **Update widget iteration**: Use `get_first_child()` / `get_next_sibling()`
4. **Test file operations**: File chooser APIs changed significantly
5. **Check deprecated methods**: Many convenience methods removed
6. **Platform testing**: Test on both Linux and macOS
7. **Use environment variables**: Suppress debug output for cleaner UX

## Resources

- [GTK4 Migration Guide](https://docs.gtk.org/gtk4/migrating-3to4.html)
- [GTK4 API Reference](https://docs.gtk.org/gtk4/)
- [SEATREE GTK4 Commit Message](../COMMIT_MESSAGE.txt)