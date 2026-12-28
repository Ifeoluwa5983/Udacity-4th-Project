# Serverless Todo App (Udacity Cloud Developer Project 4)

A serverless todo application built for the Udacity Cloud Developer course. The backend runs on AWS Lambda behind API Gateway, stores todos in DynamoDB, keeps image attachments in S3 and uses Auth0 for login. A React client lets each signed-in user manage their own todos.

## Features

- Sign in with Auth0; every API call is checked by a custom Lambda authorizer that verifies the JWT against the Auth0 JWKS endpoint
- Each user only sees and changes the todos they created (todos are keyed by `userId` and `todoId`)
- Create, list, update and delete todos with a name, due date and done flag
- Attach an image to a todo: the API returns a pre-signed S3 upload URL and saves the image URL on the item
- Request body validation on create and update using JSON schemas (`backend/models/`)
- Structured logging with Winston and tracing with AWS X-Ray
- Per-function IAM roles

## Tech stack

**Backend** (`backend/`)
- TypeScript on Node.js 14 (AWS Lambda)
- Serverless Framework with `serverless-webpack`, `serverless-iam-roles-per-function`, `serverless-plugin-tracing` and `serverless-reqvalidator-plugin`
- AWS API Gateway, DynamoDB (with a local secondary index on `createdAt`), S3, X-Ray
- `jsonwebtoken`, `axios`, `middy`, `uuid`, `winston`

**Client** (`client/`)
- React 17 with TypeScript (Create React App)
- React Router, Semantic UI React, auth0-js, axios

## API endpoints

All endpoints require an `Authorization: Bearer <token>` header.

| Method | Path                          | Description                                   |
|--------|-------------------------------|-----------------------------------------------|
| GET    | `/todos`                      | List the current user's todos                 |
| POST   | `/todos`                      | Create a todo (`name`, `dueDate`)             |
| PATCH  | `/todos/{todoId}`             | Update a todo (`name`, `dueDate`, `done`)     |
| DELETE | `/todos/{todoId}`             | Delete a todo                                 |
| POST   | `/todos/{todoId}/attachment`  | Get a pre-signed URL to upload an image       |

A Postman collection is included: `Final Project.postman_collection.json`.

## Project structure

```
backend/
  serverless.yml            Functions, API routes, IAM roles, DynamoDB table and S3 bucket
  models/                   JSON schemas for request validation
  src/
    lambda/http/            HTTP handlers (getTodos, createTodo, updateTodo, deleteTodo, generateUploadUrl)
    lambda/auth/            Auth0 custom authorizer
    businessLogic/todos.ts  Business logic
    dataLayer/              DynamoDB access
    helpers/                S3 pre-signed URL helper
client/
  src/                      React app (todo list, edit/upload page, Auth0 callback)
```

## Getting started

### Prerequisites

- Node.js (the project targets Node.js 14)
- Serverless Framework CLI 2.x, configured with AWS credentials
- An Auth0 application

### Backend

```bash
cd backend
npm install
sls deploy -v
```

This creates the Lambda functions, the API Gateway, the `Todos-<stage>` DynamoDB table and the attachments S3 bucket. The default stage is `dev` and the default region is `us-east-1`. Before deploying under your own account, change `org` and the S3 bucket name in `serverless.yml`.

### Client

Set the deployed API id and your Auth0 domain, client id and callback URL in `client/src/config.ts`, then run:

```bash
cd client
npm install
npm start
```

The client runs on http://localhost:3000.
