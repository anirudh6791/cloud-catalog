
# Enterprise Cloud Service Catalog

## Project Description
This project is a Node.js web application built using Express. It provides a Cloud Service Catalog interface and two JSON API endpoints for cloud services and system status.

## Port Configuration

Locally, the application uses port 8080 as its default port. This allows developers to access the application through http://localhost:8080 without requiring additional configuration. The server uses process.env.PORT || 8080 to select the port. When deployed on Vercel, the platform provides the required environment configuration for handling incoming requests. The application uses the assigned cloud environment rather than depending on a fixed local port. This makes the application adaptable to both local development and cloud deployment. Thus, port 8080 is mainly used for local testing, while cloud deployment manages production request handling.

## Technologies Used
- Node.js
- Express.js
- HTML
- CSS
- Vercel
- GitHub
