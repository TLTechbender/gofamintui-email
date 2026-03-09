# Email API

A serverless email service built with Node.js and Express, deployed on Vercel. Provides a simple API endpoint to send emails via SMTP.

## Why This Exists

Many platforms like Render block outbound SMTP connections. This serverless function bypasses that limitation by running on Vercel's infrastructure, allowing us to send emails from our application without relying on third-party email services like SendGrid or Mailgun.

## Features

- **Serverless Architecture** - Runs on Vercel's edge functions, no server management
- **SMTP Support** - Connect to any SMTP server (Gmail, Outlook, custom SMTP)
- **Simple API** - Single endpoint to send HTML emails
- **Health Check** - Verify the service is running

## Setup

```bash
# Install dependencies
npm install

# Run locally
npm start
```

## Environment Variables

Create a `.env` file with the following variables:

| Variable | Description | Required |
|----------|-------------|----------|
| `EMAIL_HOST` | SMTP server hostname | Yes |
| `EMAIL_PORT` | SMTP port (default: 465 or 587) | Yes |
| `EMAIL_SECURE` | Use TLS/SSL (`true` for port 465) | Yes |
| `EMAIL_USER` | SMTP username/email | Yes |
| `EMAIL_PASSWORD` | SMTP password or app password | Yes |

### Example .env

```env
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=465
EMAIL_SECURE=true
EMAIL_USER=your-email@gmail.com
EMAIL_PASSWORD=your-app-password
```

## API Reference

### Health Check

```http
GET /
```

Check if the service is running.

**Response:**
```json
{
  "message": "Email service is running"
}
```

### Send Email

```http
POST /api/send-email
```

Send an HTML email via the configured SMTP server.

**Request Body:**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `to` | string | Yes | Recipient email address |
| `subject` | string | Yes | Email subject line |
| `html` | string | Yes | HTML email body |

**Example Request:**

```bash
curl -X POST https://gsfunibadan-email.vercel.app/api/send-email \
  -H "Content-Type: application/json" \
  -d '{
    "to": "recipient@example.com",
    "subject": "Hello from Email API",
    "html": "<h1>Welcome!</h1><p>This email was sent via our serverless email service.</p>"
  }'
```

**Success Response (200):**
```json
{
  "success": true,
  "messageId": "<abc123@example.com>"
}
```

**Error Response (400):**
```json
{
  "error": "Missing required parameters: to, subject, html"
}
```

**Error Response (500):**
```json
{
  "error": "Failed to send email",
  "message": "Invalid credentials"
}
```

## Deployment

1. Push your code to a GitHub repository
2. Import the project in Vercel
3. Add the environment variables in Vercel dashboard
4. Deploy!

The API will be available at `https://gsfunibadan-email.vercel.app/api/send-email`

## Tech Stack

- [Express.js](https://expressjs.com/) - Web framework
- [Nodemailer](https://nodemailer.com/) - Email sending
- [Vercel](https://vercel.com/) - Serverless deployment
