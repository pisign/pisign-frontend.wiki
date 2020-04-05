## Styling
Current the general widget handles the close button, the settings button, and sets up a card for each of the specific widgets. Therefore, when creating or editing a specific widget, you don't need to handle these things, rather just on the layout of the specific widget.

# Backend Connection
## Socket
Every type of widget inherits from `src/components/Widget.vue`, so a lot of the general setup for each widget is already done. For example, each widget needs to connect to the backend via a socket connection so that we get real-time data. The setup of the socket connection and handling is done in the method `createSocket`. When information comes through, we pass it down to each specific widget through the variable `sentData`. This holds all the current data and should be processed in each new Widget file.

## Identification
Each widget is given a unique UUID upon creation that is used for identifying unique widgets for the backend. This uuid also allows us to see if that specific widget is being moved around or if its size changes.

## Data sending and receiving
When the position of the widget changes, we send information via the socket using the `ConfigurePosition` action. When we change the type of the API, for example from a clock widget to a weather widget, we use a `ChangeAPI` action. Lastly, if we are changing the settings of a widget such as an API key, we send a `ConfigureAPI` action. Between these three actions, the backend handles all the data sending and configuration changes. Receiving all the data is handled on the `onmessage` method, which handles errors in the sent data and updates the `sentData` variable that the respective widget handles.


