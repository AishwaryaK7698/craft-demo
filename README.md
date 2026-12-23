# Open Science Outreach (Craft CMS demo)

A small demo site for a fictional science outreach non-profit, built with Craft CMS 5 to learn the platform and practise accessible, semantic markup.

## What's in it
- Events section with title, date, summary and image
- Twig templates with a shared layout, skip link and labelled navigation
- Hand-written, framework-free CSS
- Alt text on every image

## Accessibility
- Lighthouse accessibility score: 100, with no failed audits
- Keyboard checks done by hand: visible focus, logical tab order, working skip link

## Run it locally
1. Install Docker and DDEV
2. Clone this repo and run `ddev start`
3. Run `ddev composer install`
4. Run `ddev craft install`