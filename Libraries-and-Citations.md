## Libraries
### RH_ASK
RadioHead: RH_ASK was used to send a signal from the transmission arduino and to monitor and recieve the signal on the receiving arduino.

http://www.airspayce.com/mikem/arduino/RadioHead/classRH__ASK.html

Below is the code from https://randomnerdtutorials.com/rf-433mhz-transmitter-receiver-module-with-arduino/ for Receiver. This code was adapted for my program and is the basis of receiving and reading a message.

    #include <RH_ASK.h>
    #include <SPI.h> // Not actualy used but needed to compile
    
    RH_ASK driver;
    
    void setup()
    {
        Serial.begin(9600); // Debugging only
        if (!driver.init())
             Serial.println("init failed");
    }
    
    void loop()
    {
        uint8_t buf[12];
        uint8_t buflen = sizeof(buf);
        if (driver.recv(buf, &buflen)) // Non-blocking
        {
          int i;
          // Message with a good checksum received, dump it.
          Serial.print("Message: ");
          Serial.println((char*)buf);         
        }
    }



## Citations
### Timer
Logic for the timer was adapted from this example. Millis continues to count up and this shows how to use algebra to reset it when wanted.
https://learn.adafruit.com/multi-tasking-the-arduino-part-1/using-millis-for-timing

