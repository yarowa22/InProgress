# Maintenance Document

## Purpose

This document explains how the website can be maintained and updated in the future.

## File Structure

| File | Purpose |
|---|---|
| `index.html` | Homepage |
| `overview.html` | Project overview and summary table |
| `neuron.html` | Neuron project documentation |
| `language.html` | Language detector documentation |
| `digits.html` | Digit analyzer documentation |
| `styles.css` | Shared stylesheet for all pages |
| `README.md` | Project summary for GitHub |
| `planning.md` | Planning and design decisions |
| `testing.md` | Testing evidence |
| `maintenance.md` | This file — maintenance instructions |

## How to Update the Website

### Adding a New Project Page

1. Create a new HTML file (e.g. `markov.html`)
2. Copy the header and footer structure from an existing page
3. Add the new file to the `<nav>` list on every page
4. Add a new card linking to it on `index.html`
5. Add a new row for it in the summary table on `overview.html`

### Updating Styles

- Open `styles.css`
- Edit the CSS custom properties at the top of the file to change colours or spacing
- Check all pages after making changes — all pages share the same stylesheet

### Updating Project Content

- Open the relevant HTML page
- Update the text, tables, or code example
- Save and reload in the browser
- Check that formatting still looks correct

### Updating the Navigation

- Open every HTML file
- Find the `<nav>` section
- Add, remove, or rename the link
- Make sure the `class="active"` is on the correct link for each page

### Hosting on GitHub Pages

- Push all files to the GitHub repository
- Go to the repository settings
- Under Pages, set the source to the main branch
- The site will be available at `https://yarowa22.github.io/MY_Actual_Partfolio_page_in_progress/`

## Future Improvements

- Add screenshots from notebooks as images on project pages
- Add more project pages as new coursework is completed
- Include diagrams or charts to explain neural network architecture
- Improve accessibility with more ARIA labels
- Add a contact form to the contact page

## Maintenance Notes

Using one shared stylesheet makes the website easier to maintain. Reusing the same page structure also makes updates faster and keeps the site consistent. Any change to the navigation must be made on every page because there is no server-side templating.