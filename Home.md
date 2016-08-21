##Welcome to the The-AndroidScope wiki!

![Splash Screen](https://github.com/noxiddd/The-AndroidScope/blob/master/main/splash.png)

This app essentially is a cheap oscilloscope alternative allowing the user to view and even save as a photo signal their chart.This page summarises how it works.

The [FelHr85](https://github.com/felHR85/UsbSerial) UsbSerial library is used to communicate with the UsbSerial device, which in this case is the arduino.

The port is handled in the [ConnectSerive](https://github.com/noxiddd/The-AndroidScope/blob/master/main/java/com/example/noxid/androidgraphingui/ConnectService.java) class which sends the data to [Splash](https://github.com/noxiddd/The-AndroidScope/blob/master/main/java/com/example/noxid/androidgraphingui/Splash.java) via a handler.

In Splash the data is concatenated in a string after 3 inputs of data and this is split by the space regex and the middle string derived is parsed as a float. The concatenation ensures accuracy of data sent however it reduces the speed to probably a third of what is would normally be.

To send data to both [MainActivity](https://github.com/noxiddd/The-AndroidScope/blob/master/main/java/com/example/noxid/androidgraphingui/MainActivity.java) and [TwoChannels](https://github.com/noxiddd/The-AndroidScope/blob/master/main/java/com/example/noxid/androidgraphingui/TwoChannels.java) the [EventBus](https://github.com/greenrobot/EventBus) library is used, it easily allows sending data between activities, fragments, services e.t.c.

Finally the data is recieved and plotted by the charts in both MainActivity and TwoChannels. 

![MainActiviy](https://github.com/noxiddd/The-AndroidScope/blob/master/main/device-2016-08-16-014458.png)




![TwoChannels](https://github.com/noxiddd/The-AndroidScope/blob/master/main/TwoChannels.png)


#<em>Important note</em>, Splash is really the 'Main' Activity of the APP

The charting Library used is [MpAndroidChart](https://github.com/PhilJay/MPAndroidChart), which comes with the ability to save the chart as a picture file in the gallery. This is exploited by added a timestamp on each picture, allowing multiple pictures without overwriting.


Author/s
-Jevaughn Dixon 



