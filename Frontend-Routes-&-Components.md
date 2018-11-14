# Frontend Routes & Components

## Components
* Root
  * App
    * `SideBar`
    * (main)

## Frontend Routes
* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/servers/:serverId`
  * `ChannelIndex`
     * `ChannelIndexItem`
  * `ChannelShow`
     * `MessageIndex`
        * `MessageIndexItem`
     * `MessageForm`
  * `MemberIndex`
     * `MemberIndexItem`
* `/servers/new`
  * `ServerForm`
* `/channels/new`
  * `ChannelForm`
* `/message/new`
  * `MessageForm`

## Considerations
* Should these routes have more user info, since everything is done relative to the user's access?
* How much of CRUD is reasonable for users, servers, channels, and messages?