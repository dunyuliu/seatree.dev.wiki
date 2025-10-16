## Getting Started

### Launching SEATREE

```bash
# From repository root
python3 run.seatree.py

# Or directly
./python3/seatree/gui/SEATREE.py
```

### Module Selection Dialog

When SEATREE starts, you'll see a dialog with available modules:

1. Select a module from dropdown menu
2. Click "OK" to load module
3. Click "Quit" to exit

## Main Window Layout

The SEATREE main window consists of:

```
┌─────────────────────────────────────────┐
│ Menu                                    │  ← Menu button (left-aligned)
├──────────────┬──────────────────────────┤
│              │                          │
│   Module     │      Plot Area           │  ← Module controls (left)
│   Controls   │      (GMT/matplotlib)    │  ← Visualization (right)
│              │                          │
│              │                          │
└──────────────┴──────────────────────────┘
```

## Menu Options

### File Menu
- **Load Module**: Switch to a different module
- **Save Settings**: Save current module settings to XML file
- **Load Settings**: Load previously saved settings
- **Quit**: Exit SEATREE

### Plot Menu
- **Save Plot**: Export current plot as PNG, PDF, or SVG

### Script Menu
- **View Script**: Show all executed commands (useful for learning GMT syntax)
- **Clear Script**: Clear command history

## Working with Plots

### Saving Plots

1. Click Menu → Save Plot
2. Choose file format (PNG, PDF, SVG, PS)
3. Enter filename
4. Click Save

### GMT Settings

For modules using GMT plotting (HC, Larry, Syn2D):

1. Expand "GMT Settings" panel (bottom of module controls)
2. Adjust:
   - Map projection
   - Color scale limits
   - Grid resolution
   - Coastline options
   - Plate boundaries
3. Changes apply to next plot

### Matplotlib Settings

For modules using matplotlib (ConMan):

- Plots update in real-time
- Use toggle buttons to show/hide elements
- Right-click on plot for zoom/pan (native matplotlib controls)

## Module-Specific Workflows

### ConMan Workflow

1. **Configure Model**:
   - Set grid size (nelz, e.g., 32)
   - Set Rayleigh number (e.g., 1e6)
   - Set aspect ratio (e.g., 1.0)
   - Choose heating mode

2. **Prepare Input**:
   - Click "Prepare Input" button
   - Wait for "Input prepared" message

3. **Run Calculation**:
   - Click "Start" button
   - Calculation runs in background
   - Progress updates in status area

4. **View Results**:
   - Click "Play" to animate timesteps
   - Click "Pause" to freeze animation
   - Toggle "Averages" to show temperature statistics
   - Use slider to jump to specific timestep

5. **Save Results**:
   - Click "Save" button to save result file
   - Click "Save Anim" to export animation

### HC-Flow Workflow

1. **Configure Model**:
   - Select density model
   - Choose density type (SH expansion)
   - Set density scaling factor
   - Select viscosity profile
   - Choose boundary conditions

2. **Compute Solution**:
   - Click "Compute Velocities" or "Compute Tractions"
   - Wait for computation to complete

3. **Visualize Results**:
   - Select plot type (Geoid, Velocities, Tractions)
   - Choose layer to plot
   - Adjust GMT settings if needed
   - Click plot button

4. **Save Results**:
   - Menu → Save Plot
   - Choose format and filename

### Syn2D Workflow

1. **Create Model**:
   - Choose model type (Checkerboard or Image)
   - Set grid parameters
   - Click "Make Model"
   - View model in plot area

2. **Generate Data**:
   - Set number of rays
   - Choose noise level
   - Select station distribution mode
   - Click "Make Data"

3. **Visualize Acquisition**:
   - Click "Plot Data"
   - Toggle sources/receivers/paths
   - Verify ray coverage

4. **Run Inversion**:
   - Set damping parameter
   - Click "Invert"
   - View inversion result

5. **Compare Results**:
   - Click "Plot Difference"
   - Analyze resolution
   - Adjust damping if needed

## Settings Management

### Saving Module Settings

1. Configure all modules you want to save
2. Menu → Save Settings
3. Enter filename (e.g., `my_project.xml`)
4. Settings are saved to current directory

### Loading Module Settings

1. Menu → Load Settings
2. Select XML file
3. All saved module settings are restored

Settings include:
- Module parameters
- File paths
- Plotting preferences
- Computation options

## Command History (Script View)

SEATREE tracks all executed commands. This is useful for:

- **Learning**: See exact GMT or shell commands used
- **Debugging**: Verify what commands were run
- **Reproducibility**: Copy commands to bash script
- **Teaching**: Show students the underlying tools

To view command history:
1. Menu → View Script
2. Scroll through executed commands
3. Click "Save" to export as text file

## Tips and Tricks

### Performance

- **Grid resolution**: Start with coarse grids, refine after testing
- **GMT caching**: GMT caches coastlines and boundaries for faster plotting
- **ConMan speed**: Lower Rayleigh number = faster convergence

### Visualization

- **Color scales**: Adjust in GMT Settings for better contrast
- **Projections**: Try different map projections (Hammer, Mollweide, etc.)
- **Export quality**: Use PostScript (.ps) for publication-quality figures

### Workflow

- **Save settings frequently**: Preserve working configurations
- **Use View Script**: Learn the underlying commands
- **Test with small models**: Verify setup before large computations

## Keyboard Shortcuts

- **Ctrl+C** in terminal: Graceful exit with cleanup
- Arrow keys in module selection dialog: Navigate modules
- Enter in module selection: Confirm selection
