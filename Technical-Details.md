# Overview
This mutiplayer game consists of an Unity client and a Scala server. They communicate by JSON over TCP. The server also has a database to save persitent state.
# Client
Visualizes the state, handles user input and hides the options that are unavailable.
- Unity
- TODO what language to use? C#?
- TODO alternative:  https://electron.atom.io/ + ScalaJS ?
- Built for both web and mobile
- TODO does Unity have something built in for JSON over TCP?
# Server
Constains most of the game logic.
- Scala on JVM
- TODO what framework/ networking library to use? Akka actors?
- JSON will be encoded and decoded by Play JSON
- Uses a database to save the state. Reloads that state on restart.
- TODO what kind of database to use? SQL or noSQL? H2/mySQL/SQLite/LevelDB/Cassandra etc. ?
# Connection
- JSON messages
- Transmitted over TCP sockets
# Testing
- TODO ?
# Deployment
- TODO VPS on Vultr?