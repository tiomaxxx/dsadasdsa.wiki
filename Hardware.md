# Beschreibung
Die zwei LED-Streifen (Beispiel: SK6812) werden mit dem Microcontroller verbunden. Dafür werden jeweils drei Kabel benötigt, die an den LED-Streifen gelötet werden und zu den PINs 5V, GND, und einen beliebigen Daten-PIN des Microcontrollers verbunden werden. Wichtig hierbei ist zu beachten, dass beide Streifen mit dem gleichen Daten-PIN verbunden sein müssen. Der Ultraschall-Sensor (HC-SR04) wird ebenfalls mit dem Microcontroller verbunden. Hier werden vier Kabel benötigt, wobei zwei weitere Daten-PINs gewählt werden müssen, einen als Trigger-PIN und einen als Echo-PIN. Die anderen beiden gehen zum 5V-PIN und zum GND-PIN

# Schaltplan
Der folgende Plan wurde mit einem Arduino UNO erstellt, allerdings ist die Verschaltung vom Prinzip gleich.
![image](https://user-images.githubusercontent.com/109601726/179866930-b80aa20a-6ed1-45e2-9f84-9d98b301184a.png)

Fertig sieht es wie folgt aus;
![image](https://user-images.githubusercontent.com/109601726/179881336-6e176fa8-9028-42f7-8e49-88f5209c5813.png)
 

# Liste der Komponenten:
1. Microcontroller (Wemos D1 mini)
2. 2x LED-Streifen je 15 LEDs (SK6812)
3. Ultraschall-Sensor (HC-SR04)
4. Platine
5. Kabel