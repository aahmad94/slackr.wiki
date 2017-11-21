## Functional Component Hierarchy
* Root 
    * App
        * MainPage
            * HomeNavBar
            * UserForm
            * SessionForm
            * Footer
        * ChatPage
            * ChatPageNavBar
            * SideBar
                * Channels
                * DirectMessages
            * MessagesFeed
                * MessageFeedItem 
            * MessageForm

## HomeNavBar 
* components 
    * ```SessionButtons``` + ```SessionButtonsContainer```
        * state: ```session```
    * ```CurrentUser``` + ```CurrentUser```
        * state: ```session.currentUser```

## ChatNaveBar 
* components 
    * ```SessionButtons``` + ```SessionButtonsContainer```
        * state: ```session```
    * ```CurrentUser``` + ```CurrentUser```
        * state: ```session.currentUser```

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