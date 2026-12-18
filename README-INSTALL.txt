HERZ YACHT MODELS — PHOTO FRAME PACKAGE
=======================================

IMPORTANT: This package is ONLY for:
https://herz-routes.github.io/Yacht-models-herz-routes/

It does NOT modify Herz Routes (the motorcycle / tours website).

WHAT IS INCLUDED
----------------
assets/yachts/azimut-grande-25m.webp
assets/yachts/azimut-magellano-60.webp
assets/yachts/azimut-atlantis-50.webp
css/yacht-images.css
js/yacht-images.js

The three image files are cropped from the three images attached in the latest message. The yacht name for the third image is identified as Azimut Atlantis 50 because that is the only remaining unnamed yacht in the current five-listing website.

TWO PHOTOS STILL MISSING
------------------------
The current chat attachment set did not include the earlier image files for:
- 2022 Azimut 32M
- Sanlorenzo SL62

The script therefore creates clearly marked photo frames for those two listings. When the original photos are available, add them to assets/yachts/ using these exact filenames:
- azimut-32m.webp
- sanlorenzo-sl62.webp

Then edit js/yacht-images.js and change the corresponding file values from null to those filenames. Do not use generated substitutes.

INSTALL IN GITHUB
-----------------
1. Open the GitHub repository Yacht-models-herz-routes (branch: main).
2. Upload the folders from this ZIP into the repository root, preserving the folder structure: assets/, css/, js/.
3. Open index.html and add this line inside <head>, before </head>:
   <link rel="stylesheet" href="css/yacht-images.css">
4. Add this line immediately before </body>:
   <script src="js/yacht-images.js" defer></script>
5. Commit the changes to main. GitHub Pages will publish the updated page.

The script matches the existing yacht headings and inserts a 16:9 image frame at the top of each matching yacht card. Existing listing details, prices, WhatsApp links and PDF links remain unchanged.
