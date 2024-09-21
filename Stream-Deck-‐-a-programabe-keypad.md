# What is Stream Deck
## Stream Deck Devices

Stream Deck is a USB peripheral providing several dedicated, programmable keys. Each key operates as a separate graphics display showing the key's function, status, or title. The Stream Deck exists in several forms:

![image](https://github.com/user-attachments/assets/7fd73b82-4fa3-4512-bbc9-0fe8e42b2ff0)

## Stream Deck Software

The Stream Deck application is easy and intuitive to use. You can assign actions to keys and customize them with an icon and label. The application comes with some powerful integrations pre-installed, but you can find many more in the store! Add actions from the list to the canvas to get started.

# Programable keypad
@see: https://github.com/elgatosf/streamdeck-plugin-template
```/// <reference path="libs/js/action.js" />
/// <reference path="libs/js/stream-deck.js" />

const myAction = new Action('com.elgato.template.action');

/**
 * The first event fired when Stream Deck starts
 */
$SD.onConnected(({ actionInfo, appInfo, connection, messageType, port, uuid }) => {
	console.log('Stream Deck connected!');
});

myAction.onKeyUp(({ action, context, device, event, payload }) => {
	console.log('Your key code goes here!');
});

myAction.onDialRotate(({ action, context, device, event, payload }) => {
	console.log('Your dial code goes here!');
});```