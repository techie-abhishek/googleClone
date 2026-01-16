# Google UI Clone

A pixel-perfect Google search interface clone built with React and Vite, featuring a responsive design and comprehensive search functionality.

## 🚀 Features

### Homepage
- **Authentic Google Logo** - Colored letter-by-letter recreation
- **Interactive Search Bar** - Complete with search/clear/voice/camera icons
- **Google Search & I'm Feeling Lucky buttons**
- **Multi-language support links**
- **Responsive header** with Gmail, Images, Apps menu, and profile
- **Footer** with country info and navigation links

### Search Results Page
- **Compact header** with small logo and search functionality
- **Search navigation tabs** (All, Images, Videos, News, etc.)
- **Realistic search results** with URLs, titles, and descriptions
- **Search statistics** showing result count and time
- **Pagination** with Google-style numbered pages
- **Dummy data** for multiple search queries

### Technical Features
- **React Router** for seamless navigation
- **Responsive design** optimized for mobile, tablet, and desktop
- **CSS animations** and hover effects
- **Search query handling** with URL parameters
- **Component-based architecture**

## 🛠️ Technologies Used

- **React 18** - Modern React with hooks
- **Vite** - Fast build tool and dev server
- **React Router DOM** - Client-side routing
- **CSS3** - Custom styling with flexbox and grid
- **ESLint** - Code quality and consistency

## 📁 Project Structure

```
src/
├── components/
│   ├── Homepage.jsx & .css          # Main landing page
│   ├── SearchResults.jsx & .css     # Search results display
│   ├── Header.jsx & .css            # Homepage header
│   ├── SearchHeader.jsx & .css      # Search page header
│   ├── GoogleLogo.jsx & .css        # Google logo component
│   ├── SearchBar.jsx & .css         # Search input component
│   ├── SearchResult.jsx & .css      # Individual result item
│   ├── SearchNavigation.jsx & .css  # Search tabs navigation
│   └── Footer.jsx & .css            # Homepage footer
├── App.jsx                          # Main app with routing
├── main.jsx                         # React app entry point
└── index.css                        # Global styles
```

## 🚀 Getting Started

### Prerequisites
- Node.js (version 16 or higher)
- npm or yarn package manager

### Installation

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start development server:**
   ```bash
   npm run dev
   ```

3. **Open your browser:**
   Navigate to `http://localhost:3000`

### Build for Production

```bash
npm run build
npm run preview
```

## 🎯 Usage

### Homepage
1. Enter a search query in the search bar
2. Click "Google Search" or press Enter
3. Or click "I'm Feeling Lucky" for a random search

### Search Results
1. View results with realistic formatting
2. Use navigation tabs to switch between result types
3. Navigate between pages using pagination
4. Search again using the header search bar

### Supported Search Queries
The app includes dummy data for:
- "React development"
- "JavaScript tutorials" 
- "Web development"
- Any other query (generates generic results)

## 📱 Responsive Design

- **Desktop** (1200px+): Full feature set with sidebar navigation
- **Tablet** (768px-1199px): Optimized layout with adjusted spacing
- **Mobile** (320px-767px): Compact design with touch-friendly controls

## 🎨 Design Accuracy

The clone replicates Google's design including:
- Exact color schemes (#4285f4, #ea4335, #fbbc05, #34a853)
- Typography (Arial, sans-serif)
- Spacing and proportions
- Interactive states and animations
- Icon styles and positioning

## 🚀 Deployment

This project can be deployed to any static hosting service:

- **Vercel**: `vercel --prod`
- **Netlify**: Drag and drop the `dist` folder
- **GitHub Pages**: Use `gh-pages` package

## 🤝 Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is for educational purposes only. Google and the Google logo are trademarks of Google Inc.

## 🔗 Demo

Visit the live demo: [Google Clone Demo](https://your-deployment-url.com)

## 📸 Screenshots

### Homepage
![Homepage](./screenshots/homepage.png)

### Search Results
![Search Results](./screenshots/search-results.png)

---

**Note**: This is a clone created for educational purposes. All Google trademarks belong to Google Inc.