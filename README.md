# Little Lotus Mother and Child Hospital – website theme 4

19 pages, plain HTML/CSS/JS. No build step.

## Set up for a hospital
1. Edit `js/config.js`: name, phone, WhatsApp number (country code, no +), email, address, Google Maps embed link.
2. Find and replace "Little Lotus Mother and Child Hospital" with the hospital name (page titles and footer).
3. Replace sample doctors, departments, prices, photos and testimonials with real details. Doctor photos are stock samples.
4. Replace `https://www.example.com/` in `sitemap.xml`, `robots.txt` and the JSON-LD block in `index.html` with the live domain.
5. Upload the folder to any static host (GitHub Pages, Netlify, shared hosting).

## Notes
- Booking forms open WhatsApp with a ready message. The hospital confirms slots manually. Online payments, patient login and live slot availability need a backend.
- Photos load from Unsplash links. Download and host the hospital's own photos before going live.
- Show accreditations, insurers and reviews only if they are genuine.
