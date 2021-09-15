# **SCHEMA**
Foreign Keys in italics.

**QUESTIONS**
|PK|votes|views|content|createdAt|_userId_|_answerId_|

**ANSWERS**
|PK|votes|views|content|createdAt|_userId_|

**QUESTIONS** --(1:many relationship through _answerId_)--> **ANSWERS**

**QUESTIONS** --(1:1 relationship through _userId_)--> **USERS**

**ANSWERS** --(1:1 relationship through _userId_)--> **USERS**
