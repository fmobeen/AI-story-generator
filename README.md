# AI Story Generator

A full-stack React and AWS application that creates fictional character stories from a name, birth date, death date, and profile image. The application generates story text with AI, converts it to speech, stores the media in Cloudinary, and retrieves saved stories from DynamoDB.

## Demo Video

[Watch the AI Story Generator video](https://yuja.ucalgary.ca/V/Video?v=940906&node=5005151&a=186452552&autoplay=1)

## Features

- Create fictional character stories
- Upload a profile image
- Generate obituary-style text with AI
- Convert generated text into speech with Amazon Polly
- Store images and audio in Cloudinary
- Retrieve previously created stories from DynamoDB
- Responsive story card layout
- Interactive audio playback

## Tech Stack

**Frontend**

- React 18
- Create React App
- CSS Flexbox and Grid
- JavaScript Fetch API

**Backend and Cloud**

- AWS Lambda
- AWS Lambda Function URLs
- Amazon DynamoDB
- Amazon Polly
- AWS Systems Manager Parameter Store
- Terraform
- Cloudinary
- OpenAI/ChatGPT API

## How It Works

1. A user creates a story by entering a character name, birth date, death date, and image.
2. The React frontend sends the form data to an AWS Lambda Function URL.
3. The Lambda function sends the character details to the AI text-generation API.
4. Amazon Polly converts the generated story into speech.
5. The profile image and speech file are uploaded to Cloudinary.
6. The story details are saved in DynamoDB.
7. The frontend retrieves and displays all saved stories.

## Project Structure

```text
AI-story-generator/
├── public/             # Static public assets
├── src/
│   ├── App.js          # Main application view and story loading
│   ├── Overlay.js      # Story creation form
│   ├── FormattedDate.js
│   ├── utils.js
│   └── index.css       # Application styles
├── infra/
│   └── main.tf         # AWS infrastructure configuration
├── package.json
└── README.md
```

## Run Locally

### Prerequisites

- Node.js
- npm

### Installation

```bash
npm install
```

### Start the development server

```bash
npm start
```

The application will open at `http://localhost:3000`.

### Create a production build

```bash
npm run build
```

## AWS Infrastructure

The infrastructure configuration is located in [`infra/main.tf`](infra/main.tf). It defines:

- A DynamoDB table
- Lambda functions
- Lambda Function URLs
- Lambda IAM roles and policies
- CloudWatch logging permissions
- Polly and DynamoDB permissions
- Systems Manager access

Deploying this project requires AWS credentials configured locally and Terraform installed.

```bash
cd infra
terraform init
terraform plan
terraform apply
```

## Configuration

API keys for Cloudinary and the AI service should be stored securely in AWS Systems Manager Parameter Store rather than committed to this repository.

The frontend currently uses deployed AWS Lambda Function URLs for story retrieval and creation.

## Security Notes

- Do not commit API keys or AWS credentials.
- Do not commit Terraform state or variable files containing secrets.
- Use AWS Systems Manager `SecureString` parameters for sensitive backend values.
- Restrict Lambda CORS origins and IAM permissions before deployment to production.
