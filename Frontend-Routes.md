## Signup Page
`/signup`
- An unregistered user can create an account 

## Login Page
`/login`
- A registered user can log in to their account

## Homepage
GET `/quotes`
- This page displays the quote selections that user can choose and start playing the typing game.
- Those quotes that the user has already played before will show the record and can play them again.

## Typing Page
GET `/quotes/:quote_id`
- The user can play the typing game in this page.
- After finishing typing, the score will be rendered in the same page.
- The user can submit the score and save into their record

## Profile Page
GET `/users/:user_id`
- The user can see their records they have played and see the details by clicking one from the records.
- The user can also click on the delete button that is on the each record and delete the score from their records.
- The user can post/read/edit/delete a comment on the score (only the author of the comment can edit and the the record holder and the author of the comment can delete the comment.)

## Search(Bonus)
GET `/quotes/:search_word`
- The user can search the quotes/artist

## Rankings(Bonus)
GET `/rankings/:quote_id/`
- The user can see top 10 scores of the specific quote

