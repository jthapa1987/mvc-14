## Just Tech News :

A tech news aggregator where users can share links, comment, and upvote posts.

## Tech Stack :

    Backend: Node.js, Express.js, Sequelize (MySQL)

    Frontend: Express Handlebars, vanilla JavaScript

    Auth: Session-based with bcrypt


## Features :

    User signup/login/logout

    Create, edit, delete posts

    Comment on posts

    Upvote posts

    User dashboard

## Quick Start :

# Install dependencies
npm install

# Set up environment variables (.env)
DB_NAME=newsfeed_db
DB_USER=root
DB_PW=yourpassword

# Create database
mysql -u root -p < db/schema.sql

# Seed data (optional)
npm run seed

# Start server
npm start

 ## Live demo :
Visit http://localhost:3001
