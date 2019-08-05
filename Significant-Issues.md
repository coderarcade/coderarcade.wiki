This is where we may or may not document our significant issues!

* Stuck on EC2 hosting for three days.
     * Consulted my peers and many tutorials.
* Web sockets only worked locally.
     * I was passing localhost through `socket = io(localhost:3000)`
     * Fixed by emptying the parameters `socket = io()`
* Broke snake twice.
     * State was being passed around like the neighborhood ragdoll, eventually hardcoded the size of the tiles direct.
* Port configuration was off.
     * process.env.PORT for production.
* Violating CORS policy for something not being HTTPS.
     * Still working on this one.
* Hosting...
     * Could not log in. Connected to MongoDB Atlas, tried running mongo through ec2 cli, tried operating several connections (even though successful, there was no logging in on the hosted site). Got stuck in vim for an hour. Registered a domain in the meantime. Eventually followed a tutorial for heroku, finally hosted with working login at 2AM on graduation day.
