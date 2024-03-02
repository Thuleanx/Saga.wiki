# Bevy architecture

## Winit
We use Winit to create a window and operate an event loop. We override app.run() with winit_event_runner() which controls when 

## Graphics
Due to momentary graphics events happening, I decided to add another schedule to bevy alongside main responsible for recreating the vulkan swapchain upon various graphics events such as a resize. This is split into 2 stages and is ran in winit_event_runner() when necessary
[SwapchainRecreate] -> [PreRecreation, PostRecreation]
Any system can be attached to there to. An example would be regenerating the camera uniform buffer upon swapchain changes.