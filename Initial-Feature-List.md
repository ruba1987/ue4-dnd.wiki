* Load custom maps
    * Be able to parse grid lines on an image
    * Warn the player if there are no gridlines
* Build custom maps with the world assets we provide
    * Start with outdoor and castle
    * Outdoor goes on Hex tiles and indoor/towns/zoomed in goes on grid
* Character avatars
    * Custom and stock
    * I think we should keep these as 2D initially with the thought that we might make them 3D with some simple animations at some point.
* Be able to scale the world up/down
    * Implementation note: I don't think UE4 has built in world scaling but we can use interfaces to get the actors we want to scale. Might be able to use events with interfaces. Put the interface on everything that should scale and bind an event to all of them and then attach that to the UI for the player
* Pan around the map
* Save and load games
* Character Sheets
* Character Builder
* 	Later we can replace this and a few other things with the D&D beyond toolkit
* Controller support