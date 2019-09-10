#include <OneWire.h>
#include <ESP8266WiFi.h>          //https://github.com/esp8266/Arduino

//needed for library
#include <DNSServer.h>
#include <ESP8266WebServer.h>
#include <ESP8266mDNS.h>
#include <WiFiManager.h>         //https://github.com/tzapu/WiFiManager
#include <ESP8266HTTPClient.h>
#include <FS.h>   //Include File System Headers


// OneWire DS18S20, DS18B20, DS1822 Temperature Example
//
// http://www.pjrc.com/teensy/td_libs_OneWire.html
//
// The DallasTemperature library can do all this work for you!
// http://milesburton.com/Dallas_Temperature_Control_Library

OneWire  ds(2);  // on pin 10 (a 4.7K resistor is necessary)
const char* serverName = "http://www.darder.fr/TestCapteurs/post-esp-data.php";
String apiKeyValue = "tPmAT5Ab3j7F9";
ESP8266WebServer server(80);
const char* userFile = "/user.txt";
const char* pwdFile = "/pwd.txt";
const char* idTypeFile = "/type.txt";
const char* idRoomFile = "/room.txt";
const char* nameFile = "/name.txt";

unsigned long previousMillis=0;

void handleConnectForm(){  
  String user = getFSString("/user.txt");
  String pwd = getFSString("/pwd.txt");
  String labelEmail = getPostResult("http://www.darder.fr/TestCapteurs/getLabel.php", "lang=FR&label=email");
  String labelPwd = getPostResult("http://www.darder.fr/TestCapteurs/getLabel.php", "lang=FR&label=password");
  server.send(200, "text/html", "<html><body><form type='post' action='connectUSer'>"+labelEmail+" : <input type='text' name='email' value='"+user+"'><br>"+labelPwd+" : <input type='password' name='password' value='"+pwd+"'><br><input type='submit' value='enregistrer'></form></body></html>");
}

void handleConfigItem(){
  String idRoom =  getFSString("/room.txt");
  String idType =  getFSString("/type.txt");
  String user = getFSString("/user.txt");
  String pwd = getFSString("/pwd.txt");
  String nameSensor = getFSString("/name.txt");
  String myRoomsList = getPostResult("http://www.darder.fr/TestCapteurs/getRoomsList.php", "email="+user+"&pwd="+pwd+"&idRoom="+idRoom);
  String typeList = getPostResult("http://www.darder.fr/TestCapteurs/getTypeList.php", "idType="+idType);
  String labelMyRooms = getPostResult("http://www.darder.fr/TestCapteurs/getLabel.php", "lang=FR&label=myrooms");
  String labelType = getPostResult("http://www.darder.fr/TestCapteurs/getLabel.php", "lang=FR&label=type");
  String labelName = getPostResult("http://www.darder.fr/TestCapteurs/getLabel.php", "lang=FR&label=name");
  //id room actuel : "+idRoom+"<br>id Type actuel : "+idType+"<br>nom actuel : "+nameSensor+"<br>
  server.send(200, "text/html", "<html><body><form type='post' action='applyConfig'>"+labelMyRooms+myRoomsList+"<br>"+labelType+typeList+"<br>"+labelName+"<input type='text' name='name' value='"+nameSensor+"'><br><input type='submit' value ='ok'></form></body></html>");
}

void handleApplyConfig(){
  String idRoom = server.arg("idRoom"); 
  String idType = server.arg("idType"); 
  String nameSensor = server.arg("name"); 
  setFSString(idRoomFile, idRoom);
  setFSString(idTypeFile, idType);
  setFSString(nameFile, nameSensor);
  String s = "config done <a href='/config'> Go Back </a>";
  server.send(200, "text/html", s); //Send web page
}

void handleActionConnectUser() {
  String email = server.arg("email"); 
  String password = server.arg("password"); 
  
  setFSString(userFile, email);
  setFSString(pwdFile, password);
  String s = "<a href='/connect'> Go Back </a>";
  server.send(200, "text/html", s); //Send web page
}

void handleRoot() {
  //digitalWrite(led, 1);
  char temp[400];
  int sec = millis() / 1000;
  int min = sec / 60;
  int hr = min / 60;

  snprintf(temp, 400,

           "<html>\
  <head>\
    <meta http-equiv='refresh' content='5'/>\
    <title>ESP8266 Demo</title>\
    <style>\
      body { background-color: #cccccc; font-family: Arial, Helvetica, Sans-Serif; Color: #000088; }\
    </style>\
  </head>\
  <body>\
    <h1>Hello from ESP8266!</h1>\
    <p>Uptime: %02d:%02d:%02d</p>\
    <img src=\"/test.svg\" />\
  </body>\
</html>",

           hr, min % 60, sec % 60
          );
  server.send(200, "text/html", temp);
  //digitalWrite(led, 0);
}

void handleNotFound() {
  //digitalWrite(led, 1);
  String message = "File Not Found\n\n";
  message += "URI: ";
  message += server.uri();
  message += "\nMethod: ";
  message += (server.method() == HTTP_GET) ? "GET" : "POST";
  message += "\nArguments: ";
  message += server.args();
  message += "\n";
  for (uint8_t i = 0; i < server.args(); i++) {
    message += " " + server.argName(i) + ": " + server.arg(i) + "\n";
  }
  server.send(404, "text/plain", message);
  //digitalWrite(led, 0);
}

String getPostResult(String url, String postData){
      HTTPClient http;    //Declare object of class HTTPClient

      //Post Data
      //String postData = "email=gamer@darder.fr&pwd=a";
      
      http.begin(url);              //Specify request destination
      delay(1000); // See if this prevents the problm with connection refused and deep sleep
      http.addHeader("Content-Type", "application/x-www-form-urlencoded");    //Specify content-type header
      
      int httpCode = http.POST(postData);   //Send the request
      String payload = http.getString();    //Get the response payload
            
      http.end();  //Close connection
      return payload;
}

void setFSString(String fileName, String value){
  File f = SPIFFS.open(fileName, "w");
  
  if (!f) {
    Serial.println("file open failed");
  }
  else
  {
      //Write data to file
      //Serial.println("Writing Data to File");
      f.print(value);
      f.close();  //Close file
  }
}

String getFSString(const char* fileName){
  File f = SPIFFS.open(fileName, "r");
  String result;
  if (!f) {
    Serial.println("file open failed");
  }
  else
  {
      //Serial.println("Reading Data from File :");            
      while (f.available()){
        result += f.readString();
      }
      f.close();  //Close file
      //Serial.println("File Closed");
      return result;
  }  
}

void setup(void) {
  // put your setup code here, to run once:
    Serial.begin(115200);
    //Format File System
    if(SPIFFS.begin())
    {
      Serial.println("SPIFFS Initialize....ok");
    }
    else
    {
      Serial.println("SPIFFS Initialization...failed");
    }
    
    //WiFiManager
    //Local intialization. Once its business is done, there is no need to keep it around
    WiFiManager wifiManager;
    //reset saved settings
    //wifiManager.resetSettings();
    
    //set custom ip for portal
    //wifiManager.setAPStaticIPConfig(IPAddress(10,0,1,1), IPAddress(10,0,1,1), IPAddress(255,255,255,0));

    //fetches ssid and pass from eeprom and tries to connect
    //if it does not connect it starts an access point with the specified name
    //here  "AutoConnectAP"
    //and goes into a blocking loop awaiting configuration
    wifiManager.autoConnect("AutoConnectAP");
    //or use this for auto generated name ESP + ChipID
    //wifiManager.autoConnect();

    
    //if you get here you have connected to the WiFi
    Serial.println("connected to WIFI :)");
    server.on("/", handleRoot);
    server.on("/config", handleConfigItem);
    server.on("/connect", handleConnectForm);
    server.on("/connectUser", handleActionConnectUser);
    server.on("/applyConfig", handleApplyConfig);
    server.on("/inline", []() {
      server.send(200, "text/plain", "this works as well");
    });
    
    server.onNotFound(handleNotFound);
    
    server.begin();
    Serial.println("HTTP server started");
}

void loop(void) {
  server.handleClient();
  byte i;
  byte present = 0;
  byte type_s;
  byte data[12];
  byte addr[8];
  float celsius, fahrenheit;

  String user = getFSString(userFile);
  String pwd = getFSString(pwdFile);
  String idRoom = getFSString(idRoomFile);
  String idType = getFSString(idTypeFile);
  String sensorChipId = String(ESP.getChipId());
  String nameSensor = getFSString(nameFile);
    
  
  //Serial.println(postData);
  unsigned long currentMillis = millis();
  if ((unsigned long)(currentMillis - previousMillis) >= 50000)
  {
    if ( !ds.search(addr)) {
      ds.reset_search();
      delay(250);
      return;
    }
    if (OneWire::crc8(addr, 7) != addr[7]) {
        Serial.println("CRC is not valid!");
        return;
    }
   
    // the first ROM byte indicates which chip
    switch (addr[0]) {
      case 0x10:
        //Serial.println("  Chip = DS18S20");  // or old DS1820
        type_s = 1;
        break;
      case 0x28:
        //Serial.println("  Chip = DS18B20");
        type_s = 0;
        break;
      case 0x22:
        //Serial.println("  Chip = DS1822");
        type_s = 0;
        break;
      default:
        Serial.println("Device is not a DS18x20 family device.");
        return;
    } 
  
    ds.reset();
    ds.select(addr);
    ds.write(0x44, 1);        // start conversion, with parasite power on at the end
    
    delay(1000);     // maybe 750ms is enough, maybe not
    // we might do a ds.depower() here, but the reset will take care of it.
    
    present = ds.reset();
    ds.select(addr);    
    ds.write(0xBE);         // Read Scratchpad
  
    for ( i = 0; i < 9; i++) {           // we need 9 bytes
      data[i] = ds.read();
    }
    // Convert the data to actual temperature
    // because the result is a 16 bit signed integer, it should
    // be stored to an "int16_t" type, which is always 16 bits
    // even when compiled on a 32 bit processor.
    int16_t raw = (data[1] << 8) | data[0];
    if (type_s) {
      raw = raw << 3; // 9 bit resolution default
      if (data[7] == 0x10) {
        // "count remain" gives full 12 bit resolution
        raw = (raw & 0xFFF0) + 12 - data[6];
      }
    } else {
      byte cfg = (data[4] & 0x60);
      // at lower res, the low bits are undefined, so let's zero them
      if (cfg == 0x00) raw = raw & ~7;  // 9 bit resolution, 93.75 ms
      else if (cfg == 0x20) raw = raw & ~3; // 10 bit res, 187.5 ms
      else if (cfg == 0x40) raw = raw & ~1; // 11 bit res, 375 ms
      //// default is 12 bit resolution, 750 ms conversion time
    }
    celsius = (float)raw / 16.0;
    fahrenheit = celsius * 1.8 + 32.0;
    Serial.print("  Temperature = ");
    Serial.print(celsius);
    Serial.println(" Celsius");
    String postData = "email="+user+"&pwd="+pwd+"&idRoom="+idRoom+"&idType="+idType+"&sensorChipId="+sensorChipId+"&sensorName="+nameSensor+"&value="+String(celsius);
    getPostResult("http://www.darder.fr/TestCapteurs/dataFromESP.php", postData);
    previousMillis = currentMillis;  
  }
  //Serial.println(getPostResult("http://www.darder.fr/TestCapteurs/dataFromESP.php", postData));
  //delay(50000);
}