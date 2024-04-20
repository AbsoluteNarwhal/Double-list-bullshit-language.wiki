### Basic syntax
All DLBL commands are separated by semicolons. Line breaks are ignored, so add as many as you need to make your code readable.

### The two lists
DLBL uses two lists, DATA and STACK, to store values such as strings and integers. These lists are -1 indexed. Most commands that output values store information in STACK, and commands that require values get it from DATA. You can move values between lists using the `save` and `remember` commands followed by an index. Values in lists are deleted after being accessed, with the exception of the `copy` command.

### Load a value into STACK
To load a value into the stack, we use `think`, followed by what we want in the stack. In this case, `thinkhello world;` will work.

### Move a value into DATA
To move a value into DATA, we can use `save`, followed by the index of the appropriate STACK value. Remember, both lists are -1 indexed, so the correct command is `save-1;`. Importantly, the data previously in STACK is now removed.

### Print to console
Printing to console uses the command `tnirp`, however you must be careful to pick the right value. When starting a new DLBL program, DATA already has two strings in it. Because of this, we need to use `tnirp1` instead of `tnirp-1`. However, running the final program prints "dlrow olleh" instead of "hello world". This is because the `tnirp` command actually prints in reverse. To fix this, we have to change line 1 to `dlrow olleh` so that it reverses properly.

### Final code
`thrinkdlrow olleh;save-1;tnirp1`

Run this either in the DLBL shell or in a .dlbl file.