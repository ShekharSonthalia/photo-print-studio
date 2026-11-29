# Photo Print Studio

Photo Print Studio is a free, browser-based tool for arranging digital photos into print-ready A4 sheets. Crop and edit photos individually, choose print sizes and orientations, preview the sheets, and download a PDF for printing.

**Use the app:** [Open Photo Print Studio](https://shekharsonthalia.github.io/photo-print-studio/)

## Features

- Add multiple photos at once by browsing or dragging files into the app.
- Choose from instant-photo style, square, portrait, landscape, and custom print sizes.
- Set each photo's print size, border, orientation, image rotation, crop, and number of copies.
- Select several photos and apply settings to the selection or the whole library.
- Arrange different print sizes on separate A4 sheets, or choose mixed-size packing to use available page space.
- Preview the A4 sheets before exporting a print-ready PDF.
- Save or export layout settings for later use.

## How to use

1. Open [Photo Print Studio](https://shekharsonthalia.github.io/photo-print-studio/) in a current desktop or mobile browser.
2. Add one or more photos using **Choose photos** or drag them into the upload area.
3. In **Photo settings**, select one photo or several photos. Choose a print preset, border, orientation, image rotation, and copy count. Use **Crop** to adjust framing.
4. Choose whether to apply the settings to the selected photos or all photos, then select **Apply settings**.
5. In **Sheet layout**, choose whether to keep different print sizes on separate sheets or fit mixed sizes together. Adjust the A4 orientation, print rotation, margin, spacing, and cutting guides as needed.
6. Review each sheet with the **Preview sheet** menu.
7. Select **Download print-ready PDF**.
8. When printing the PDF, select A4 paper and **Actual size** or **100%**. Turn off **Fit to page** so the prints retain their intended physical dimensions.

## Print size and orientation

Portrait and landscape presets with the same side lengths are the same physical print size turned by 90 degrees. With **Auto fit**, the sheet layout may rotate prints to make better use of the page. Choose **Keep photo orientation** to preserve each photo's selected print orientation.

When **Separate sheets by size** is selected, each sheet contains one physical print size. With **Fit mixed sizes together**, different sizes may share a sheet if the layout engine can place them within the A4 page and its margins.

## Privacy and saved settings

Photos are processed in the browser. The app does not upload them to a Photo Print Studio server or create an order. Photos remain available only in the current browser session; they are not saved when the session ends.

Saved layouts are stored in the browser's local storage. Exported layout files contain layout and per-photo settings, not the image files. Upload the photos again to use those settings in a later session.

The PDF library is loaded from a third-party CDN. An internet connection is needed for the PDF export library to load.

## Supported photo files

The upload control accepts image files supported by the browser. JPG/JPEG, PNG, and WebP are common supported formats. HEIC and other formats depend on the browser and device; convert a photo to JPG if it does not load.

## Deploy with GitHub Pages

This is a static site and does not require a build step.

1. Put `index.html`, `README.md`, `robots.txt`, and `sitemap.xml` in the repository root.
2. In the repository's **Settings → Pages**, configure GitHub Pages to publish from the `main` branch and the root folder if it is not already configured.
3. Commit and push the files to `main`.
4. Wait for the Pages build and deployment check to complete, then open the Pages URL.

## Search engine discovery

The site includes a descriptive page title, a meta description, a canonical URL, and social sharing metadata. `robots.txt` allows public crawlers and points to the sitemap. These settings help search engines discover and understand the page, but indexing and ranking are controlled by each search engine and are not guaranteed.

For Google, add the GitHub Pages URL as a property in [Google Search Console](https://search.google.com/search-console/), verify ownership, and submit:

`https://shekharsonthalia.github.io/photo-print-studio/sitemap.xml`

## Project structure

```text
photo-print-studio/
├── index.html   # The complete application
├── README.md    # Project and usage guide
├── robots.txt   # Crawler access and sitemap location
└── sitemap.xml  # Public page URL for search engines
```
