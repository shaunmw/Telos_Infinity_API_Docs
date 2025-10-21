# Telos Infinity Intercom WebSocket API
## Introduction
This is not official documentation and using any information contained below is at your own risk but assuming you don't actually push a value other than a button press there isn't much chance of breaking anything. 

The WebSocket API was examined so we could write our own HTML5 interface for the the Infinity range of products as at the time of writing Telos have opted not to integrate any of their products with opensource/commercial control interfaces such as the wildly popular Bitfocus Companion/Buttons or Densitron's IDS.

ClearCom and Reidel, along with others, have supported modules if you're looking for a vendor backed virtual intercom option that you can control alongside other products in your facility. 

There is publicly available documentation for a Telos supplied and supported Elgato Stream Deck plugin interface here: https://docs.telosalliance.com/docs/v24-elgato-stream-deck 

You can also use Axia Pathfinder Core Pro to make a HTML5 user panel which integrates nicely with the Telos Infinity products but at the time of writing this is not recommended due a bug in the Pathfinder Core Pro HTML5 Panels underlying WebSocket communication that can cause unexpected event action timings from button presses and releases alongside freezing of display elements. I'll update this should this be resolved in future.

If this is functionality you want in your facility I advise you to contact Telos Support.

## API Versions
There are 2 major versions I'm aware of V1 which makes a request to /websocket and V2 makes a request to /ws2. The key difference is /websocket is verbose and you will get the state of the panel with every change in property giving a snapshot of the panel and /ws2 requires you to subscribe to the parameters you want. /websocket is a good option if you want to ensure you've tracked every state or you plan to redraw your interface with every change.

The retrievable information can be viewed at http://*ip*/api/s

## Making a connection
There isn't an API Key or such required for connection and connection urls are as outlined here: https://docs.telosalliance.com/docs/v24-elgato-stream-deck

Using your language of choice open a websocket connection to one of the urls below and send the commands for your version

For a local panel connections:

 - ws://*ip*/webscocket
 - wss://*ip*/webscocket
 - ws://*ip*/ws2
 - wss://*ip*/ws2

### Things to keep in mind

Pages - You have 3 pages of keys per unit that can be accessed with the shift key. Pages 2/3 are only accessible if there is something on it.

Usable keys - The reply key takes up 1 key so a 16 Key product is actually 15 Keys per page for a total of 45 Keys.

Key 0 - This is the reply key and will be present on all of the 3 available pages

Note: It is possible for a panel to not have a reply key but I've not come across this in the wild. My guess is that it requires an Expansion Panel or you can opt to remove it on some virtual instances. If you know the answer open an issue or pull request.

#### Keys used to trigger Talk and Listen
The key definition is 1 > 45 for a 16 button panel with a reply key but it seems you can only activate talk or listen for a key on the current page. 

To activate the talk or listen function for that key you need to know 2 other key numbers. 

##### Using Key 1 as an example when Page 1 is active

Key 1 Params = 1
Key 1 Listen = 1000
Key 1 Talk = 2000

##### Using Key 16 as an example when Page 2 is active

Key 16 Params = 16
Key 1 Listen = 1000
Key 1 Talk = 2000

The talk and listen pins keys remain the same as Key 16 is the first on the current page.

The values passed to these buttons are as follows:

Up = -1
Down = 1

For both versions you need a simple JSON string to active talk or listen. Example for activating listen on Key 1 of the current page.

    {"key": 1000, "keystate": 1}

Note: I haven't tested this with an Expansion Panel configured.

#### Determining if Talk/Listen are active for a given key

There is probably a legitimate way to work this out but as there isn't a talkActive or listenActive in either version I've been using tBg (Talk Background) and lBg (Listen Background).

You're probably supposed to determine it from some value of tAttr and lAttr but life is short.

1 = Active
0 = Inactive

### Version 1
There are no commands to send you will receive the status of the infinity panel and is effectively subscribing to the JSON root. Showing you the viewable keys, current page etc.. I've abbreviated an excerpt below but for every key that has an assignment it will be included in fp.key

    {
      "fp": {
        "label": "Panel Friendly Name",
        "id": "UUID",
        "lwOutGain": 0,
        "spkMute": false,
        "mic": 1,
        "hs": 0,
        "currentPage": 0,
        "pageKeyIdx": [
          1,
          2,
          3,
          4,
          5,
          6,
          7,
          8,
          9,
          10,
          11,
          12,
          13,
          14,
          15,
          0
        ],
        "key": {
          "0": {
            "tArr": 0,
            "label": "(No Last Call)",
            "lArr": 0,
            "lLabel": ""
          },
          "1": {
            "tArr": 3,
            "lArr": 4,
            "lBg": 1,
            "tBg": 0,
            "label": "TEST KEY",
            "bgcolor": "#000000",
            "fgcolor": "#c0c0c0",
            "tLabel": "",
            "gain": "0dB"
          }
        },
        "encVol": 11,
        "encAux": -1,
        "home": 1,
        "shift": 0,
        "menu": 0,
        "micMute": false,
        "current_version": "VERSION of SW",
        "encVolOverride": 1
      }
    }

### Version 2 API
Upon connection you will receive a simple response outing the Intercom Type, Panels (Assuming Expansion), Number of Keys and if one of those keys is a reply key.

    {"fpinit":{"type":1,"panels":[],"keyCount":16,"hasReply":1}}

To get the information you need you can subscribe to individual tree elements:
	
	   {"prop":"/mem/fp/micMute"}
	   {"prop":"/mem/fp/spkMute"}
	   {"prop":"/mem/fp/encVolOverride"}
	   {"prop":"/mem/incommingcall"}
	   {"prop":"/mem/fp/pageKeyIdx"}
	   {"prop":"/mem/fp/currentPage"}

For Intercom Keys. Example for Key 1:

	{"prop":"/mem/fp/key/1"}

If you call it to an individual Key that has no information assigned to it you will receive {} in return. This is largely the same if a key is removed so you may wish to subscribe to the /mem/fp/key and simply update a local reference to remove the key that no longer exists.

Returns for subscriptions are in this format:

	{"/mem/fp/currentPage":1}

Where the first JSON key is the subscribed pathway allowing for easier processing of changes.
