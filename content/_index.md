---
# Every word on the home page lives in this file. layouts/home.html decides how it looks.
# In an example, **bold** shows up as highlighter pen.

name: Arash Arbabi
role: Freelance Shopify developer
lead: I find faults that shoppers run into on Shopify stores, and fix them for a fixed price.
email: arash@athecoder.com
linkedin: https://www.linkedin.com/in/a-arbabi/

# The picture shown when someone shares the link. Made from sources/share.html.
images: [share.png]

emailed:
  title: Did I email you?
  text: >-
    Reply and I'll send you everything I found on your store, with where to see each fault.
    It's free whether or not you hire me, and you can pass it on to whoever looks after your site.

fixes:
  title: What I fix
  intro: Each one comes with an example of how it might read on your list, and work of mine that's live now on a UK Shopify store.
  items:
    - title: Numbers that disagree
      text: Free delivery amounts, guarantees, customer counts and prices that change from page to page.
      example: Your banner says free delivery over **£35**. Your delivery policy says **£30**.
      done: "**Fixed:** 46 pages carried an old customer count. It's now the same everywhere."
    - title: Links to missing pages
      text: Ads, menu items and buttons that open an error page, and old addresses that need a redirect.
      example: The Gift Sets link in your menu opens a **page-not-found error**.
      done: "**Fixed:** nine old landing pages and a blog taken down, with 13 redirects so their links still work."
    - title: Slow product pages on phones
      text: Photos and videos sent far bigger than a phone needs, so the main photo arrives late.
      example: Your thumbnails show at 95 pixels wide but download at **1,440**.
      done: "**Fixed:** this exact fault, on eight product pages. The timings are further down."
    - title: Leftover code
      text: Cart drawers an app has replaced, fonts nothing uses, and scripts that throw an error on every page.
      example: An app you removed **still loads** on every page.
      done: "**Fixed:** an old cart drawer that an app had replaced no longer loads on every page."
    - title: Missing basics
      text: A free delivery bar in the cart, an Add to cart button that stays in reach, a subscribe option on things people reorder.
      example: Your cart **never says** how close a shopper is to free delivery.
      done: "**Added:** a bar in the cart that shows how much more to spend for free delivery."

steps:
  title: How it works
  items:
    - title: You get the list
      text: Every fault I found, where to see it, and how to fix the simple ones yourself.
    - title: You choose what to fix
      text: |-
        Each item comes with a fixed price and a delivery date before I start.\
        Most fixes cost $200 to $600 and take less than a week.
    - title: You check it before it goes live
      text: |-
        I work on a copy of your theme and send you a preview.\
        Nothing goes live, and you pay nothing, until you're happy with it.
  access: >-
    I get in through Shopify's own collaborator access. You approve the request, choose what I can
    change, and can remove me at any time. You never share a password.

result:
  title: A recent fix
  text: >-
    On that same store, seven oversized gallery thumbnails were holding up the main product photo on
    phones. I cut the thumbnails down to size and made them wait for the photo. The fix went live on
    eight product pages in December 2026.
  rows:
    - { what: "Main photo loaded, Android-size Chrome", before: 7.6 s, after: 3.5 s }
    - { what: "Main photo loaded, iPhone-size Safari", before: 9.1 s, after: 6.0 s }
    - { what: Size of the seven thumbnails, before: 848 KB, after: 86 KB }
  note: Timed on a Mac, by replaying one of the pages at phone size over a simulated slow 4G connection. Real phones will vary.

about:
  title: About me
  # A square picture in static/.
  photo: arash.jpg
  text: >-
    I've been a software engineer since 2019, including two years as tech lead for a London company.
    I've worked on Shopify since March 2026. It's just me, so the person who finds a fault is the one
    who fixes it.
---
