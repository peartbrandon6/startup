# FridgeMate

[My Notes](notes.md)

This application will track items that are in someone's fridge and their expiration in order to help people reduce waste and have more ease knowing what they have when they try to cook some food. There will be a chat for users to interact with each other.

> [!NOTE]
> This is a template for your startup application. You must modify this `README.md` file for each phase of your development. You only need to fill in the section for each deliverable when that deliverable is submitted in Canvas. Without completing the section for a deliverable, the TA will not know what to look for when grading your submission. Feel free to add additional information to each deliverable description, but make sure you at least have the list of rubric items and a description of what you did for each item.

> [!NOTE]
> If you are not familiar with Markdown then you should review the [documentation](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax) before continuing.

### Elevator pitch

I am going to make a website that tracks the food in your fridge and tells you when it will expire. Sometimes people will buy food and then just let it sit in the fridge unused until it goes bad. I beleive this is because people just forget about it or don't really realize that it will go bad soon. This website will make it easy to see what you have in your fridge when they want to make food and see when it will go bad too. This website will help reduce food waste and overall help people save money. In the future I could add some more features such as reminders when food is going bad soon, AI generated recipes using the food in your fridge, and reading supermarket receipts to make inputting food easier.

### Design

![Design image](appPhoto.png)

This sequence Diagram shows how the users will interact with each other and with the server. The server will store the data it has in a database. The chat will use websocket but the actual fridge data will (most likely) just use http endpoints.

![Sequence Diagram](designPhoto.png)

### Key features

- Sign in and create an account so you can access your fridge info anywhere
- Add and remove items from the fridge along with their expiration
- Sort the fridge by name or expiration.
- Chatroom you can join to talk about recipes.

### Technologies

I am going to use the required technologies in the following ways.

- **HTML** - Have two pages, one for login and one for showing the fridge
- **CSS** - Make the website look good and easy to use on both the html pages.
- **React** - Use for the login, the buttons to interact with the fridge, seeing what is in the fridge from the database, calling the endpoints.
- **Service** - Service to login, logout, and make account, along with authentication. Will make storage and retrieval requests to the database. Service to add to fridge, remove from fridge, display everything in the fridge, and update something in the fridge. https://www.fruityvice.com/ api will be used to give some data in for food in the user's fridge.
- **DB/Login** - Stores each account's fridge data. Holds account data including username, password, and auth token
- **WebSocket** - A chatroom you can join to talk about recipes.

## 🚀 Specification Deliverable

> [!NOTE]
> Fill in this sections as the submission artifact for this deliverable. You can refer to this [example](https://github.com/webprogramming260/startup-example/blob/main/README.md) for inspiration.

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Git commit requirement)
- [x] Proper use of Markdown
- [x] A concise and compelling elevator pitch
- [x] Description of key features
- [x] Description of how you will use each technology including your 3rd party API and use of WebSocket
- [x] One or more rough sketches of your application. Images must be embedded in this file using Markdown image references.

## 🚀 AWS deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] **Rented EC2 server** - I made a AWS account and rented a t3.nano EC2 server. I got an elastic ip address as well and launched an instance using the 260 preset as a base. I checked to make sure I can ssh into the server using my key to access it.
- [x] **Leased domain name** - I leased my domain name, which is fridgemate.click. I linked it to my ip address and entered the required DNS info.
- [x] **Server accessible** from my domain: [https://fridgemate.click](https://fridgemate.click) - I updated my server files and made sure that going to the domain will open my website, and that the connection is https rather than http

## 🚀 HTML deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)
- [x] **HTML pages** - I created an html page for each of my key features, which are the chat room, the fridge, and the login page.
- [x] **Proper HTML element usage** - I used all the required HTML elements and made sure they all worked properly. I made sure I used the right elements for the right sections of the website i.e. used link for the page navigation
- [x] **Links** - I put links to go to other parts of the website on each page under the link section
- [x] **Text** - I put in all the necessary text, including labeled buttons and some description of what the website does.
- [x] **3rd party API placeholder** - I put a placeholder for nutrition information that will come from a 3rd party api
- [x] **Images** - I added some filler images on the pages that represent what the page is about.
- [x] **Login placeholder** - I made fields for a login and account creation page in index.html that require entry to submit
- [x] **DB data placeholder** - I put in a table that will eventually have the users database data in it. The server will also hold account information in the database.
- [x] **WebSocket placeholder** - I made a page for the chatroom that will use Websocket so family members and/or strangers can talk online.

## 🚀 CSS deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)
- [x] **Visually appealing colors and layout. No overflowing elements.** - I chose colors and fonts that I liked that made the website look better.
- [x] **Use of a CSS framework** - I used bootstrap for all of my buttons throughout my website
- [x] **All visual elements styled using CSS** - I made sure every element had a reference in the css to make it look good, no elements are style-less.
- [x] **Responsive to window resizing using flexbox and/or grid display** - I used grid display to organize and allow resizing of different webpage sections. I also set max and min sizes of certain elements to ensure it looks good.
- [x] **Use of a imported font** - I imported the Roboto font to use for the name of the website/logo
- [x] **Use of different types of selectors including element, class, ID, and pseudo selectors** - I used id selectors, pseudoselectors such as :root(to apply to everything in <html>) or :hover(when the user hovers over an element), classes in the fridge and chatroom, elements throughout everything to reference sections of the html. 

## 🚀 React part 1: Routing deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)
- [x] **Bundled using Vite** - I installed vite and npm and used the relevant scripts to assist in development, especially for doing dev builds on a local server.
- [x] **Components** -  Created react components for each of the html and css files. The html files reference the css files so they keep the styling I made earlier.
- [x] **Router** - Used react BrowserRouter so that react can have a single page navigation for the whole website. This makes it so the page doesn't have to refresh each time they go to a new page.

## 🚀 React part 2: Reactivity deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)
- [x] **All functionality implemented or mocked out** - I made all the functions interactive, the user can now input data and see the website react to their inputs. For the features that need 3rd party api or database access, I put it into the localStorage to mock the functinoality.
- [x] **Hooks** - I put all the corresponding sections into their useState or useEffect hooks and they all function properly.

## 🚀 Service deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)
- [x] **Node.js/Express HTTP service** - I used express apiRouter to handle requests
- [x] **Static middleware for frontend** - I had the app use express public to make it give static files to the client directly.
- [x] **Calls to third party endpoints** - I called the fruityvice api to get nutrition information for fruits
- [x] **Backend service endpoints** - I made endpoints for all the backend information, using filler data for the database that is stored locally in the service.
- [x] **Frontend calls service endpoints** - I called all of the backend endpoints in the clientside code using fetch
- [x] **Supports registration, login, logout, and restricted endpoint** - I added the register, login, and logout endpoints which store data locally in the service for now. It tracks authetication and doesn't allow fridge or chat endpoints if unauthorized.
- [x] **Uses BCrypt to hash passwords** - Used bcrypt in login and register endpoints to hash passwords

## 🚀 DB deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)
- [x] **Stores data in MongoDB** - Stores all fridge data within MongoDB, ensures that only the autheticated user can access their fridge data. Tested to make sure data persists even when the service resets.
- [x] **Stores credentials in MongoDB** - Stores hashed passwords, usernames, and authetication tokens in the database. Authentication tokens are deleted on logout.

## 🚀 WebSocket deliverable

For this deliverable I did the following. I checked the box `[x]` and added a description for things I completed.

- [x] I completed the prerequisites for this deliverable (Simon deployed, GitHub link, Git commits)
- [x] **Backend listens for WebSocket connection** - created Websocket hub that can connect to multiple clients. When one person sends a message, it will also send the message to every other websocket connection that is currently active. Connections will close automatically when the user leaves.
- [x] **Frontend makes WebSocket connection** - Created Websocket request for the chat clientside that opens connection for very quick communication with server. It listens for the server to update the messages from other people. When the client sends a message it sends it through the websocket. The websocket connection will close when the tab is left.
- [x] **Data sent over WebSocket connection** - The messages are sent over WebSocket. If someone is offline when the messages are sent, they will be updated when the make the connection on their client.
- [x] **WebSocket data displayed** - The WebSocket data is displayed in the chat.
- [x] **Application is fully functional** - Everything works correctly and all the ideas I wanted for the website have been implemented.
