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

## auth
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
    * ```UserForm``` + ```UserContainer```
        * state: ```session```, ```errors.login```
        * route: ```/login```
    * ```SessionForm``` + ```SessionFormContainer```
        * state: ```session```, ```session.login```
        * route: ```/signup```

## Feed
* components 
    * ```SideBar``` + ```SideBarContainer```
    * ```Channels``` + ```ChannelsContainer```
        * ```MessageFeed``` + ```MessageFeedContainer```        
        * ```MessageForm``` + ```MessageFormContainer```
        * ```MessageForm``` + ```MessageFormContainer```
            * route: ```/feed/channels/:id```
    * ```Rooms``` + ```RoomsContainer```
        * ```MessageFeed``` + ```MessageFeedContainer```        
        * ```MessageForm``` + ```MessageFormContainer```
            * route: ```/feed/rooms/:id```