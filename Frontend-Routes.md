# **SCHEMA**
Foreign Keys in italics.

**QUESTIONS**
|PK|votes|views|content|createdAt|_userId_|_answerId_|

**ANSWERS**
|PK|votes|views|content|createdAt|_userId_|

**QUESTIONS** --(1:many relationship through _answerId_)--> **ANSWERS**

**QUESTIONS** --(1:1 relationship through _userId_)--> **USERS**

**ANSWERS** --(1:1 relationship through _userId_)--> **USERS**

## USER REGISTRATION
#### Register
* `POST /register`
Instantiates a user object in user table.

#### Remove user
* `DELETE /user/:id`

## USER LOGIN
#### Demo user
* `POST /user/0/login`

#### User login
* `POST /user/:id/login`

#### User logout
* `POST /user/:id/logout`

## QUESTIONS
---
#### Get questions
* `GET /question`

#### Look at question
* `GET /question/:id`

#### Question vote
* `POST /question/:id/vote`

#### Question down vote
* `DELETE /question/:id/vote`

#### Ask question
* `POST /question`
Instantiates "question" object in questions table. One question has many answers.
answerId foreign key to answers table.

#### Edit a question
* `PATCH /question/:id`

#### Delete question_tagId_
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