# humble-hr.github.io

The website of Humble HR, an HR consultancy for employers and employees, based in London. Live at https://humblehr.co.uk/.

## How it's built

Plain HTML, CSS and JavaScript, from the Hyperspace template by HTML5 UP. There's no build step: GitHub Pages publishes `main` as it is, a few minutes after each push. `CNAME` gives the site its address, humblehr.co.uk; deleting it takes the site off that address.

Each service has a page in its own folder, such as `hr-representation/` and `recruitment-and-retention/`. The contact form sends messages through form.taxi.

## Photos

Resize a photo before adding it: about 2000 pixels wide is plenty. The home page's photo was once a 3.2 MB camera original, which took over 20 seconds to appear on a phone. On a Mac:

    sips -Z 2000 photo.jpg

## Previewing it

From this folder, start a local web server:

    python3 -m http.server 8000

then open http://localhost:8000/.
