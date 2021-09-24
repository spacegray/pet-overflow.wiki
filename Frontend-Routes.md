# FRONTEND ROUTES
---

## USER REGISTRATION
#### Register
* `POST /users/register`
Instantiates a user object in user table.

## USER LOGIN
#### Demo user
* `POST /users/demo`

#### User login
* `POST /users/login`

#### User logout
* `POST /users/logout`

## SEARCH BAR
#### Enter values and return results that match
* `POST /questions/search`

## QUESTIONS
---
#### Get questions
* `GET /questions`

#### Look at question
* `GET /questions/:id`

#### Question vote
* `POST /questions/:id/vote`
* store in table

#### Question down vote
* `POST /questions/:id/downvote`

#### Ask question
* `POST /questions/ask`
Instantiates "question" object in questions table. One question has many answers.
answerId foreign key to answers table.

#### Edit a question
* `PATCH /question/:id`

#### Delete question
* `DELETE /question/:id`

## ANSWERS
---
#### Get answers
* `GET /question/:id/answers`

#### View answer
* `GET /answers/:id`

#### Edit answer
* `PATCH /answers/:id`

#### Delete answer
* `DELETE /answers/:id`

#### Answer question
* `POST /question/:id/answers`
Instantiates "answer" object in answers table.

#### Answer vote
* `POST /answers/:id/vote`

#### Answer down vote
* `POST /answer/:id/downvote`

## MESSAGING
#### Direct message endpoint
* `POST /users/:id/inbox`

#### Look at messages
* `GET /users/:id/inbox`

#### Look at message (singular)
* `GET /users/:id/inbox/:mesId`