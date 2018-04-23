Need to find out:
On Setup
What directory structure do i want?
How to config the test runner to run tests from other directory other than from /src?
How to set up Webpack running SASS?
Assuming webpack was already installed. There should be a webpack.config.js under the root dir
What is webpack-cli for?
- In order to use webpack.config.js, you need webpack-cli
Webpack 4 features:
	- faster build
	- support environment mode
		- https://scotch.io/tutorials/whats-new-in-webpack-4
	- plugins and optimization
Where to set process.env.NODE_ENV? (saw this in registerServiceWorker.js)
Chat interface terminology: https://www.radmin.com/support/radmin3help/files/tcinterface.htm
	- Channel names
	- Toolbar
	- Chat log
	- Users list
	- Text input field
	- Horizontal splitter/Vertical splitter

On resources:
what is react-hot-loader?
How to include bootstrap?


On development:
Where to setup a service like component?


Concept:
live streaming data
	- https://pusher.com/tutorials/react-websockets/
pub/sub interface
push technology

Development plan:
- I need an app class
    - has a way to connect to a server
    - status
- I need a user class
	- id
	- name
- I need a message class
	    message: {
		type: string,	// ‘text’
		value: string,	// message
		datetime: string,	// date time formatted string using the moment js lib	
		from: id,
		to: id,
		status: 			// 
	}
		
- I need a request class? Not really..
- I need a storage to queue send request, a request will be marked as fulfilled only after the handling server responds back with an ok status [NOT DONE]
- I need a chat input for typing a text message
    - doPing server on input state changed (typing and consequently changing the input value)
        - use mobx to monitor 
- I need a send button
- I need a message container to aggregate messages
	- listen for new messages
	- hover over message shows a time
	- On react, how to update without rendering all components
		- Each item has a unique key attribute. for ex. <Item key={uniqueKey} https://stackoverflow.com/questions/33080657/react-update-one-item-in-a-list-without-recreating-all-items
I need a service
	- to transmit a typing signal when the sender is typing inside the input text
	- to send new chat message (to a virtual centralized server) when the send button is click, but 	  not if chat message is empty
I need a virtual centralized server
I need a service
	- to receive a signal when the sender is typing
	- to retrieve chat message (from the virtual centralized server) when a new message is directed 	to the recipient

/* The story starts with the chat windows */
As a chat app, once the app knows that the user selected a party, the app launches a chat window and loads the party most recent messages to the chat window’s message container
	- Assuming the app knows that Laura (a user) has selected to talk with Rob (a party), the app loads the party’s most recent messages 

As a user, a user can perform a certain operations using the app
	- a user can send a message to the selected party
	- a user can receive a message from the selected party



/* Technical spec */
when/before? the app launches a chat window, 

app - takes a session
chat window - a component with a view built with the following subviews
	- message container
	- chat input
	- send button

session - a service
		- new or loaded by a config

