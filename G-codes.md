The G-codes currently supported by AVR-program:
* F (Feedrate), changes movement speed of linear interpolations
* G0 (Rapid positioning)
* G1 (Linear interpolation)
* G4 (Dwell), Holds the position for a set time. Send P-code first to set time in milliseconds.
* G10 (Write to WCS), changes the current set of work coordinates. Will reset LCS
* G17 (Select XY plane)
* G18 (Select ZX plane)
* G19 (Select YZ plane)
* G20 (Set unit inch)
* G21 (Set unit millimeter)
* G28 (Home)
* G45 (Axis +1) Increments an axis selected by (G17-G19)
* G46 (Axis -1) 
* G47 (Axis +2) 
* G48 (Axis -2) 
* G50 (Position register), Set offset relative to machine zero
* G52 (LCS) Local coordinate system, Set offset relative to current WCS
* G54-G59 (Select WCS) select work coordinate system, set of offsets relative to machine zero. Will reset LCS
* G90 (Absolute coordinates)
* G91 (Relative coordinates), coordinates relative to last coordinate
* M0 (Compulsory stop), sets the printer in a halted state
* M1 (Optional stop), same as M0 but can be disabled in config.h
* M2 (End of program), Returns printer to its idle state
* M3-M4 (Spindle on), turns on the dispenser
* M5 (Spindle off), turns off the dispenser
* M30 (End of program, return to top), same as M2
* N (Line number)
* P (Parameter)
* S (Spindle speed), sets the dispense-rate of paste
* X (Position X)
* Y (Position Y)
* Z (Position Z)

G-codes that may be implemented later:
* G2 (Arc clockwise)
* G3 (Arc counter-clockwise)
* I (Arc center X)
* J (Arc center Y)
* K (Arc center Z)
* O (Program name)
* R (Arc radius)

Real-time codes (performed immediately):
* @ (Reset), performs a soft-reset
* ? (Status), AVR will print some info about its current state
* | (Cycle start), continues printing when printer has been halted
* Tab (Pause), temporarily halts print
* Ctrl+Backspace (Skip), skips processing of current line
* Ctrl+X (Abort), stops printing and return to idle state

Some quirks of the program:
* Spaces are optional
* Printing starts when '%' is detected
* A block or command will be executed when \r or \n is received
* Most parameters are modal, and will be retained until changed
* Dwell (G4) uses P-code to decide dwell-length in milliseconds, P-code must be sent first
* Changing offset is a non-modal command, should write all axes (X,Y,Z) to overwrite previous modal values. Any other info sent in the same block will be lost