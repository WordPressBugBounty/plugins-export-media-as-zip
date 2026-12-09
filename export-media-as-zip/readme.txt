=== Export Media as ZIP – Download Media Library Images ===
Contributors: huzoorbakhsh, freemius
Tags: media, export, zip, download images, media library
Requires at least: 6.0
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 2.0.2
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Export your WordPress media library as a ZIP file. Filter by year and image size, then download in one click.

== Description ==

**Export Media as ZIP** is a lightweight plugin that lets administrators export images from the WordPress media library as a ZIP file. Choose exactly what to download using the year and image size filters before exporting.

Useful when you need to:

* Hand a client or designer all images from a site
* Move media to another site or a staging copy
* Keep an offline copy of your uploads without FTP or hosting panel access
* Pull only one year's uploads, or only the original full-size files

= Key Features =
* Export JPG, PNG, GIF, JPEG, and WEBP images
* **Filter by year** — select one or more upload years to narrow the export
* **Filter by image size** — choose from Full Size (original) or any intermediate size registered by WordPress core, your active theme, or plugins (e.g. Thumbnail, Medium, Large, custom sizes)
* Live export preview shows how many images match the current filters before you start
* Real-time progress bar during export
* Private, auto-expiring ZIP files — stored outside public access, downloaded through an authenticated link, and removed after 5 minutes
* Admin-only access
* No external services — exports are built on your own server

= Premium Features =
* **Document export** — include PDF, Word (doc/docx), Excel (xls/xlsx), and PowerPoint (ppt/pptx) files alongside images
* **Background export** — large exports run via WP-Cron in chunks instead of a single blocking request, so they don't time out; you get an email with the download link when the ZIP is ready
* **Scheduled export** — configure a recurring (daily, weekly, or monthly) export with your preferred filters; each run emails a fresh download link automatically

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/export-media-as-zip` or install via the WordPress Plugin Directory.
2. Activate the plugin through the **Plugins** menu in WordPress.
3. Click **Export Media as ZIP** in the main admin menu.
4. Use the **Year** and **Image Size** dropdowns to select what to export.
5. Click **Export Images** and download the generated ZIP.

The server needs the PHP `ZipArchive` extension, which most hosts enable by default.

== Frequently Asked Questions ==

= Who can access the export feature? =
Only users with the `manage_options` capability (administrators) can access the export page.

= What file types are included? =
The free version exports image files: `.jpg`, `.jpeg`, `.png`, `.gif`, and `.webp`. Premium can also include PDF, Word, Excel, and PowerPoint documents.

= What image sizes can I export? =
You can export the original uploaded file (Full Size) and any intermediate size WordPress has generated for that image. The available sizes depend on your active theme and plugins. The plugin uses `wp_get_registered_image_subsizes()` to list all registered sizes automatically.

= Can I export images from a specific year only? =
Yes. The Year filter shows all years that have image uploads, with a count per year. Select one or more years before exporting.

= Where is the ZIP file stored? =
In a protected `emaz-exports` folder inside your uploads directory, under a random filename. It can only be downloaded through the plugin's authenticated download link. Manual exports expire after 5 minutes; emailed links from background and scheduled exports stay valid for 24 hours.

= The export fails or the ZIP is empty. What should I check? =
Make sure the PHP `ZipArchive` extension is enabled and that your uploads folder is writable. For very large libraries, narrow the export with the Year filter, or use Premium background export so it runs in chunks and does not hit the server's time limit.

= Background or scheduled exports never arrive. Why? =
Both run through WP-Cron, which only fires when someone visits the site. On low-traffic sites, or where `DISABLE_WP_CRON` is set, set up a real server cron job that calls `wp-cron.php`. Also confirm that your site can send email.

= Will it export every size variant of every image? =
Only sizes you check in the Image Size dropdown are included. If an intermediate size was never generated for a particular image, that file is silently skipped.

= What document types can Premium export? =
PDF, Word (.doc/.docx), Excel (.xls/.xlsx), and PowerPoint (.ppt/.pptx). Documents are always included at their original file — the Image Size filter only affects images.

= How does background export work? =
Premium users can check "Run in background" before exporting. The export is queued and processed in chunks via WP-Cron so it can complete without keeping the browser tab open or hitting a server timeout. You'll receive an email with the download link (valid for 24 hours) when it's ready.

= How does scheduled export work? =
Premium users can configure a recurring export (daily, weekly, or monthly) using the Year, Image Size, and Document Type filters selected on the page, plus a recipient email. Each run happens automatically in the background and emails a fresh download link.

== Screenshots ==

1. Export page with Year and Image Size filter dropdowns
2. Real-time progress bar during export
3. Download ready with export summary

== Support ==

If you have any questions or need help, please open an issue on GitHub or contact me at huzoorbux@gmail.com.

== Changelog ==

= 2.0.2 =
* Tested up to WordPress 7.2
* Improved: the plugin's CSS and JS now use the plugin version for cache-busting, so browsers load the latest files after an update
* Added Requires at least, Tested up to, and Requires PHP to the plugin header
* Improved readme: corrected the menu location, documented file storage and troubleshooting

= 2.0.1 =
* Fixed: the same ZIP was downloaded no matter which year was selected (browser/CDN cache served the previous export from a fixed URL). Each export now gets its own unique filename.
* Fixed: deselecting all years exported every year instead of nothing.
* Security: export ZIPs are no longer publicly reachable in the uploads folder. They are stored in a protected `emaz-exports` directory with random filenames and downloaded only through an authenticated handler (admin + nonce for manual exports, secret per-job token for emailed links). Expiry is now enforced at download time instead of relying on WP-Cron.

= 2.0 =
* Added Premium document export — PDF, Word, Excel, and PowerPoint files alongside images
* Added Premium background export — chunked WP-Cron processing with email notification, for exports too large for a single request
* Added Premium scheduled export — recurring daily/weekly/monthly exports emailed automatically
* Plugin menu is now a top-level admin menu instead of a submenu under Media

= 1.9 =
* Tested up to WordPress 7.1

= 1.7 =
* Added Year filter — export images from one or more specific upload years
* Added Image Size filter — choose Full Size (original) and/or any intermediate size registered by the theme or plugins
* Live export preview shows image and size count before starting
* Replaced flat checkbox layout with dropdown-style filter UI
* Export now uses WP_Query against the database instead of filesystem scanning, ensuring only real media library attachments are included
* Uses wp_get_registered_image_subsizes() (WP 5.3+) with fallback for older installs

= 1.6 =
* Added media library statistics panel (total images, total size, file type breakdown)
* Added real-time progress bar with file counter
* Added auto-cleanup of expired ZIP files via WP-Cron
* Improved error handling and user messaging

= 1.5 =
* Tested up to WordPress 6.9

= 1.4 =
* Initial release

== Upgrade Notice ==

= 2.0.2 =
Adds WordPress 7.2 support and makes sure browsers load the updated CSS and JS after upgrading.

= 2.0.1 =
Security fix: export ZIPs are now stored privately and served only through an authenticated download. Recommended for all users.
