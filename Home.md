Welcome to the oocsi-web wiki!

#OOCSI Websockets#

This repository includes a web distributable that wraps the OOCSI server and provides an additional Websocket adapter for clients connecting from HTML pages and applications and mobile clients using HTML-based apps.

#How to use#

First, include the JavaScript source (either as the [full library](https://github.com/iddi/oocsi-web/blob/master/public/js/oocsi-web.js) or as the [minified library](https://github.com/iddi/oocsi-web/blob/master/public/js/oocsi-web.min.js)) into the HTML page.

Then connect to an OOCSI server running a websockets adapter:

	OOCSI.connect("ws://_SERVER_ADDRESS_/");

You can send data to a channel or individual client (here: "John"): 

	// JSON data object with two items, position and color
	var data = {'position' : 90, 'color': 255};
    
	// send data object to client "John"
	OOCSI.send("John", data);

You can subscribe to a channel with a handler to handle messages:

	OOCSI.subscribe(“testchannel", function(msg) {
	// handle message on “test channel"
	var position = msg.data.position;
	var color = msg.data.color;
	});

