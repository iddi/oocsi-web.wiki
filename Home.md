Welcome to the oocsi-web wiki!

#OOCSI Websockets#

This repository includes a web distributable that wraps the OOCSI server and provides an additional Websocket adapter for clients connecting from HTML pages and applications and mobile clients using HTML-based apps.

#How to use#

1. Include the JavaScript source (either full or minified):
[source code library](https://github.com/iddi/oocsi-web/blob/master/public/js/oocsi-web.js)
[minified library](https://github.com/iddi/oocsi-web/blob/master/public/js/oocsi-web.min.js)

2. Connect to an OOCSI server running a websockets adapter:

	OOCSI.connect("ws://_SERVER_ADDRESS_/");

3. Subscribe to a channel with a handler to handle messages:

	OOCSI.subscribe(“testchannel", function(msg) {
	// handle message on “test channel"
	var data = msg.data;
	});

4. Send data to a channel or individual client (here: "John"): 

	// JSON data object with two items, position and color
	var data = {'position' : 90, 'color': 255};
    
	// send data object to client "John"
	OOCSI.send("John", data);
