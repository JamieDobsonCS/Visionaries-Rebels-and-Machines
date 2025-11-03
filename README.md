# Visionaries-Rebels-and-Machines
A playground to test demo apps and Claude Code.

## Simple Poll Widget for Substack

A beautiful, interactive poll widget that you can embed in your Substack posts.

### Features

- Clean, modern design
- Interactive voting system
- Real-time results visualization
- Mobile-responsive
- Self-contained (no external dependencies)

### How to Test Locally

1. Open `index.html` in your web browser
2. Click on an option to select it
3. Click "Cast Your Vote" to see results
4. Click "Try Again" to reset the poll

### How to Use with Substack

#### Option 1: Host and Embed (Recommended)

1. **Host the file:**
   - Upload `index.html` to a web hosting service (GitHub Pages, Netlify, Vercel, etc.)
   - Get the public URL of your hosted file

2. **Embed in Substack:**
   - In your Substack post editor, type `/embed`
   - Paste the URL of your hosted HTML file
   - Substack will create an iframe embed

#### Option 2: GitHub Pages (Free Hosting)

1. Push this repository to GitHub
2. Go to repository Settings > Pages
3. Enable GitHub Pages from the main branch
4. Your poll will be available at: `https://[username].github.io/[repo-name]/`
5. Use that URL in Substack's embed feature

### Customization

You can easily customize the poll by editing `index.html`:

- **Question:** Change the text in the `.question` div
- **Options:** Modify the `.option` divs with your own choices
- **Colors:** Update the gradient colors in the CSS
- **Initial votes:** Modify the `votes` object in the JavaScript

### Notes

- Votes are stored locally in this demo (they reset on page reload)
- For persistent voting, you'd need to connect to a backend service
- The widget is fully self-contained and mobile-responsive
- Substack restricts JavaScript in direct HTML embeds, so hosting and iframe embedding is the best approach
