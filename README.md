# cataloguethisweek.com Blog

This repository contains the static HTML and CSS files for the cataloguethisweek.com blog. The site is designed to be lightweight, SEO-friendly, and fully responsive without relying on any JavaScript.

## Project Overview

The goal of this project is to create a simple, clean, and informative blog to support the main website, cataloguethisweek.com. It provides valuable content to users about saving money and finding the best supermarket deals, while also improving the site's SEO through targeted keywords and internal linking.

### Design & Tone Choices

Based on the project requirements, the following random selections were made:

*   **Language:** English (US)
*   **Theme:** Minimalist Clean
*   **Font:** Inter (Sans-Serif)
*   **Tone of Voice:** Informative & Straightforward

### Technical Specifications

*   **Frameworks:** None. Pure HTML5 and CSS3.
*   **Styling:** A single `styles.css` file contains all the styling rules.
*   **Responsiveness:** The layout is built using CSS Flexbox and Grid, with media queries for mobile, tablet, and desktop screens.
*   **Dependencies:** None. The only external resource is the "Inter" font fetched from Google Fonts.

## File Structure

The project is organized into a flat structure for simplicity:

```
/
├── index.html                # Homepage
├── offers.html               # Offers landing page
├── about.html                # About Us page
├── contact.html              # Contact page
├── styles.css                # All CSS styles
├── article-aldi-usa.html     # Sample article 1
├── article-woolworths-za.html# Sample article 2
├── article-tesco-uk.html     # Sample article 3
└── README.md                 # This file
```

### Adding New Articles

To add a new blog article, follow these steps:

1.  Create a new HTML file (e.g., `article-new-topic.html`).
2.  Copy the entire content from one of the existing article files (e.g., `article-aldi-usa.html`) into the new file. This will serve as a template.
3.  Update the `<title>` and `<meta>` tags in the `<head>` section to match the new article's content.
4.  Change the `<h1>` to the new article's title.
5.  Update the article metadata (publish date, category).
6.  Replace the main article content with your new text, ensuring to use semantic headings (`<h2>`, `<h3>`).
7.  Update the "Related Articles" links in the sidebar if necessary.
8.  Go to `index.html` and add a new article preview card in the "Latest Articles" section, linking to your new file.
