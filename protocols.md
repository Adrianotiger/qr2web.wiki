The app can start a scan when you click over a link.

The link is like a webpage link but with another scheme (detected as link in the browser). This is called app protocol.

Using this protocols, your mobile phone will open this app or search this app on the store if it is not installed:

| Protocol           | Scheme           | Description  
| ------------------ |:----------------:| ------------:
| **qr2web**         | qr2web://        | default protocol for this  app.
| **readbarcode**    | readbarcode://   | start this app to read a barcode.
| **mochabarcode**   | mochabarcode://  | used to emulate the [mochasoft](https://www.mochasoft.dk/) protocol
| **p2spro**         | p2spro://        | used to emulate the [pic2shop pro](http://www.pic2shop.com/) protocol

At the moment, the app is only able to insert the code in the integrated browser (-webpage). In future, the app should be able to open the webpage that opened the app forwarding the parsed QR code.

