# How the portal visuals work.

The portal cameras are likely the most complex system coded into the game right now. This is the way it works.

The player has a camera on their GameObject. Each portal also has a camera. Those cameras track the relative position and rotation of the player's camera in relation to the other portal, and position themselves accordingly in relation to their parent portal. The portal's camera will then be capturing an image of the back of the wall that the portal is on. The image is then displayed on a RenderTexture on the other portal. This would not look right, however, because this would display the entire view of the portal's camera, not just the view it would have through the other side. Instead, I used a shader to ensure that the Rendertexture only displays the portion of the portal camera's image that the player camera can see. Because of some annoying new changes to the Universal Render Pipeline, I cannot make the portals recursive at this point, but looking into another portal produces an interesting effect.

Rendering everything the portal camera sees wouldn't work too well either, though, because it would render walls or any objects behind the portal. So, every frame I modify the near-plane of the view frustum (the pyramid shaped space that the camera will render) so that it always only renders what is exactly behind the portal.

Behind the Portal is a colored swirling effect, and in front of it is a translucent colored swirling effect along with a swirling particle effect. 