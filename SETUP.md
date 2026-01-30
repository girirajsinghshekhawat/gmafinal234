# Development Setup Guide

## Quick Start

### 1. Install Git (if not already installed)
Download from: https://git-scm.com/download/win

### 2. Clone the Repository
```bash
git clone <your-repo-url>
cd gmafinal234
```

### 3. Start Development Server

**Option A: Using NPM (Recommended)**
```bash
npm start
```
This will start a server at http://localhost:8000

**Option B: Using Python**
```bash
python -m http.server 8000
```

**Option C: Using VS Code Live Server**
- Install "Live Server" extension
- Right-click `index.html` → "Open with Live Server"

## Project Configuration Files

### `.gitignore`
Prevents unnecessary files from being tracked:
- `node_modules/`
- Build outputs
- IDE files
- OS-specific files
- Temporary files
- Archive: `GMAfishstick34322-main.zip`

### `.gitattributes`
Ensures consistent line endings across different operating systems.

### `package.json`
- Run `npm start` for quick dev server
- No dependencies needed (pure static site)

## Git Workflow

### Initial Setup (Already Done)
```bash
git init
git config user.name "Your Name"
git config user.email "your.email@example.com"
```

### Daily Workflow
```bash
# Check status
git status

# Add changes
git add .

# Commit changes
git commit -m "Description of changes"

# Push to remote (if configured)
git push origin main
```

### Useful Git Commands
```bash
# View commit history
git log --oneline

# Create a new branch
git checkout -b feature/new-feature

# Switch branches
git checkout main

# View changes
git diff

# Undo uncommitted changes
git checkout -- filename
```

## File Cleanup Recommendations

### Files to Consider Removing:
1. `GMAfishstick34322-main.zip` - Archive file (already in .gitignore)
2. `5483f980-b0c3-462d-b76b-bb2ff0aef4ac.html` - Appears to be a temporary file
3. `READ.md` - Empty file, can be deleted

### To remove files from Git:
```bash
# Remove file from Git but keep locally
git rm --cached filename

# Remove file from Git and locally
git rm filename

# Commit the removal
git commit -m "Remove unnecessary files"
```

## Optimization Tips

### 1. Image Optimization
- Use WebP format for better compression
- Compress PNG/JPG images before adding
- Consider using lazy loading for images

### 2. CSS Optimization
- Minify CSS files for production
- Combine multiple CSS files if possible
- Remove unused CSS rules

### 3. JavaScript Optimization
- Minify JS files
- Use async/defer for script loading
- Combine scripts where appropriate

### 4. Performance
- Enable gzip compression on server
- Use CDN for static assets
- Implement browser caching

## Deployment Checklist

- [ ] Update contact information (phone, email)
- [ ] Update WhatsApp number
- [ ] Configure Google Analytics ID
- [ ] Test all links and forms
- [ ] Optimize images
- [ ] Minify CSS/JS for production
- [ ] Test on multiple browsers
- [ ] Test responsive design on mobile
- [ ] Remove development files
- [ ] Update CNAME if using custom domain
- [ ] Enable HTTPS

## Environment-Specific Settings

### Development
- Use local server
- Keep source maps
- Detailed error messages

### Production
- Minified files
- Remove console.logs
- Enable compression
- Set up proper caching headers

## Troubleshooting

### Issue: Git not initialized
```bash
cd /path/to/gmafinal234
git init
```

### Issue: Line ending warnings
- Already handled by `.gitattributes`
- Run: `git config core.autocrlf true` (Windows)

### Issue: Large files in Git
- Add to `.gitignore`
- Remove from Git: `git rm --cached filename`

## Additional Resources

- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Markdown Guide](https://www.markdownguide.org/)
- [Web Performance Best Practices](https://web.dev/fast/)

---

**Setup completed on:** January 31, 2026
