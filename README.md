# Bússola

A compass that points to an address. Type where you're going, and an arrow points to it in a straight line, with the distance underneath.

Live: https://popisoso.github.io/bussola/

## How it works

The whole app is one HTML file with no build step, framework or server.

1. The address you type is sent once to [OpenStreetMap Nominatim](https://nominatim.org/), a free map made by volunteers, which returns its coordinates.
2. Your phone's location comes from its own GPS through the browser's Geolocation API.
3. The direction your phone faces comes from its compass through the browser's DeviceOrientation API.
4. The arrow's angle is the bearing from you to the destination, minus the direction the phone faces. The distance uses the haversine formula.

After the address lookup, the page sends nothing else. It has no account or analytics and stores nothing.

Open "How it works" in the app to see the live numbers it uses.

## Run it

Open `index.html` over https on a phone. Browsers only allow location and compass access on secure pages, and iPhones ask for compass permission when you tap Go. On a desktop, or when access is denied, the page shows an example route that you can turn by dragging the dial.
