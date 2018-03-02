The server will set a DgitalPin pin depending on the request

 *    http://server_ip/DgitalPin/0 will set the DgitalPin low.
 *    http://server_ip/DgitalPin/1 will set the DgitalPin high.

The server_ip is the IP address of the ESP8266 module.

For instance, if the server ip is 192.168.1.119, we can send the request "192.168.1.119/D13/0" to turn off,
and 1 to turn on.

```c
#include <ESP8266WiFi.h>

const char* ssid = "SkyrockProjects2";
const char* password = "************";

WiFiServer server(80);
```
Make a connection with our wifi spot and establish an instance of the server.

```c
void setup() {
  Serial.begin(115200);
  delay(10);

  // prepare pin D13 as arduino digitalPin 14
  // for detail of pinout : https://github.com/skyrockprojects/IOTcLOUD_ghouse/wiki
  pinMode(14, OUTPUT);
  digitalWrite(14, 0);
  
  // Connect to WiFi network
  Serial.println();
  Serial.println();
  Serial.print("Connecting to ");
  Serial.println(ssid);
  
  WiFi.begin(ssid, password);
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  Serial.println("");
  Serial.println("WiFi connected");
  
  // Start the server
  server.begin();
  Serial.println("Server started");

  // Print the IP address
  Serial.println(WiFi.localIP());
}
```

We will get our ip address from WiFi.localIP().

```c

void loop() {
  // Check if a client has connected
  WiFiClient client = server.available();
  if (!client) {
    return;
  }
  
  // Wait until the client sends some data
  Serial.println("new client");
  while(!client.available()){
    delay(1);
  }
  
  // Read the first line of the request
  String req = client.readStringUntil('\r');
  Serial.println(req);
  client.flush();
  
  // Match the request
  int val;
  if (req.indexOf("/D13/0") != -1)
    val = 0;
  else if (req.indexOf("/D13/1") != -1)
    val = 1;
  else {
    Serial.println("invalid request");
    client.stop();
    return;
  }

  // Set D13 according to the request
  digitalWrite(14, val);
  
  client.flush();

  // Prepare the response
  String s = "HTTP/1.1 200 OK\r\nContent-Type: text/html\r\n\r\n<!DOCTYPE HTML>\r\n<html>\r\nD13 is now ";
  //ternary operator
  s += (val)?"high":"low";
  s += "</html>\n";

  // Send the response to the client
  client.print(s);
  delay(1);
  Serial.println("Client disonnected");

  // The client will actually be disconnected 
  // when the function returns and 'client' object is destroyed
}
```






