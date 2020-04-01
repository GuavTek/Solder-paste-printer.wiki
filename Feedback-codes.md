The atmega controller on the printer mostly sends single-characters to the PC. 

### The codes:
! - The printer is in error mode and printing has halted

a - The receiving buffer is no longer full

f - The receiving buffer is full

k - The printer has entered the main printing loop

o - The controller has booted

A - Buffer is available, followed by which buffer

B - New block detected (Only in verbose mode)

C - Missing Callback function

D - Dwell finished, only when verbose is enabled

E - The arm hit the edge unexpectedly, followed by the axis (X/Y/Z)

F - A buffer is full, followed by which buffer
* B - Block buffer
* T - RTC timer

H - It received a short word (Two consecutive letters), followed by the first letter

N - The code that was sent was not recognized (or implemented), followed by the code

O - Buffer overflow, followed by buffer
* R - Receive buffer
* W - The word buffer of the parser

S - Program stop detected

### Status report
When the real-time command '?' is received the controller will send a report as follows: 
#abcXXXX

Where 'a' is printer status:
* l - idle
* m - printing

'b' is error status:
* y - yes error
* n - no error

'c' is the current task:
* l - Rapid positioning
* m - Linear interpolation
* n - Arc clockwise
* o - Arc counter-clockwise
* p - Dwell
* q - Home
* r - Stop

And XXXX is the current line number (N-code of the block)