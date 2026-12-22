# Market News Alert 

**Automated Financial News Aggregation and Discord Notification System**

Market News Alert is an automated financial news monitoring system designed to collect, filter, evaluate, and distribute relevant market-related news to Discord channels.

The application periodically scans global news sources at five-minute intervals, focusing on financial and economic developments across the following sectors:

- Stock markets and equities
- Cryptocurrency and digital assets
- Commodities
- Interest rates and monetary policy
- Geopolitical developments

To maintain information relevance, the system combines keyword-based filtering, source restrictions, and AI-powered content evaluation to minimize irrelevant news before distribution.

---

## Features

- **Automated News Aggregation** — Retrieves global news through the [NewsAPI](https://newsapi.org/) service.
- **Content Filtering** — Filters news using predefined keywords, low-value content patterns, and restricted sources.
- **AI-Powered Relevance Analysis** — Integrates Google Gemini to evaluate the relevance of collected news.
- **Discord Integration** — Delivers qualified news updates through Discord.
- **Scheduled Monitoring** — Executes automated news collection every five minutes.
- **Modular Architecture** — Separates application responsibilities across bot, configuration, jobs, services, and utility modules.
- **Environment-Based Configuration** — Stores API credentials and sensitive configuration values in environment variables.

---

## Requirements

Ensure the following dependencies and credentials are available before installation.

### Software Requirements

| Component | Requirement |
|---|---|
| Node.js | Version 24 or higher |
| npm | Included with Node.js |
| Operating System | Windows, Linux, or macOS |

### API Credentials

The application requires the following external service credentials:

- [NewsAPI](https://newsapi.org/) API key
- Discord Bot Token
- Discord Channel ID
- [Google Gemini API](https://ai.google.dev/) key

---

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Cyzn99/Market-News-Alert.git
cd Market-News-Alert
```

### 2. Install Dependencies

Install the required Node.js packages using npm.

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file in the project root directory.

Add the following configuration:

```env
NEWS_API_KEY= YOUR_APIKEY
DISCORD_TOKEN= YOUR_DISCORD_TOKEN
CHANNEL_ID= YOUR_DISCORD_CHANNEL_ID
GEMINI_API_KEY= YOUR_APIKEY
```

Replace each placeholder with the corresponding credentials.

**Security Notice:** Never commit the `.env` file or expose API credentials in source control. The file is excluded through `.gitignore`.

### 4. Start the Application

The application provides separate commands for production and development environments.

**Production:**

```bash
npm  install
```

**Development:**

```bash
npm run dev
```

The development command supports automatic application restarts when source files are modified.

---

## Project Structure

The project follows a modular structure to maintain separation of concerns and simplify future development.

```text
Market-News-Alert/
├── src/
│   ├── bot/
│   │   └── discordClient.js
│   │
│   ├── config/
│   │   ├── aiConfig.js
│   │   ├── appConfig.js
│   │   └── newsConfig.js
│   │
│   ├── jobs/
│   │   └── scheduler.js
│   │
│   ├── services/
│   │   ├── aiService.js
│   │   ├── discordService.js
│   │   ├── filterService.js
│   │   └── newsService.js
│   │
│   ├── utils/
│   │   └── time.js
│   │
│   └── index.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

### Module Responsibilities

| Directory / File | Responsibility |
|---|---|
| `bot/` | Manages Discord client initialization and event handling. |
| `config/` | Contains application settings, AI configuration, and news filtering rules. |
| `jobs/` | Handles scheduled execution of news monitoring tasks. |
| `services/` | Implements news retrieval, content filtering, AI evaluation, and Discord delivery. |
| `utils/` | Provides shared utility functions, including timestamp handling. |
| `index.js` | Application entry point responsible for initializing the system. |

---

## Configuration Reference

Application behavior is managed through dedicated configuration modules.

| Configuration File | Description |
|---|---|
| `newsConfig.js` | Defines relevant keywords, restricted sources, and low-value content patterns. |
| `aiConfig.js` | Defines Gemini model settings and content relevance thresholds. |
| `appConfig.js` | Controls application-wide settings, including scan intervals, Discord channel configuration, and logging levels. |

Sensitive credentials must be provided through environment variables rather than hardcoded configuration values.

---

## Notification Example

The following example illustrates the general format of a news notification delivered to Discord.

```text
[MARKET NEWS] Fed signals rate cut in September

2 minutes ago | Source: Reuters

https://reuters.com/...
```

Notifications contain the news headline, publication timing, source attribution, and original article URL.

---

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | Application runtime |
| JavaScript (ES6+) | Primary programming language |
| Discord.js | Discord bot integration |
| node-cron | Scheduled task execution |
| NewsAPI | Financial and global news aggregation |
| Google Gemini API | AI-powered content relevance evaluation |
| dotenv | Environment variable management |

---

## Contributing

Contributions are welcome.

To propose a significant change or introduce new functionality, open an issue first to discuss the proposed implementation.

For code contributions, submit a pull request with a clear description of the changes and their intended purpose.

---

## License

License information has not yet been specified.

