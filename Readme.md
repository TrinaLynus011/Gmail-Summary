# Email Task Scheduler & Reminder System

An intelligent email processing system that automatically extracts tasks, assigns them, schedules reminders, and manages deadlines from your Gmail inbox using advanced NLP techniques.

## ✨ Features

- **Smart Task Extraction**: Automatically identifies tasks and action items from emails
- **Intelligent Assignment**: Determines who tasks should be assigned to
- **Deadline Detection**: Extracts due dates and deadlines from natural language
- **Priority Analysis**: Assesses urgency levels based on email content
- **Automated Reminders**: Sends desktop notifications before deadlines
- **Database Storage**: Persistent task management with SQLite
- **Excel Reports**: Comprehensive spreadsheets with all extracted data
- **NLP Analysis**: Named entity recognition, sentiment analysis, and keyword extraction

## 🚀 Quick Setup

### 1. Install Dependencies
```bash
# Option 1: Run the setup script (recommended)
python setup.py

# Option 2: Manual installation
pip install -r requirements.txt
python -m spacy download en_core_web_sm
```

### 2. Gmail API Setup
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select existing one
3. Enable the Gmail API
4. Create OAuth 2.0 credentials
5. Download the credentials file and save as `credentials.json` in the project folder

### 3. AI API Setup (Optional but Recommended)
1. Get a free API key from [Groq](https://console.groq.com/)
2. Set the environment variable:
   ```bash
   # Windows
   set GROQ_API_KEY=your_api_key_here
   
   # Linux/Mac
   export GROQ_API_KEY=your_api_key_here
   ```

### 4. Run the System
```bash
python gmail.py
```

## 📋 How It Works

1. **Email Fetching**: Connects to Gmail and retrieves recent emails
2. **NLP Processing**: Analyzes email content using advanced natural language processing
3. **Task Extraction**: Identifies tasks, assignments, and deadlines
4. **Database Storage**: Saves all tasks with metadata to SQLite database
5. **Reminder Scheduling**: Automatically schedules reminders based on deadlines and priority
6. **Notification System**: Sends desktop notifications when reminders are due
7. **Excel Export**: Creates comprehensive reports with all extracted data

## 📊 Output Files

- `email_tasks_schedule.xlsx` - Detailed Excel report with:
  - Email summaries and analysis
  - Extracted tasks with assignments and deadlines
  - Priority levels and urgency scores
- `task_scheduler.db` - SQLite database containing:
  - All tasks with full metadata
  - Scheduled reminders
  - Task status tracking

## 🎯 Task Detection Examples

The system can detect various types of tasks:

- **Direct assignments**: "Please complete the report by Friday"
- **Action items**: "Need to schedule a meeting with the team"
- **Deadlines**: "Submit the proposal by March 15th"
- **Follow-ups**: "Let me know your thoughts on the project"
- **Meeting requests**: "Can we schedule a call tomorrow?"

## ⚙️ Advanced Configuration

### Priority Levels
- **High**: Contains urgent keywords (urgent, asap, emergency)
- **Medium**: Has deadlines or important markers
- **Low**: General follow-ups or informational

### Reminder Schedule
- **High Priority**: 3 days, 1 day, and 1 hour before deadline
- **Medium Priority**: 2 days and morning of deadline
- **Low Priority**: Morning of deadline only

## 🛠️ Troubleshooting

### Common Issues

1. **"Invalid API Key" Error**
   - Make sure GROQ_API_KEY is set correctly
   - Get a valid API key from console.groq.com
   - The system will still work without it using local NLP

2. **Gmail Authentication Issues**
   - Ensure credentials.json is in the correct location
   - Make sure Gmail API is enabled in Google Cloud Console
   - Delete token.json and re-authenticate if needed

3. **spaCy Model Not Found**
   - Run: `python -m spacy download en_core_web_sm`
   - The system will fall back to NLTK if spaCy is unavailable

4. **Notification Issues**
   - Install plyer: `pip install plyer`
   - On Linux, may need additional packages for notifications

## 📦 Dependencies

- **Gmail API**: google-auth-oauthlib, google-api-python-client
- **NLP Processing**: nltk, spacy, textblob
- **Data Handling**: openpyxl, sqlite3, pandas
- **Scheduling**: schedule, plyer
- **Date Processing**: python-dateutil

## 🔒 Privacy & Security

- All data is processed locally on your machine
- Gmail credentials are stored securely using Google's OAuth2
- No email content is sent to external services (except optional AI summarization)
- Task database is stored locally in SQLite format

## 🚧 Future Enhancements

- Web dashboard for task management
- Integration with calendar applications
- Email auto-replies for task confirmations
- Machine learning for improved task detection
- Team collaboration features

## 📄 License

This project is open-source. Feel free to modify and distribute according to your needs.

---

**Happy Task Managing! 📧✅**