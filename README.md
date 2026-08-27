# 📝 To-Do List Application

A modern, feature-rich to-do list application with local storage functionality. Stay organized and boost your productivity!

## Features

✨ **Core Features**
- ✅ Add, complete, and delete tasks
- 📊 Real-time statistics (total, active, completed)
- 🎨 Beautiful, modern UI with animations
- 💾 Persistent local storage
- 🔄 Filter tasks (All, Active, Completed)
- 🗑️ Bulk clear completed tasks

📤 **Import/Export**
- 📥 Export tasks as JSON file
- 📦 Import tasks from JSON file
- 🔄 Backup and restore your tasks

📱 **Responsive Design**
- ✅ Mobile-friendly interface
- ✅ Touch-optimized buttons
- ✅ Works on all screen sizes

## Installation

1. Clone the repository:
```bash
git clone https://github.com/0pointshaka/todo-list-app.git
cd todo-list-app
```

2. Open `index.html` in your web browser:
```bash
# Using Python
python -m http.server 8000

# Or using Node.js
npx http-server

# Or simply open the file
open index.html
```

## Usage

### Adding Tasks
1. Type your task in the input field
2. Press Enter or click "Add Task" button
3. Task appears at the top of your list

### Managing Tasks
- **Mark Complete**: Click the checkbox to toggle task status
- **Delete**: Click the "Delete" button on any task
- **Filter**: Use the filter buttons to view All, Active, or Completed tasks
- **Clear Completed**: Click "Clear Completed" to remove all completed tasks

### Import/Export
- **Export**: Click "Export Tasks" to download your tasks as a JSON file
- **Import**: Click "Import Tasks" to load tasks from a previously exported file

## Local Storage

All your tasks are automatically saved to your browser's local storage. This means:
- ✅ Tasks persist even after closing the browser
- ✅ No account or server required
- ✅ Your data stays on your device
- ⚠️ Clearing browser data will delete your tasks

### Local Storage Details
- **Storage Key**: `todos`
- **Storage Type**: Browser's localStorage API
- **Typical Limit**: 5-10MB per domain
- **Persistence**: Until manually cleared

## Data Structure

Each task is stored as a JSON object:
```json
{
  "id": 1234567890,
  "text": "Buy groceries",
  "completed": false,
  "createdAt": "2024-01-15T10:30:00.000Z",
  "priority": "medium"
}
```

## Browser Support

- ✅ Chrome/Chromium (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## Technologies Used

- **HTML5** - Structure and semantic markup
- **CSS3** - Styling with gradients and animations
- **JavaScript (Vanilla)** - No dependencies required
- **LocalStorage API** - Data persistence
- **FileReader API** - Import/Export functionality

## File Structure

```
todo-list-app/
├── index.html      # Main HTML file
├── styles.css      # Styling and animations
├── app.js          # Application logic
└── README.md       # Documentation
```

## Tips for Best Usage

💡 **Organization**
- Keep task descriptions clear and concise
- Use the filter feature to focus on active tasks
- Regularly clear completed tasks to maintain focus

💾 **Data Backup**
- Regularly export your tasks as backup
- Store exported JSON files securely
- Import tasks on a new device or browser

🚀 **Productivity**
- Break large tasks into smaller subtasks
- Review completed tasks regularly
- Use the statistics to track progress

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Enter` | Add task (when input is focused) |
| `Click checkbox` | Toggle task completion |

## Future Enhancements

🚀 Potential features to add:
- Task priorities (High, Medium, Low)
- Due dates and reminders
- Task categories/tags
- Dark mode theme
- Cloud sync (Firebase/Supabase)
- Recurring tasks
- Time tracking

## Troubleshooting

### Tasks not saving?
- Check if localStorage is enabled in your browser
- Clear browser cache and try again
- Check browser's console for errors

### Can't import tasks?
- Ensure the JSON file is valid
- Check file format matches exported format
- Try exporting and importing a test file

### Tasks disappeared?
- Clearing browser data/cookies also clears localStorage
- Use "Export Tasks" to backup important tasks
- Browser storage is device and browser-specific

## License

MIT License - Feel free to use this project for personal or commercial use.

## Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests

## Support

If you encounter any issues, please:
1. Check the troubleshooting section
2. Review your browser's console for errors
3. Open an issue on GitHub

---

**Made with ❤️ for productivity lovers**
