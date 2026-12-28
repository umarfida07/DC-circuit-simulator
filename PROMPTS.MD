# Prompt Log

## Prompt 1
**Prompt:** Build a single-page web app in plain HTML, CSS and JavaScript. Show a grid where I can place a DC voltage source, resistors, a ground and wires, connect them, and set their values. Add a Run button that solves the circuit with nodal analysis and prints every node voltage and branch current. Start with the simplest version that works for one source and two resistors in series, and explain the code structure before writing it.

**Worked?** Yes 

**Notes:** I tested 12 V with two 1 kΩ resistors in series. Result matched my hand calculation: 6 mA, N2 = 6 V. The only problem was that I could not move or rotate a part once I had placed it on the simulator.

## Prompt 2
**Prompt:** In the simulator once I place a part, I am unable to move or rotate it can you fix that?

**Worked?*Yes

**Notes:** Dragging moved the parts and a button R rotated them, attached wires did not follow so I had to redraw them

## Prompt 3
**Prompt:** Can you make the simulator to include more details about the circuit like the thevian output, and generally more details about the circuit's output?

**Worked?*Yes

**Notes:** I now get more output details when i run the code.

## Prompt 4
**Prompt:** Add an undo and redo button to the simulator, so I can go back if I misclick something. Also add a switch I can open and close and make wires follow a part when they are moved

**Worked?** Yes

**Notes:** The undo and Redo buttons work, Ctrl+Z works and clicking a switch opens and closes it, wires stretch when I drag a component


## Prompt 5
**Prompt:** Add a button to be able to save a circuit and another button to be able to load that circuit, also add reload, and delete buttons.

**Worked?** Yes

**Notes:** There is an option to load a circuit which i had saved, so it works all good.
