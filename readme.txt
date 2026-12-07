=== Bramblecote Alt Text Review ===
Contributors: bramblecote
Tags: accessibility, alt text, images, media library, seo
Requires at least: 6.0
Tested up to: 7.1
Requires PHP: 7.4
Stable tag: 0.1.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Find images with missing, filename-style or overly long alt text, fix them on one screen, and download a CSV report.

== Description ==

Bramblecote Alt Text Review scans your Media Library and lists images whose alt text is:

* missing,
* just a filename (for example "IMG_2041.jpg"),
* longer than 125 characters, or
* starting with "image of" or "photo of".

Edit the alt text right in the list and save, or download a CSV report for your team. Decorative images may keep empty alt text.

**Privacy:** the plugin runs entirely on your site. It makes no external requests, loads no remote scripts, sets no cookies and collects no data.

**Not included:** automatic or AI-written alt text. You write the text; the plugin shows you where it is needed.

== Installation ==

1. Upload the plugin folder to `/wp-content/plugins/`, or install it from the Plugins screen.
2. Activate it.
3. Open Media > Alt Text Review.

== Frequently Asked Questions ==

= Does it change my images or posts? =
Only the alt text of images you edit and save on its screen.

= Does it check images already placed in posts? =
Version 0.1 checks the alt text stored in the Media Library. It does not rewrite alt attributes inside post content.

= Who can use it? =
Users who can upload files (Authors and above by default).

= Does it make my site accessible or legally compliant? =
No. It only helps you find images whose alt text looks missing or weak. Whether an alt text is good still needs a person, and no plugin can guarantee accessibility or legal compliance.

= Is anything locked, limited or sold? =
No. Every feature works fully and for free. There is no trial, no usage quota, no paid version, no upgrade prompts and no admin notices.

= Does it contact any outside server? =
No. It makes no external requests, loads no remote scripts or fonts, sets no cookies, stores no options and sends nothing to the author.

= Where is the source code? =
The plugin is not minified or compiled; the PHP file you install is the source. It is plain, readable PHP.

== Changelog ==

= 0.1.0 =
* First release.
