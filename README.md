# Smart Campus Navigator — Emerson University Multan

Complete project bundle for **Emerson University Multan**, updated with Neelam's verified department and floor-wise records (Chemistry, Biological & Environmental Sciences, and Bioscience and Technology) along with all frontend files, data records, C++ server code, and all 19 `images/*.jpg` files.

## Folder & File Structure

- `index.html` — Main page layout, navigation, route & Google Maps view, searchable/filterable location directory, facilities section, and About section.
- `style.css` — Responsive styles for desktop, tablet, and mobile screens.
- `script.js` — Interactive route selection, search, category filtering, and fallback campus data so everything works reliably on GitHub Pages.
- `campus_data.json` — Structured data for 22 campus locations (including Chemistry, Biological & Environmental Sciences, and Bioscience & Technology) and 8 student/academic facilities.
- `images/` — All 19 required `.jpg` campus image files.
- `backend/navigator.cpp` — Simple C++ HTTP server (`httplib.h`) on port `8080` serving `/` and `/api/locations`.

## GitHub & GitHub Pages Setup

1. Extract the ZIP archive completely.
2. Upload `index.html`, `style.css`, `script.js`, `campus_data.json`, `README.md`, the `backend/` folder, and the `images/` folder (with all 19 `.jpg` files inside `images/`) to the root of your repository.
3. In **Settings -> Pages**, confirm the source branch is `main` and folder is `/ (root)`.
