index.html

<!doctype html>
<html>
  <head>
    <title>Ardentcode_zad1_v1.0</title>
  </head>  
  <body>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/2.1.4/jquery.min.js"></script>
<script src="https://cdn.socket.io/socket.io-1.3.7.js"></script>
  <script>

	var socket = io();
	//var searchedNumber;
	var guess = 5;

	socket.on('newRandomInt', function(randomInt){
	document.write(randomInt);
	var searchedNumber = randomInt;
	});
	
	
	for (i = 1; i <= 10000; i++) {
	socket.emit('answer1', i);	
	}
	socket.on('answer2', function(data){	
	document.write(data)
	});
	
	
  </script>
  </body>
</html>

index.js

var express = require('express'),
    app = express(),
    server = require('http').createServer(app),
    io = require('socket.io').listen(server);
	
	
server.listen(3000);

app.get('/',function(req,res){
  res.sendFile(__dirname+'/index.html');
});


io.sockets.on('connection', function (socket) {
	
	console.log("Socket connected.");
	
	//Generate new random number when user connect the server
	var randomInt = Math.floor((Math.random() * 10000) + 1);
	//Display newly generated number
	
	socket.emit('newRandomInt', 'Number is: ' + randomInt);
	
	socket.on('answer1', function(guess) {
		if (guess>randomInt) {
			socket.emit('answer2',guess + ' is to small');
		} else if (guess<randomInt) {
			socket.emit('answer2', guess + ' is to big');
		}
		else {
			socket.emit('answer2', guess + ' YES, THIS THIS THE NUMBER, CONGRATS!');
			socket.disconnect(true);
		}
		console.log(guess);
	});
	
	socket.on('disconnect', function () {
	console.log('Socket disconnected');
	});

});