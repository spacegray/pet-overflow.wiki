# FRONTEND ROUTES
---

## USER REGISTRATION
#### Register
* `POST /user/register`
Instantiates a user object in user table.

#### Remove user
* `DELETE /user/:id`

## USER LOGIN
#### Demo user
* `POST /user/0/login`

#### User login
* `POST /user/login`

#### User logout
* `POST /user/:id/logout`

## SEARCH BAR
#### Enter values and return results that match
* `POST /search/getSearch`
* `GET /search/results`
find in req.body

## QUESTIONS
---
#### Get questions
* `GET /question`

#### Look at question
* `GET /question/:id`

#### Question vote
* `POST /question/:id/vote`
* store in table

#### Question down vote
* `DELETE /question/:id/vote`
* delete from table

#### Ask question
* `POST /question`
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
* `DELETE /answer/:id/vote`

## MESSAGING
#### Direct message endpoint
* `POST /user/:id/inbox`

#### Look at messages
* `GET /user/:id/inbox`

#### Look at message (singular)
* `GET /user/:id/inbox/:mesId`