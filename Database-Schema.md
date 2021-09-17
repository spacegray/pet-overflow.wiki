![](https://i.imgur.com/00bPSxb.png)
# **SCHEMA**
Foreign Keys in italics.

**QUESTIONS**
|PK|votes|views|content|createdAt|_userId_|

**ANSWERS**
|PK|votes|views|content|createdAt|_userId_|_questionId_|

**QUESTIONS** --(1:many relationship through _answerId_)--> **ANSWERS**

**QUESTIONS** --(1:1 relationship through _userId_)--> **USERS**

**ANSWERS** --(1:1 relationship through _userId_)--> **USERS**

**VOTES** --(3:3) |userId|questionId|answerID| both nullable, belongs to either a question or answer
