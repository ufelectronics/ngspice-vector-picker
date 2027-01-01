# ngspice Vector Picker

A browser-based helper for exploring vectors from a SPICE netlist and generating ngspice measurement and vector commands.

The ngspice Vector Picker is a small, standalone HTML tool. It helps you inspect the vectors that can be identified in a netlist, configure common operations, and collect the resulting ngspice commands for use in a `.control` block or an interactive ngspice session.

**The tool does not run ngspice simulations.** It analyses the netlist text and generates command snippets for you to use in ngspice.

## Use the tool

The hosted version is available at:

[https://ufelectronics.eu/ngspice-vector-picker/](https://ufelectronics.eu/ngspice-vector-picker/)

You can also download the HTML file from this repository and run it locally.

## Privacy and offline use

The tool runs entirely in your browser.

- No internet connection is required after the page has loaded.
- Netlists and generated commands are processed locally and are not uploaded or transmitted by the tool.
- No AI is used to process your data.
- No external service processes your netlists or generated commands.
- No ads.

## Current features

### Netlist input and analysis

- Import a local SPICE netlist file.
- Reload the selected file.
- Analyse the netlist directly in the browser.
- Browse identified vectors in separate groups:
  - Node voltages
  - Element and device currents
  - Transistor terminal currents

### Scalar measurements

Generate common `meas` commands:

- `MAX`
- `MIN`
- `AVG`
- `RMS`
- `PP`
- `INTEG`

Global From/To time boundaries can be defined and reused by newly created scalar measurements. Individual measurement boundaries can also be edited.

### Single-point measurements

Generate commands to retrieve:

- The first value in a vector.
- The last value in a vector.
- A value at a specified time using `FIND`.

The First and Last operations also generate `print` commands so the calculated values are displayed. The Last operation prints the calculated final sample index as well.

### Derived vectors

Generate common vector operations:

- Derivative
- Integral
- Absolute value
- Negation
- Multiplication by a factor
- Addition of an offset

### Generated command output

- Collect generated commands in one output panel.
- Use the panel in floating or docked mode.
- Move the floating panel by dragging its title bar.
- Copy generated commands to the clipboard.
- Save the generated commands to a timestamped text file.

Saved files use the naming pattern:

`ngspice-commands-YYYYMMDD-HHMMSS.txt`

The timestamp is based on the computer's local date and time.

## Screenshots

[View screenshots](screenshots/)

## Getting started

1. Download or clone this repository.
2. Open the HTML file in a modern web browser.
3. Paste a netlist into the netlist text area, or select **Import netlist** to load a local file.
4. Click **Analyze netlist**.
5. Expand a vector to see the available operations.
6. Configure an operation and click **Add**.
7. Review the generated commands in the output panel.
8. Copy or save the commands, then use them in ngspice.

No server, installation, build process, or external service is required. The tool runs locally in the browser.

## Example

For a node named `Buck_Out`, the First and Last operations generate commands similar to:

```spice
let v_buck_out_first = v("Buck_Out")[0]
print v_buck_out_first

let v_buck_out_last_idx = length(v("Buck_Out")) - 1
print v_buck_out_last_idx
let v_buck_out_last = v("Buck_Out")[v_buck_out_last_idx]
print v_buck_out_last
```

Scalar measurements can use the configured global time-boundary variables, for example:

```spice
let t_start = 10u
let t_end = 50u

meas tran v_buck_out_max MAX v("Buck_Out") FROM=$&t_start TO=$&t_end
```

Generated commands are snippets. Check that the selected vectors, analysis type, and time boundaries are appropriate for your simulation before running them.

## Development status and limitations

The ngspice Vector Picker is under active development and should be considered an early-stage tool.

- Only a subset of ngspice commands and vector operations is currently supported.
- Netlist analysis uses structural text parsing. It is not a complete SPICE or ngspice parser.
- The vectors identified by the tool are candidates based on the netlist structure; availability can depend on the actual simulation and ngspice context.
- The tool does not execute simulations or validate generated commands against a running ngspice instance.
- Some minor flaws and bugs may still be present.

Feedback, bug reports, and suggestions for useful additions are welcome.

## Issues and Feature Requests

Found a bug or have an idea for a new feature?

Please use [GitHub Issues](../../issues) to:

- Report bugs or unexpected behaviour.
- Suggest new features or improvements.
- Ask questions about the tool.

When reporting a bug, please include a description of the problem and, if possible, the steps needed to reproduce it.

## Contributing and feedback

If you find the tool useful, feedback and suggestions are appreciated. They can help guide future development and prioritise additional commands and features.

Please include details of the netlist structure and the operation you were trying to generate when reporting a problem. Avoid sharing confidential or proprietary circuit information.

## License

This project is licensed under the PolyForm Noncommercial License 1.0.0. See [LICENSE](LICENSE) for the full license terms.

The license permits noncommercial use, including personal study, research, experimentation, hobby projects, and qualifying educational and public research use. Commercial use is not granted by this license.
