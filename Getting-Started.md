## Getting Started

* Getting the sources:
```bash
git clone https://github.com/Samsung/WATT.git
cd WATT
```
* Download prerequisites

WATT will automatically download prerequisites when you run "launch".
```bash
./launch
```
These prerequisites are [Node](https://nodejs.org/en/download/), [MongoDB](https://www.mongodb.com/download-center?jmp=nav#community) and [Emscripten](http://kripken.github.io/emscripten-site/docs/getting_started/downloads.html).


* Start the server:

WATT will run some internal executable files,

for this, WATT needs set paths of executable files on System Environment Variable(PATH).

After System Environment Variable(PATH) settings done, execute "launch"

```bash
./launch
```
If you don't start the server with launch, WATT could not provide full functionality.

* Use WATT

Connect to the web server, the service is provided with port number 3000.

```bash
On browser, http://localhost:3000/
```