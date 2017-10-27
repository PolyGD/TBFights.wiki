# Overview
This mutiplayer game consists of an Unity client and a Scala server. They communicate by JSON over TCP. The server also has a database to save persitent state.
# Client
Visualizes the state, handles user input and hides the options that are unavailable.
- ScalaJS
- 
- https://electron.atom.io/ for packing to mobile (iOS/windows phone)
- Phone gap for android
- TODO Phone gap for all?
- Built for both web and mobile
- TODO Feedback submission/ crash reports/ cheats?
# Server
Constains most of the game logic.
- Scala on JVM
- Play framework with actors
- JSON will be encoded and decoded by Play JSON
- Uses a database to save the state. Reloads that state on restart.
- What kind of database to use? LevelDB
# Connection
- JSON messages
- Transmitted over Websockets
# Testing
- uTest ?
- exploratory testing. I.e. create tests WHEN you want check something (sanity tests).
- playtesting ?
 # Deployment
- VPS on Vultr
- Docker with dockercompose