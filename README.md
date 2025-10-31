# Dashboard Backend API

Backend API server for the Dashboard application that provides metrics data from Trellus API and Excel file processing.

## Features

- **Trellus API Integration**: Fetches meeting and metrics data from Trellus API
- **Excel File Processing**: Processes meeting data from Excel files
- **OpenAI Integration**: AI-powered query analysis and responses
- **Team Data Processing**: Handles team member assignments and data
- **CORS Support**: Configured for cross-origin requests

## Prerequisites

- Node.js 18.0.0 or higher
- npm or yarn package manager

## Installation

1. Clone this repository
2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   ```bash
   cp .env.example .env
   ```
   
   Edit `.env` and add your configuration:
   ```
   PORT=3001
   FRONTEND_URL=https://your-frontend-domain.com
   OPENAI_API_KEY=your_openai_api_key_here
   ```

4. Ensure the Excel file `SDR _ Meetings Booked (Responses).xlsx` is present in the root directory

## Running the Application

### Development
```bash
npm run dev
```

### Production
```bash
npm start
```

The server will start on the port specified in your environment variables (default: 3001).

## API Endpoints

### GET /api/users
Returns active dialer users from Trellus API.

### GET /api/metrics-data
Returns metrics data with optional date range filtering.
- Query parameters: `startDate`, `endDate`, `days`, `debug`

### POST /api/ai-query
Process AI queries for data analysis.
- Body: `{ "query": "your question here" }`

## Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `PORT` | Server port | 3001 |
| `FRONTEND_URL` | Frontend URL for CORS | * (all origins) |
| `OPENAI_API_KEY` | OpenAI API key for AI features | Required |

## Deployment

### Railway/Render/Heroku
1. Connect your GitHub repository
2. Set environment variables in the platform dashboard
3. The app will automatically deploy on push to main branch

### Manual Deployment
1. Build and start the application:
   ```bash
   npm start
   ```

## File Structure

```
dashboard-backend/
├── server.js              # Main server file
├── api-server.js          # Trellus API integration
├── ai-prompts.js          # OpenAI prompt templates
├── generate-metric-table-rows.js # Data processing logic
├── package.json           # Dependencies and scripts
├── .env                   # Environment variables
├── .env.example          # Environment template
└── README.md             # This file
```

## Dependencies

- **express**: Web framework
- **cors**: Cross-origin resource sharing
- **dotenv**: Environment variable management
- **openai**: OpenAI API client
- **node-fetch**: HTTP client for API requests
- **@supabase/supabase-js**: Supabase client (if used)

## Support

For issues and questions, please create an issue in the GitHub repository.
