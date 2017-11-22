## Functional Component Hierarchy
* Root 
    * App
        * MainPage
            * HomeNavBar
            * AuthForm
            * Footer
        * ChatPage
            * ChatPageNavBar
            * SideBar
                * Channels
                * DirectMessages
            * MessagesFeed
                * MessageFeedItem 
            * MessageForm

## Auth
* AuthFormContainer + AuthForm
    * Route: /#/login and /#/signup
    * State: errors.login

## HomeNavBar 
* components 
    * ```SessionButtons``` + ```SessionButtonsContainer```
        * state: ```session```

## ChatNavBar 
* components 
    * ```SessionButtons``` + ```SessionButtonsContainer```
        * state: ```session```
    * ```channels``` + ```directmessages```
        * state: ```session.currentUser```
    * state: directmessages, channels

## WelcomePage
* components
    * ```AuthForm``` + ```AuthFormContainer```
        * state: ```session```, ```errors.login```
        * route: ```/login```, ```/signup```

## Feed
* components 
    * ```SideBar``` + ```SideBarContainer```
    * ```Channels``` + ```ChannelsContainer```
        * route: ```/feed/channels/:id```
    * ```Rooms``` + ```RoomsContainer```
        * ```MessageFeed``` + ```MessageFeedContainer```        
        * ```MessageForm``` + ```MessageFormContainer```
            * route: ```/feed/rooms/:id```