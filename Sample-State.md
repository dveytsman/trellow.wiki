Sample State

Trello Sample State

```
{ 
  app: { 
    Entities: { 
      BoardsMain: { 
        1: {
          Title: "healthy eating board",
          boardId: 1
        },
        2: { 
          Title : “pass the test board”,
          boardId: 2                       
        }
        3: { 
          Title : “make your fullstack”,
          boardId: 3                       
        }
      lists: {
        1: {
          listId: 1,
          list title: "finish your sample state",
          cards: {
            1: { 
              cardId: 1,
              cardBody: "review sample state",
              cardDescription: "See the resource provided to you",
              dueDate: 10/24/2017,
            }
          2: { 
              cardId: 2,
              cardBody: "make sure to normalize the state",
              cardDescription: "that means you should have several different slices of state",
              dueDate: 10/24/2017,
            }
        comments: {
          1: {
            commentId: 1,
            commentBody: "you should have done this on sunday",
          }
          2: {
            commentId: 2,
            commentBody: "Don't worry you can do it!!",
          }
        }
      users: {
        1: {
          id: 1, 
          username: 'JohnnyBeGood',
          email: somethingelse@yahoo.com
        2: {
          id: 2, 
          username: 'superuser',
          email: something@yahoo.com
        }
      }
      ui: {
        modal: true/false,
      }
    errors: {
      login: ['please enter a valid username and password combination'],
      signup: ['your password must be at least 6 characters long'],
      cardForm: ['you can\'t leave this blank']
    }
    session: {
      currentUser: {
        id: 2,
        username: 'superuser',
        email: something@yahoo.com
      }
    }
  }
}

```