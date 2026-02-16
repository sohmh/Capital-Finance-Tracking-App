# CAPITAL

A minimalist finance tracking application with a clean black & white interface, built as a single-page HTML app optimized for mobile devices.

![Version](https://img.shields.io/badge/version-1.0.0-white.svg)
![License](https://img.shields.io/badge/license-MIT-white.svg)
![Mobile](https://img.shields.io/badge/platform-mobile-white.svg)

## Features

### 💰 Transaction Management
- **Dual Transaction Types**: Track both income (green) and expenses (red)
- **Custom Categories**: Create and manage unlimited custom categories
- **Transaction Notes**: Add optional notes to each transaction for context
- **Transaction History**: View all transactions with timestamps and details
- **Quick Delete**: Remove transactions with a single tap

### 📊 Analytics Dashboard
- **Multiple Timeframes**: View spending patterns across daily, weekly, monthly, and yearly periods
- **Visual Charts**: Interactive line charts showing income vs expenses over time
- **Category Breakdown**: Pie chart visualization of spending by category
- **Responsive Graphs**: All charts powered by Chart.js for smooth performance

### 🔮 Predictions
- **Spending Rate Analysis**: Track daily average spending and saving rates
- **Future Projections**: See predicted balance for 30 and 90 days ahead
- **Spending Forecasts**: Monthly and yearly spending projections based on current patterns
- **Balance Projection Chart**: Visual representation of expected balance over 90 days

### 💳 Budget Management
- **Monthly Budget Setting**: Set a monthly spending budget
- **Automatic Breakdown**: Automatically calculates weekly and daily budgets
- **Real-time Tracking**: Monitor current spending against budget limits
- **Usage Percentages**: See exactly how much of each budget period you've used
- **Smart Warnings**: Get alerts at 75%, 90%, and 100% of budget thresholds
- **Color Coding**: Visual indicators (white → orange → red) for budget status

### ⚙️ Additional Features
- **Initial Capital Setup**: Set your starting balance on first use
- **Local Storage**: All data persists locally in your browser
- **Offline Capable**: Works completely offline after initial load
- **Mobile Optimized**: Touch-friendly interface designed for mobile devices
- **No Dependencies**: Single HTML file with no backend required

## Tech Stack

- **Frontend**: Pure HTML5, CSS3, JavaScript (ES6+)
- **Charts**: Chart.js v4.x
- **Font**: IBM Plex Mono
- **Storage**: localStorage API
- **Design**: Mobile-first responsive design

## Installation

### Option 1: Direct Use
1. Download `finance-tracker.html`
2. Open in any modern web browser
3. Start tracking your finances!

### Option 2: Convert to Android APK
1. Install [Capacitor](https://capacitorjs.com/)
2. Create a new project
3. Add the HTML file to the www/public directory
4. Build for Android:
```bash
# Using Capacitor
npx cap add android
npx cap sync
npx cap open android
```

### Option 3: Progressive Web App
1. Host the HTML file on any web server
2. Add a service worker for offline support
3. Install as PWA on mobile devices

## Usage

### First Time Setup
1. Open the app
2. Enter your current account balance
3. Click "Set Capital"

### Adding Transactions
1. Go to the **Transactions** tab
2. Select transaction type (Income/Expense)
3. Enter amount and category
4. Add optional note
5. Click "Add Transaction"

### Setting a Budget
1. Go to the **Budget** tab
2. Enter your monthly budget amount
3. Click "Set Budget"
4. Monitor your spending against budget limits

### Viewing Analytics
1. Go to the **Analytics** tab
2. Switch between Daily/Weekly/Monthly/Yearly views
3. Analyze spending patterns and category breakdowns

### Managing Categories
1. Go to the **Categories** tab
2. Enter new category name
3. Click "Add Category"
4. Remove categories by clicking the × button

## Color Scheme

The app uses a strict black & white color scheme with only two accent colors:

- **Background**: Pure black (#000000)
- **Cards**: Dark gray (#0a0a0a)
- **Text**: White (#ffffff) / Gray (#888888)
- **Income**: Bright green (#00ff00)
- **Expenses**: Bright red (#ff0000)

## Data Storage

All data is stored locally using the browser's localStorage API:

```javascript
{
  "transactions": [...],      // Array of transaction objects
  "categories": [...],        // Array of category names
  "initialCapital": 0.00,    // Starting balance
  "monthlyBudget": 0.00      // Monthly budget amount
}
```

### Data Structure

**Transaction Object:**
```javascript
{
  id: 1234567890,           // Timestamp ID
  type: "income",           // "income" or "expense"
  amount: 5000.00,          // Number
  category: "Salary",       // String
  note: "Monthly salary",   // String (optional)
  date: "2024-02-16T..."   // ISO date string
}
```

## Browser Support

- ✅ Chrome/Edge (v90+)
- ✅ Safari (v14+)
- ✅ Firefox (v88+)
- ✅ Samsung Internet (v14+)
- ✅ Any modern mobile browser

## Privacy & Security

- **100% Local**: All data stays on your device
- **No Tracking**: No analytics, no cookies, no external requests
- **No Account Required**: No sign-up, no email, no passwords
- **Offline First**: Works completely without internet
- **Open Source**: Full code transparency

## Known Limitations

- Data is tied to browser storage (clearing browser data deletes all records)
- No cloud sync between devices
- No data export/import (yet)
- No multi-currency support
- Charts require Chart.js CDN (needs internet for first load)

## Contributing

Contributions are welcome! Feel free to:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

Please ensure:
- Code follows the existing style (IBM Plex Mono font, black/white/red/green only)
- Mobile-first approach maintained
- No external dependencies added without discussion
- All features work offline

## License

MIT License - feel free to use, modify, and distribute as needed.

## Credits

- **Font**: [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) by IBM
- **Charts**: [Chart.js](https://www.chartjs.org/) by Chart.js Contributors
- **Design**: Minimalist financial tracking inspired by terminal interfaces

## Support

For issues, questions, or suggestions:
- Open an issue on GitHub
- Check existing issues for solutions
- Contribute fixes via pull requests


*No servers. No accounts. No complexity. Just your money, tracked your way.*
