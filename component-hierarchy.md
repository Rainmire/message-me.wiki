# Component Hierarchy

## General
* App `/`
  * MainPage (all other Components are rendered inside here)
  * Footer

## Session
* SessionFormContainer `session: currentUserId`
  * LoginContainer `/login`
    * Login Form
      * Email input
      * Password input
    * Signup link
  * SignupContainer `/signup`
    * Signup Form
      * DisplayName input
      * Email input
      * Password input
    * Login link

## Navbar
* NavbarContainer `/`
  * New conversation
  * Subscribed Conversations `/conversations` `state: conversations`
    * SubscribedConversationItem `state: conversations.conversationId`

## Conversation Header
* Conversation Header Container '/conversations/conversationId` `state: conversations/conversationId`
  * List of users in convo `state: conversations/conversationId/members`

## Messages
* MessagesContainer `/conversations/conversationId` `state: messages`
  * Messages List
    * Message List Item `state: messages.messageId`
      * Profile pic
      * Author name
      * Message body
  * Message Form
    * Message body input
    * Image upload button

## Conversation Info
* ConvoInfoContainer `/conversations/conversationId` `state: conversations.conversationId`
  * ConversationInfoHeader
    * Conversation Picture
    * Conversation Name
  * ConvoMembersList
    * Add member button
    * member list items