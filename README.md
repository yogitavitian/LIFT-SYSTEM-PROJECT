4-Floor Lift Control System with Fault Filtering

📌 Project Overview

The 4-Floor Lift Control System with Fault Filtering is a digital logic-based elevator control system designed and simulated using Logisim Evolution.

The project implements an elevator controller that operates across four floors (Ground Floor, Floor 1, Floor 2, and Floor 3). It uses combinational and sequential logic circuits to process floor requests, determine the direction of movement, update the current floor, and control the lift motor.

The primary objective is to design a reliable lift control mechanism that handles multiple floor requests, maintains the lift's movement direction, and prevents unnecessary motor activation through appropriate stop and fault-filtering logic.

The system demonstrates the practical application of digital electronics concepts, including logic gates, multiplexers, registers, comparators, flip-flops, and sequential circuit design.

---

🎯 Project Objectives

- Design a functional four-floor elevator control system using digital logic.
- Implement floor request generation for cabin and external floor calls.
- Determine the lift's movement direction using magnitude comparison.
- Maintain the current floor using sequential storage elements.
- Implement direction memory using a flip-flop.
- Control floor transitions using multiplexers and registers.
- Implement motor control logic for upward and downward movement.
- Introduce stop conditions to prevent unnecessary lift movement.
- Incorporate overload detection and safety-related control logic.
- Demonstrate the integration of combinational and sequential circuits in a practical application.

---

⚙️ Technologies and Tools Used

Component| Purpose
Logisim Evolution| Circuit design and simulation
Digital Logic Gates| Request processing and control logic
Magnitude Comparator| Comparing current and target floors
Multiplexer (MUX)| Selecting the next floor value
D Flip-Flop| Storing the lift's movement direction
Registers| Maintaining the current floor state
Splitters| Handling multi-bit floor values
OR Gates| Combining multiple floor requests
AND Gates| Implementing motor and safety conditions
XOR Gates| Comparing binary floor values
NOT Gates| Generating complementary control signals

---

🏢 System Architecture

The system consists of multiple interconnected logical blocks. Each block performs a specific operation required for controlling the elevator.

1. Floor Request Generation

The request generation section collects inputs from:

- Cabin floor selection buttons.
- External floor call buttons (UP and DOWN).
- Ground floor request inputs.

The individual floor requests are combined using OR gate logic to generate the corresponding request signals.

These signals are forwarded to the direction-control and motor-control sections.

2. Target Floor Generation

The target floor is determined based on the activated floor request.

The generated target floor is represented using binary values and supplied to the magnitude comparator.

This allows the controller to determine the relative position of the target floor with respect to the current floor.

3. Magnitude Comparator

The magnitude comparator compares two inputs:

- Current Floor: The present floor value obtained from the current floor register.
- Target Floor: The requested destination floor.

The comparator generates three outputs:

- A = B (Equal)
- A > B (Greater Than)
- A < B (Less Than)

These outputs help determine whether the lift needs to move upward, downward, or remain at the current floor.

4. Direction Control Logic

The direction-control section determines the required movement direction based on the comparator outputs and active floor requests.

The system generates separate signals for upward and downward movement.

A D Flip-Flop is used to retain the direction state, helping the controller maintain its movement direction during operation.

The direction-related logic also considers the active request signals to prevent conflicting movement commands.

5. Motor Control Logic

The motor-control section generates the final upward and downward motor signals.

The motor activation depends on several conditions, including:

- Direction comparison results.
- Active floor requests.
- Direction-control outputs.
- Stop conditions.
- Overload conditions.

AND, OR, and NOT gates are combined to implement the required control conditions.

The final motor signals determine whether the lift should move upward, move downward, or remain stationary.

6. Current Floor Register

The current floor is stored using a 2-bit register.

Since the system contains four floors, two bits are sufficient to represent the floor states.

Floor| Binary Representation
Ground Floor| 00
Floor 1| 01
Floor 2| 10
Floor 3| 11

The register maintains the current floor information and provides it to the comparator for subsequent comparisons.

7. Next Floor Selection Using MUX

A multiplexer is used to select the appropriate next floor value based on the lift's movement direction and control signals.

The selected next-floor value is supplied to the register so that the current floor can be updated during the simulation.

This allows the system to represent floor transitions in both upward and downward directions.

8. Stop and Safety Logic

The stop-control section consists of interconnected AND, OR, and NOT gates.

Its purpose is to prevent the lift from continuing to move when it should remain stationary.

The logic considers the relevant request, direction, and safety signals to determine whether motor activation should be permitted.

The system also incorporates an overload input, which is used as part of the motor-control and safety logic.

A stop indicator is provided to represent the stop condition.

---

🔄 Working Principle

The overall operation of the lift control system follows these steps:

1. The user activates a cabin floor button or an external floor call button.
2. The request generation circuit processes the activated inputs.
3. The target floor is generated based on the selected request.
4. The current floor value is obtained from the register.
5. The magnitude comparator compares the current floor and target floor.
6. The comparator outputs are used to determine the required movement direction.
7. Direction-control logic generates the appropriate control signals.
8. The motor-control circuit evaluates the active requests and safety conditions.
9. If the movement conditions are satisfied, the final motor signal is activated.
10. The MUX selects the appropriate next-floor value.
11. The register updates the current floor.
12. When the destination or a valid stop condition is reached, the motor is prevented from continuing unnecessarily.

---

🛡️ Fault Filtering and Safety Considerations

The project incorporates additional control logic to handle conditions where the lift should not move.

The fault-filtering and stop-control section considers:

- Overload input.
- Active floor requests.
- Direction-control conditions.
- Motor enable conditions.
- Stop-related logic.

These conditions are combined to restrict motor activation when the required movement conditions are not satisfied.

The objective is to make the elevator controller more controlled and prevent unintended movement during operation.

---

🧪 Simulation and Testing

The circuit is designed to be tested through different input combinations in Logisim Evolution.

Suggested test scenarios include:

Test Case| Expected Behaviour
Ground Floor to Floor 2| Upward movement
Floor 1 to Floor 3| Upward movement
Floor 3 to Floor 1| Downward movement
Floor 2 to Ground Floor| Downward movement
Request for the current floor| No unnecessary movement
Overload activated| Motor movement restricted by safety logic
No active request| Lift remains stationary
Request cancellation| Stop-control logic responds to the updated request state

---

⚠️ Known Limitations

- Simultaneous activation of multiple requests may not be handled correctly in every input combination.
- The request-handling logic has limitations when processing competing requests.
- The project is a digital logic simulation and does not interface with a physical elevator motor or hardware.
- The system is intended for academic demonstration and is not certified for real-world elevator operation.

---

🚀 Future Enhancements

Potential improvements to the system include:

- Implementing a more comprehensive multiple-request scheduling mechanism.
- Improving request prioritization based on the current movement direction.
- Handling simultaneous floor requests more effectively.
- Enhancing fault detection and safety interlocks.
- Adding a more detailed floor-position and movement indicator.
- Extending the design to support additional floors.
- Implementing more advanced elevator scheduling algorithms.

---

📂 Project Files

The repository contains the Logisim Evolution circuit file and supporting project documentation.

File| Description
"*.circ"| Main Logisim Evolution circuit design
"README.md"| Project overview, architecture, and documentation
"screenshots/"| Circuit design and simulation screenshots

---

👥 Project Information

Project Title: 4-Floor Lift Control System with Fault Filtering

Domain: Digital Logic Design

Tool: Logisim Evolution

Project Type: Academic / Digital Circuit Simulation

Team Members:

- [Team Member 1]
- [Team Member 2]
- [Team Member 3]

---

📜 License

This project is intended for academic and educational purposes.

No open-source license has been assigned to this repository. All rights remain with the respective project contributors unless otherwise stated.

---

💡 Acknowledgement

This project provided an opportunity to apply digital logic design concepts to a practical control-system problem. It helped demonstrate the integration of combinational logic, sequential circuits, registers, comparators, multiplexers, and control logic in designing an elevator system.