Here I will explain the basics of VCC by explaining how to apply a strength value to indiviual or multiple colour channels in the Strength tab, these methods carry over to both the Colour and Gradient tabs with some varience in the buttons used to apply values, the rest of the documentation covers those controls.

Once you've downloaded and installed the add-on, select a single or multiple meshes in the standard Modelling 3D-View in Object Mode.


Though before applying any values, to see them you need to view them. You can simply view vertex colours by setting your viewport shading to Solid and enabling vertex colours but this will restrict the features of VCC, firstly Solid shading only allows you to see the RGB channels and not the Alpha channel, secondly you would not be able to use the gradient feature of VCC and finally the VCC Channel Viewer material is not affected by light so each colour should be easier to see accurately. To use the VCC Channel Viewer material open the VCC Panel via the key binding (alt - c) or find it in your N-Panel, then at the bottom of the panel there should be a button called "Import Channel Viewer", click that, then apply the material to the mesh/s you wish to work with and set your viewport shading to Material Preview mode.


Enter whichever of the 3 Edit Modes you require, Vertex Select, Edge Select or Face Select (Applying a value when in face select will create a hard edge effect on the border of your selection).


Then in the 3D-View select the components of each mesh you wish to apply values to.


Now open the VCC Panel either using the key binding (default alt + c) or find the panel in your N-Panel.


Select the Strength tab.


Set a Strength value from 0 - 1, by default when a vertex colour layer is first created it is entirely white (R = 1, G = 1, B = 1, A = 1) so setting Strength to 0 would be the most obvious application. I usually apply a Strength value of 0 to R, G, B and A before anything else to create a blank black starting colour.


Select which channels to apply the value to by toggling the RGBA icons on or off, if they are highlighted blue then they are toggled on.


Now click the brush icon, this will apply your chosen Strength value to your chosen vertex colour channels.


The other simple function on this tab is the dropper button to the left of the Strength value, this button copies the average stength value of the channel you select, the average is calculated from all of the components you have selected, so for precision you would only select a single component.


The Colour tab is practically the same as the Strength tab, but the Gradient tab is quite different, you can either experiment on your own or look at the VCC Panel Layout page of this documentation to understand it further, though the basic idea of selecting the vertex, edges or faces before applying values remains the same.