Welcome to the Shop-Mate wiki!





# Description
ShopMate simplifies your shopping experience by keeping all your lists organised and accessible wherever you go and whatever device you have in real-time.

* User Authentication: Secure user authentication system with support for registration, login, and logout.
* Dashboard: Personalized dashboard for each user can:
  * Create/duplicate/edit/remove list and share it with other users,
  * Add/edit/remove list items to the user’s list, and click buy button to change item status to bought,
  * Duplicate/edit list which is shared by other users,
  * Add/edit/buy item in the list which is shared by other users,
* Role based permission: Only the owner of the list can remove the respective list or the items in the list.
* API Integration: Integration of Stripe with is a payment platform API.


# Diagram



# Client
## React - Pages
* Wireframe: [Wireframe for ShopMate](https://docs.google.com/presentation/d/13--N_XwhijV2y0FZt-1s1B8RRuGywrCJK-vWcDNBq1s/edit?usp=sharing)
* Dashboard: if not logged in, redirect to login page. If already logged in present all the lists which the current logged in user has permission to access to by the component ShoppingList
* Donation: present the donate button to make a donation to the team via Stripe
* Home: present the features of ShopMate and nav bar.
* Login: present the login form with input email and password.
* ShareList: if not logged in, redirect to login page. If already logged in, present the list information by ID from parameter:
* Present the name of list by the component EditableText
* Present the description of list by the component EditableText
* Present all of Items of the list by the component ItemList
* Signup: present the signup form

## React - Components
* AddingButton: when clicking on this button, the form from component AddingFormWith2Inputs will be presented horizontally with 2 inputs and 1 submit button.
  * Properties:
    * onClickSubmit: handler for the submit button of the form
    * addingButtonLabel: label for the adding button
    * submitButtonName: the label for the submit button of the form.
    * inputProps: properties for the component AddingFormWith2Inputs

* AddingFormWith2Inputs: an input form contains 2 inputs and 1 submit button horizontally.
  * Properties:
    * disclosureProps: properties for controlling the disclosure of the form.
    * submitButtonName: the label of the submit button.
    * handleFromSubmit: handler to handle the onSubmit event.
    * inputProps: an array [{label, type}] 

* EditableText: display text and change it to editable when edit button is clicked
  * Properties:
    * text: text will be displayed.
    * textAlign: control the alignment of the above text.
    * fontSize: control font size of text.
    * handleSaveButton: handler for the save button, should have 2 parameters:
      * text: text input for saving.
      * handleSaveButtonProps: an object contains the parameters which the handler is needed.
    * handleSaveButtonProps: an object contains the parameters for the handler of the save button

* Footer: display the footer of the page with github link of ShopMate
* Header: display the header of the page containing the logo, homepage link and the nav bar. If the screen is mobile the navbar will become a menu button with hamburger icon.
* ItemList: display all of the items of the list with the respective button such as buy/remove button for each item. Remove button will not show when the user is not the list owner.
  * Properties:
    * items: an array of items.
    * listId: the ID of the given list.
    * listOwner: the username of the owner of the given list.
* SearchUserForm: 
  * Properties: 
    * disclosureProps: controlling the disclosure of the form.
    * listId: the ID of the given list
* ShareListButton: when clicking on the SearchUserForm will be disclosed.
  * Properties:
    * listId: the ID of the given list.
* ShoppingList: display all the list which the current logged user has the right to access with the respective buttons such as share/duplicate/delete buttons for each list. Delete button will not show when the user is not the list owner.
  * Properties:
    * lists: the array of the list.

## Apollo Client
* queries.js: 
  * GET_LISTS_BY_ME: query to the query me in typeDefs.js in server/schemas to get the array of List which the current logged in user has been a member of. 
  * GET_USERNAME_BY_EMAIL: query to the query userByEmail in typeDefs.js in server/schemas to get the username by providing the user's email.
  * GET_LIST: query to the query list in typeDefs.js in server/schemas to the List by the list ID.


* mutations.js
  * LOGIN_USER: mutate to the login in typeDefs.js in server/schemas to do the login
  * CREATE_USER mutate to the createUser in typeDefs.js in server/schemas to create the new user
  * ADD_LIST mutate to the addList in typeDefs.js in server/schemas to create the new list
  * UPDATE_LIST_NAME mutates to the editList in typeDefs.js in server/schemas to update the name of the list.
  * UPDATE_LIST_DESCRIPTION mutate to the editList in typeDefs.js in server/schemas to update the description of the list by ID
  * DELETE_LIST mutate to the deleteList in typeDefs.js in server/schemas to delete the list by ID
  * DUPLICATE_LIST mutate to the duplicateList in typeDefs.js in server/schemas to duplicate the current list by ID of list
  * SHARE_LIST_WITH_FRIEND mutate to the shareListWithFriend in typeDefs.js in server/schemas to share the list by ID with the friend by username
  * REMOVE_ITEM mutate to the removeItem in typeDefs.js in server/schemas to delete the item from list by the id of list
  * EDIT_ITEM mutate to the editItem in typeDefs.js in server/schemas to edit the name,  description of the item
  * BUY_ITEM mutate to the buyItem in typeDefs.js in server/schemas to mark that the item has been bought
  * ADD_ITEM mutate to the addItem in typeDefs.js in server/schemas to create the new item


# Server
## GraphQL
* typeDefs.js: define the type User, List, Item, Auth, Query and Mutation.

* resolvers.js:
## Mongoose - Models