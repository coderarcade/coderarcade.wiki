This is where we may or may not document our significant issues!

* Stuck on EC2 hosting for three days.
     * Consulted my peers and many tutorials.
* Web sockets only worked locally.
     * I was passing localhost through `socket = io(localhost:3000)`
     * Fixed by emptying the parameters `socket = io()`