# Brand Interio website

This is a responsive, static website built with HTML, CSS and a small amount of JavaScript. Open `index.html` in a browser or publish the folder to a static hosting service.

## Business contact details

The supplied business contact details are configured in the `BRAND` values at the top of `script.js`. Update those values if any detail changes. Enquiry form submissions open a prepared email to the listed address; WhatsApp buttons open a prepared chat to the listed number.

## Add project photos

Keep new photos in this folder or a subfolder, then add a `<article class="gallery-card" data-category="...">` entry in `projects.html`. Use one of the existing categories: `kitchen`, `furniture`, or `interior`. Include accurate alt text and a concise category/title in the caption. The gallery filters use the `data-category` value.

## Assets

The header and footer use the user-provided logo file at `assets/brand-interio-logo.png` without alteration. Sixteen AI-generated interior visuals live in `assets/generated/`; they are used as illustrative design references, not completed project photos. The contact page embeds a Google Maps search for the supplied office address.
