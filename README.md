# CSE13_HTML

Learn HTML — Web Design Practical Experiments (CSE-13).

This repository organizes HTML5 and CSS3 practical experiments in sequence, with each experiment kept in its own folder so relative stylesheets and images work out of the box.

## Experiments Index

| No. | Experiment | Folder | Files | Key Concepts |
| --- | --- | --- | --- | --- |
| 01 | Course Curriculum | [`Experiment-01-Course-Curriculum`](./Experiment-01-Course-Curriculum/) | `exp1.html` | Text formatting (`<b>`, `<i>`, `<u>`), HTML entities, ordered/unordered/description/nested/mixed lists |
| 02 | Global Daily News | [`Experiment-02-Global-Daily-News`](./Experiment-02-Global-Daily-News/) | `exp2.html` | Semantic tags (`<header>`, `<nav>`, `<section>`, `<footer>`), anchor & external links, `<img>`, YouTube `<iframe>`, `<audio>` |
| 03 | College Timetable | [`Experiment-03-College-Timetable`](./Experiment-03-College-Timetable/) | `exp3.html` | HTML `<table>`, `<caption>`, `rowspan`, `colspan`, nested table |
| 04 | Hotel Room Booking Form | [`Experiment-04-Hotel-Booking-Form`](./Experiment-04-Hotel-Booking-Form/) | `exp4.html` | HTML form (`text`, `email`, `tel`, `date`, `select`, `number` with `min`/`max`, `textarea`), `required`, submit/reset |
| 05 | Student Registration Form | [`Experiment-05-Student-Registration-Form`](./Experiment-05-Student-Registration-Form/) | `exp5.html` | HTML5 form inputs (`text`, `email`, `password`, `radio`, `select`, `tel`, `textarea`), `<label>`, `required` validation, submit/reset buttons |
| 06 | ShopEasy Product Page | [`Experiment-06-Product-Page`](./Experiment-06-Product-Page/) | `exp6.html`, `exp6.css`, `tshirt.jpg` | External CSS, box model, card layout, `object-fit: cover`, pricing styles (`line-through`), button styling |
| 07 | Website Navigation Menu | [`Experiment-07-Navigation-Menu`](./Experiment-07-Navigation-Menu/) | `exp7.html`, `exp7.css` | CSS `display` (`block`, `inline`, `inline-block`), `float: left`, `clear: both` |
| 08 | Student Profile Cards | [`Experiment-08-Student-Profile-Cards`](./Experiment-08-Student-Profile-Cards/) | `exp8.html`, `exp8.css` | CSS Flexbox (`flex-wrap`, `justify-content`, `align-items`, `gap`), circular avatars, `box-shadow` |
| 09 | Responsive Product Grid | [`Experiment-09-Responsive-Product-Grid`](./Experiment-09-Responsive-Product-Grid/) | `exp9.html`, `exp9.css`, `product1.jpg`–`product4.jpg` | CSS Grid (`repeat(4, 1fr)`), responsive `@media` queries (2 columns `<= 1024px`, 1 column `<= 600px`) |
| 10 | ShopEase Responsive Navbar | [`Experiment-10-Responsive-Navbar`](./Experiment-10-Responsive-Navbar/) | `exp10.html`, `exp10.css` | Mobile-first responsive navbar with Flexbox (`flex-direction: column` to `row` at `min-width: 769px`) |

> **Notes:**
> - In Experiment 02 (`exp2.html`), `news.jpg` and `news.mp3` are referenced locally but not included in the repository.
> - In Experiment 05 (`exp5.html`), the form `action="submit.html"` is a placeholder without a backend handler.

## Repository Structure

```text
CSE13_HTML/
├── Experiment-01-Course-Curriculum/
│   └── exp1.html
├── Experiment-02-Global-Daily-News/
│   └── exp2.html
├── Experiment-03-College-Timetable/
│   └── exp3.html
├── Experiment-04-Hotel-Booking-Form/
│   └── exp4.html
├── Experiment-05-Student-Registration-Form/
│   └── exp5.html
├── Experiment-06-Product-Page/
│   ├── exp6.css
│   ├── exp6.html
│   └── tshirt.jpg
├── Experiment-07-Navigation-Menu/
│   ├── exp7.css
│   └── exp7.html
├── Experiment-08-Student-Profile-Cards/
│   ├── exp8.css
│   └── exp8.html
├── Experiment-09-Responsive-Product-Grid/
│   ├── exp9.css
│   ├── exp9.html
│   ├── product1.jpg
│   ├── product2.jpg
│   ├── product3.jpg
│   └── product4.jpg
├── Experiment-10-Responsive-Navbar/
│   ├── exp10.css
│   └── exp10.html
└── README.md
```

## How to Run Locally

1. Clone this repository:
   ```bash
   git clone https://github.com/snehapal96/CSE13_HTML.git
   ```
2. Open any experiment folder and double-click its `.html` file (for example, `exp1.html` or `exp6.html`) to view it in a browser. Keep each folder's CSS and image files together so relative paths resolve correctly.

## Technologies Used

- HTML5
- CSS3
