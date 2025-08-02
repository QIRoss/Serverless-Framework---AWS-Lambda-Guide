# Serverless Framework - AWS Lambda Guide

## Table of Contents
1. [What is Serverless Framework?](#what-is-serverless-framework)
2. [Key Features](#key-features)
3. [Installation](#installation)
4. [Essential Commands](#essential-commands)
5. [AWS Configuration](#aws-configuration)
6. [Git Ignore Recommendations](#git-ignore-recommendations)
7. [Project Structure](#project-structure)

## What is Serverless Framework?
The Serverless Framework is an open-source CLI tool that allows developers to build and deploy serverless applications across multiple cloud providers (AWS, Azure, Google Cloud) with minimal configuration.

## Key Features
✔ Infrastructure as Code  
✔ Multi-environment support  
✔ Local development and testing  
✔ Plugin ecosystem  

## Installation

```bash
# Install Node.js (required)
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt-get install -y nodejs

# Install Serverless Framework
npm install -g serverless
```

## Essential Commands

### Project Setup
```
# Create new project
serverless create --template aws-nodejs --path my-service
```

### Deployment
```
# Deploy service
serverless deploy

# Deploy specific function
serverless deploy function -f hello
```

### Development
```
# Invoke function locally
serverless invoke local -f hello

# View logs
serverless logs -f hello --tail
```

## AWS Configuration

### serverless.yml
```
service: my-service
provider:
  name: aws
  runtime: nodejs18.x
  stage: dev
  region: eu-west-1
```

### Git Ignore Recommendations
```
.serverless/
node_modules/
.env
```

### Project Structure
```
my-service/
├── handler.js
├── serverless.yml
└── package.json
```

For more details, visit [Serverless Framework official site](https://www.serverless.com).