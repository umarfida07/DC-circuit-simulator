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

**Notes:** The undo and Redo buttons work, Ctrl+Z works and clicking a switch opens and closes it; wires stretch when I drag a component


## Prompt 5
**Prompt:** Add a button to be able to save a circuit and another button to be able to load that circuit; also add reload and delete buttons.

**Worked?** Yes

**Notes:** There is an option to load a circuit which I had saved, so it works all good.

## Prompt 6
**Prompt:** Add live current movement; make dots move along the wires to show movement of current in a direction and show live V/I labels.

**Worked?** Yes

**Notes:** After Run, dots move along every wire and part in the direction of the current. The dots move faster in the branches that carry more current.

## Prompt 7
**Prompt:** Add a switch to the simulator that I can open and close. In a circuit of 12 V, 1 kΩ, switch, 1 kΩ in series, closed should show 6 mA and open should show 0 mA. Clicking the switch while the circuit is running should update the results immediately.

**Worked?** Yes

**Notes:** Closed gives 6 mA. I fixed a problem here: an open switch used to give an error, and now it gives 0 mA with the full 12 V across the switch.



