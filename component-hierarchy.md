# Component Hierarchy

## General
* App
  * MainPage (all other Components are rendered inside here)
  * Footer

## Session
* SessionFormContainer
  * LoginContainer
    * Login Form
      * Email input
      * Password input
    * Signup link
  * SignupContainer
    * Signup Form
      * DisplayName input
      * Email input
      * Password input
    * Login link

## Navbar
* NavbarContainer
  * New conversation
  * Subscribed Conversations
    * SubscribedConversationItem

## Conversation Header
* List of users in convo

## Messages
* MessagesContainer
  * Messages List
    * Message List Item
      * Profile pic
      * Author name
      * Message body
  * Message Form
    * Message body input
    * Image upload button

## Conversation Info
* ConvoInfoContainer
  * ConversationInfoHeader
    * Conversation Picture
    * Conversation Name
  * ConvoMembersList
    * Add member button
    * member list items