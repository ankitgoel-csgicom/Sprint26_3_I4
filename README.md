# Sprint Report - CEI.APAC1 26.3 I4

An interactive, modern sprint report webpage with beautiful UI and animations.

## 📁 Project Structure

```
├── index.html                              # Main HTML file
├── styles.css                              # All CSS styles and animations
├── script.js                               # JavaScript functionality
├── ASC.png                                 # ASC Logo (header)
├── Burndown26.3.I4.png                    # Burndown chart image
├── Velocity26.3.I4.png                    # Velocity chart image
├── ItemsMoved26.3.I4.png                  # Items moved grid image
├── AIStatsAdoptionScore26.3.I4.png        # AI adoption score
├── TeamLeaderBoardYTD26.3.I4.png          # Team leaderboard YTD
├── TeamLeaderBoardCurrentMonth26.3.I4.png # Team leaderboard current month
└── README.md                               # This file
```

## 🚀 Deploying to GitHub Pages

### Method 1: Using GitHub Web Interface

1. **Create a new repository on GitHub**
   - Go to [GitHub](https://github.com) and sign in
   - Click the "+" icon in the top right and select "New repository"
   - Name your repository (e.g., `sprint-report-cei-apac1`)
   - Make it Public
   - Don't initialize with README (we already have files)
   - Click "Create repository"

2. **Upload your files**
   - On the repository page, click "uploading an existing file"
   - Drag and drop these files:
     - `index.html`
     - `styles.css`
     - `script.js`
     - `README.md`
     - `ASC.png`
     - `Burndown26.3.I4.png`
     - `Velocity26.3.I4.png`
     - `ItemsMoved26.3.I4.png`
     - `AIStatsAdoptionScore26.3.I4.png`
     - `TeamLeaderBoardYTD26.3.I4.png`
     - `TeamLeaderBoardCurrentMonth26.3.I4.png`
   - Click "Commit changes"

3. **Enable GitHub Pages**
   - Go to your repository Settings
   - Scroll down to "Pages" in the left sidebar
   - Under "Source", select "Deploy from a branch"
   - Select branch: `main` (or `master`)
   - Select folder: `/ (root)`
   - Click "Save"

4. **Access your site**
   - Wait 1-2 minutes for deployment
   - Your site will be available at: `https://yourusername.github.io/sprint-report-cei-apac1/`

### Method 2: Using Git Command Line

1. **Initialize git repository**
   ```bash
   git init
   git add index.html styles.css script.js README.md ASC.png Burndown26.3.I4.png Velocity26.3.I4.png ItemsMoved26.3.I4.png AIStatsAdoptionScore26.3.I4.png TeamLeaderBoardYTD26.3.I4.png TeamLeaderBoardCurrentMonth26.3.I4.png
   git commit -m "Initial commit: Sprint Report CEI.APAC1 26.3 I4"
   ```

2. **Connect to GitHub**
   ```bash
   git remote add origin https://github.com/yourusername/sprint-report-cei-apac1.git
   git branch -M main
   git push -u origin main
   ```

3. **Enable GitHub Pages** (follow step 3 from Method 1)

## ✨ Features

### 7 Interactive Slides:
1. **📊 Sprint Stats** - Perfect sprint: 45/45 story points delivered (100%)
2. **📈 Burndown Chart** - Azure DevOps custom burndown visualization
3. **⚡ Velocity Chart** - Complete 26.3 sprint overview (I1-I4) with trends
4. **🔄 Items Moved** - Items transferred to other teams
5. **🐛 Major Issues** - 14 bugs/incidents resolved
6. **🤖 AI Corner** - AI adoption statistics with 3 detailed charts
7. **🏆 Wall of Fame** - Team recognition with 11 kudos cards

### Key Features:
- ✨ Beautiful gradient animations
- 📱 Fully responsive design
- ⌨️ Keyboard navigation (Arrow keys)
- 🎨 Modern UI with hover effects
- 🚀 Fast loading and smooth transitions
- 📊 Embedded sprint charts and metrics
- 🖼️ ASC logo in header
- 🤖 AI Corner with adoption statistics

## 🎮 Usage

### Navigation:
- Click the navigation buttons at the top
- Use **Arrow Left/Right** keys to navigate between slides
- Scroll to view more content on each slide
- All sprint data, charts, and images are embedded and ready to view

## 🛠️ Customization

### To modify the content:
1. Edit `index.html` for content changes
2. Edit `styles.css` for styling changes
3. Edit `script.js` for functionality changes

### To change colors:
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #2563eb;
    --secondary-color: #7c3aed;
    /* ... more variables */
}
```

## 📊 Sprint Information

- **Sprint**: CEI.APAC1 – 26.3 I4
- **Period**: 11/June/26 - 24/June/26
- **Commitment**: 45 Story Points
- **Delivered**: 45 Story Points
- **Success Rate**: 100% (Perfect Sprint!)
- **Bugs Fixed**: 13
- **Incidents Resolved**: 1

## 🌟 Team Achievements

### Development Excellence
- **Pavan** - Led Feature 828023 (Final Invoice Generation) to RC4 timeline
- **Gargi** - Led Feature 833802 (Payment Transfer) & solutioned Feature 828508
- **Raj** - Solutioned Feature 1161508 & resolved 4 major issues
- **Ambika** - Delivered Fiber box feature & excellent defect triaging
- **Harshita** - E2E testing for Fiber feature 828513
- **Parthiban** - E2E testing for Invoice Generation feature
- **Manish** - POC for business queries

### Team Collaboration
- QA team - Outstanding defect triaging support
- QA team - Exceptional flexibility with context switching

### AI Adoption
- Team adoption scores tracked
- Leaderboard statistics (YTD and Current Month)
- Continuous improvement in AI tool usage

## 📝 Sprint Progression

The 26.3 release showed remarkable team resilience:
- **I1**: Challenged by spikes and team OOO (-23.8%)
- **I2**: Complex feature work with solution changes (-21.43%)
- **I3**: Recovery phase with positive momentum (+12.9%)
- **I4**: Perfect execution! 100% delivery at +25% above plan

## 📝 License

This project is created for internal sprint reporting purposes.

## 🤝 Support

For any issues or questions, please contact your team lead.

---

Made with ❤️ using HTML, CSS, and JavaScript
