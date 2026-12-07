KARNATAKA HERITAGE PORTAL — PROTOTYPE
======================================

WHAT IS INCLUDED
- Home page
- Explore page with search and category filter
- Category browsing
- Individual heritage detail pages with history and significance
- About page
- Responsive layout for laptop and mobile

TECHNOLOGY
- HTML: page structure
- CSS: layout, colours, typography and responsive design
- JavaScript: page navigation, sample data, search and filtering

HOW TO RUN (EASIEST)
1. Extract this ZIP file.
2. Open the extracted "karnataka-heritage-portal" folder in VS Code.
3. Open index.html.
4. If you have the VS Code Live Server extension:
   - Right-click index.html
   - Select "Open with Live Server"
5. Otherwise, double-click index.html to open it in your browser.
   Internet is needed for the remote photographs and Google Fonts.

IMPORTANT FOR YOUR PRESENTATION
This is a FRONTEND PROTOTYPE. It currently uses sample records stored in script.js.
It does NOT yet have a Flask backend, MySQL connection, login, or admin dashboard.
Do not claim those features are implemented. You can explain that database integration
is planned for the full version.

HOW THE CODE WORKS
- index.html: starting page and shared header/footer.
- style.css: all visual styling.
- script.js: sample heritage data and interactions.
  * heritage[] stores the sample site information.
  * card() creates a heritage card.
  * showExplore() displays records and applies search/filter.
  * showDetail() displays a selected site's full story.
  * showCategories() and showAbout() display those sections.

CONTENT NOTE
The descriptions are short educational summaries for a prototype. Verify and expand
all facts before public release. Reference links are included in each detail page.
Photographs load from remote image URLs; if an image URL fails, a coloured fallback
area is shown. Replace image URLs with verified, properly licensed photographs
before final publication and provide attribution where required.

SUGGESTED NEXT IMPROVEMENTS FOR THE FULL PROJECT
- Flask backend and MySQL database
- Admin login and content management
- More heritage places, essays, photographs and source metadata
- Image upload and copyright/attribution management
