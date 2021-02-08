# Creating a REST API

## Background for the example

In this tutorial, we are going to create a REST API for a sample blogging platform. The ER diagram, relational model, and initial SQL statements are provided below. Go through this and understand the design before diving into the rest of the tutorial.

### ER Diagram

[![2021-02-08_08-36.png](https://s2.gifyu.com/images/2021-02-08_08-36.png)](https://gifyu.com/image/Vscg)

### Relational Model


[![2021-02-08_08-37.png](https://s2.gifyu.com/images/2021-02-08_08-37.png)](https://gifyu.com/image/Vsg3)


### Create SQL statements
And the following SQL query was used to create a database:

```sql
CREATE TABLE users (
   userId SERIAL,
   email VARCHAR(256) NOT NULL,
   password_hash VARCHAR NOT NULL,
   name VARCHAR(100) NOT NULL,
   PRIMARY KEY (userId),
   UNIQUE (email)
);
 
CREATE TABLE tags (
   tagId SERIAL,
   name VARCHAR(50) NOT NULL,
   PRIMARY KEY (tagId),
   UNIQUE (name)
);
 
CREATE TABLE articles (
   articleId SERIAL,
   title VARCHAR(500) NOT NULL,
   content TEXT NOT NULL,
   userId INT NOT NULL,
   isPublished BOOLEAN DEFAULT FALSE NOT NULL,
   createdAt TIMESTAMP NOT NULL,
   updatedAt TIMESTAMP NOT NULL,
   PRIMARY KEY (articleId),
   FOREIGN KEY (userId) REFERENCES users(userId)
);
 
CREATE TABLE is_tagged_with (
   articleId INT NOT NULL,
   tagId INT NOT NULL,
   PRIMARY KEY (articleId, tagId),
   FOREIGN KEY (articleId) REFERENCES articles(articleId),
   FOREIGN KEY (tagId) REFERENCES tags(tagId)
);

```

## User Requirements
We identified that this platform will need the following set of pages and functions:

- Homepage
  - List latest 10 articles sorted by createdAt date in descending order
- Article Detail Page
  - Display a single article with all the details about it
- List of Tag pages (think tag cloud)
  - List all the tags and number of articles each tag is associated with
- Tag Detail Page
  - List all the articles that have that particular tag assigned to them

Apart from the public views, we also need an admin interface for authors to create articles and edit articles they have created. So we need the following features on the admin interface as well:

- Admin Section
  - Login / Signup as authors 
  - CRUD (Create, Read, Update, Delete) articles
  - CRUD (Create, Read, Update, Delete) tags
  - Change published status of articles
  - Assign tags to articles

## Testing API endpoints using Insomnia
[![Peek-2021-02-08-08-29.gif](https://s2.gifyu.com/images/Peek-2021-02-08-08-29.gif)](https://gifyu.com/image/VsQc)
