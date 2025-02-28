This is the ruleset for the Kwitter specification. It outlines what goes where and what does what.

<code>src</code> files and directories structure:
- <code>index.html</code>: This file holds the startup page of a site.
- <code>kwitter.js</code>: This file holds the <code><a href="https://github.com/Project-LetsChat/LetsChat/wiki/addUser()/">addUser()</a></code> function and is primarily designed to be linked with the <code>index.html</code>
- <code>kwitter_room.html</code>: This file holds the homepage for LetsChat, which lists the list of rooms and can add/create a new room.
- <code>kwitter_room.js</code>: This file includes the required JS for the functionality of <code>kwitter_room.html</code> and is linked with <code>kwitter_room.html</code>.
- <code>kwitter_page.html</code>: This file holds the page of a LetsChat chatroom; it has the interface used to send messages and like them.
- <code>kwitter_page.js</code>: This file includes the required JS for the functionality of <code>kwitter_page.html</code> and is linked with <code>kwitter_page.html</code>.
- <code>style.css</code>: This is the universal theming file for LetsChat.
- <code>Kwitter.css</code>: This is the legacy theming file for the Kwitter ruleset.
- <code>game.css</code>: This is the theming file for the login page in LetsChat.
- <code>main.js</code>: This is the universal JS file for LetsChat (And subsequently the Kwitter ruleset).

Every file communicates with each other by them being linked with each other, most data gets processed & outputted by the getData() function and this data is sometimes collected by the getData() function itself or by other functions like <a href="https://www.github.com/Project-LetsChat/LetsChat/wiki/addUser()/">addUser()</a>, the data collected from these other functions is sometimes handled by the same function itself or handed off to the getData() function for processing and outputting.

The getData() function is included in the Kwitter source code for use by plugins/modules.

Download the Kwitter source code to build a LetsChat plugin:
```sh
git clone https://www.github.com/Project-LetsChat/Kwitter.git/
```
Alternatively, you can <a href="https://www.github.com/Project-LetsChat/Kwitter/archive/refs/heads/main.zip/">click this link</a> to download the source code.