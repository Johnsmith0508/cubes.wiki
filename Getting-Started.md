Getting Started
===============
the server requires:
`npm` & `node.js`
to be installed.

To begin: `npm install`
to install all required libraries.
Then `node main.js` to start the server. Now, just point your browser to `loacalhost:3000` to see your wonderful game.

Customization
-------------
In the file `config.js`, change the `defaultServer` variable to the appropriate location.
There are to be no trailing slashes, and the url must start with `//`

Also, you can change the `PORT` variable to the port that you want the server to listen on (default is 3000)

To configure storage of the player location after they leave, the mysql.* variables must be changed to match the credentials for the mysql server __TODO__: move to dedicated file