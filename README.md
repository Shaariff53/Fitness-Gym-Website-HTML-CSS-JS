# FitnessPro Gym Website

A multi-page website for a fictional gym, built with plain HTML, CSS and a little JavaScript. It was my first web project, made for a first-semester ICT course.

![Home page](docs/screenshot.png)

## Pages

| Page | Content |
|---|---|
| Home | Hero, programmes, membership plans and testimonials |
| Services | Service and pricing cards |
| BMI calculator | Calculates BMI from weight (kg) and height (m) |
| Contact | Enquiry form, contact details and embedded map |
| Checkout | Order form layout |
| About, Blogs, Business, Partners, Network | Supporting content |
| Privacy, Terms | Policy pages |

## Run it

There is nothing to install or build.

```bash
git clone https://github.com/Shaariff53/Fitness-Gym-Website-HTML-CSS-JS.git
cd Fitness-Gym-Website-HTML-CSS-JS
python3 -m http.server 8000
```

Open <http://localhost:8000>. The root `index.html` redirects to the home page.

## Project structure

```text
├── index.html        # Redirect to the home page
└── src/
    ├── pages/        # HTML pages
    ├── css/          # One stylesheet per styled page
    └── assets/images/
```

## Limitations

This is a front-end exercise. The contact and checkout forms are not connected to a backend and do not send, store or charge anything. The gym, prices and contact details are placeholders.

## Credits

Built by Shaariff Mujtaba Bhatti with classmates Laiba Tahir, Aliza Babar and Saad Khan Durrani as a group project. Icons by [Remix Icon](https://remixicon.com).

## License

[MIT](LICENSE)
