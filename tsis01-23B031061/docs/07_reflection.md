# Reflection (400-600 words)

## From first prompt to launch
The project started in Bolt.new with a prompt asking for a minimalist, resume-style personal website in Kazakh, Russian and English. The first output already had a sensible structure: a sticky header, a language switcher, education, subjects, interests and contacts. Most later work was about turning a good-looking page into something that meets requirements. I corrected Kazakh orthography, removed grades from the content, added a plans section, and made the layout more compact. After export, I built the production files and checked them against the submission guide. That review showed that the page lacked the markers the automated checks need (language button test ids and section attributes), and had no privacy statement. I added those, made the title and description change with the language, and removed an unused database dependency.

## What I verified
An automated browser script checked the local production build on a desktop screen and on a 375 px phone screen in all three languages. It confirmed that the language buttons change the visible text, the html lang attribute and the title; that all required sections exist; that every image has alt text and loads; and that there are no http:// requests. It also found a real defect: in Russian the course cards were wider than a phone screen. I fixed this by letting the cards wrap and tested again until the page width matched the screen width. I also compressed three photos of about 6-9 MB each to under 160 KB, because they would be slow and might break hosting limits.

## Remaining limitations
Several checks are still open. The hosted site has not been tested yet, so HTTPS, uploaded files and fonts on the live URL are unverified. I still need to run a manual test with another person and record the result honestly. The Kazakh and Russian translations were reviewed by me, but automatic translation helped, so a native reader should confirm the wording. The site has no contact form and no login on purpose, which keeps the privacy risk low but limits interaction. The language choice is not remembered after reload.

## Next improvement
The next step is to finish deployment, run the checks on the public URL in every language, and add real screenshots as evidence. After that I would add a short projects section with safe-to-publish links, an own social preview image, and a small automated test file in the repository so the checks can be repeated after every change.
