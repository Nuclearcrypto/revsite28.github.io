# Rev-N-Rip Flat Images Version

This package fixes broken image issues by removing the assets folder dependency.

All images now live in the root beside the HTML files.

Missing local image references found during build: 0

Forms still require replacing:
YOUR_FORMSPREE_FORM_ID


## Full code package with popup ready
This version includes revnrip-popup.js in the root and adds:
<script src="revnrip-popup.js"></script>
before </body> on all HTML pages.

Upload all files in this ZIP directly to your GitHub repository root.


## Seamless forms and popup update
Added revnrip-site.js to control the popup and all forms.
If Formspree is not connected, forms open a pre-filled email to Info.revnrip@gmail.com instead of failing silently.
