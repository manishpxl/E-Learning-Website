# Tech Sphere · E-Learning Website

[Live demo](https://e-learning-tech-sphere.netlify.app/) · [Course catalog](https://e-learning-tech-sphere.netlify.app/courses.html) · [Sample course](https://e-learning-tech-sphere.netlify.app/single.html)

Tech Sphere is a responsive frontend for browsing courses and exploring a syllabus. It uses HTML, CSS, Bootstrap 5 and JavaScript. You can explore the site without an account.

[![Tech Sphere homepage](preview.png)](https://e-learning-tech-sphere.netlify.app/)

## Try the student experience

1. Open **Courses** and select **HTML Course for Beginners**.
2. Expand **Elements and Structure** or **Tables** to see the lesson topics.
3. Resize the browser to phone width and try the navigation menu.

The login and signup screens are interface examples. This repository does not include an authentication server or store student accounts. Use sample data only. The contact form connects to an external service.

## Run locally

Clone the repository and serve the files with Python 3. No package install or build step is required.

```sh
git clone https://github.com/manishpxl/E-Learning-Website.git
cd E-Learning-Website
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [127.0.0.1:8000](http://127.0.0.1:8000/). On Windows, use `py -m http.server 8000 --bind 127.0.0.1` if Python is installed through the Windows launcher. Keep an internet connection for the fonts and scripts loaded from CDNs.

## Explore the code

| Area | Files |
| --- | --- |
| Landing page and course cards | [index.html](index.html), [courses.html](courses.html) |
| Course syllabus and Bootstrap accordion | [single.html](single.html) |
| Account screens | [login.html](login.html), [signup.html](signup.html) |
| Instructor application and contact | [instructor.html](instructor.html), [contact.html](contact.html) |
| Shared styles and interactions | [css/style.css](css/style.css), [js/main.js](js/main.js) |

## Contributing

[Open an issue](https://github.com/manishpxl/E-Learning-Website/issues) with the page, browser, screen size and steps to reproduce the problem. For layout changes, include mobile and desktop screenshots in your pull request.

If this project helps you learn Bootstrap, a star helps other learners find it.

[MIT License](LICENSE)
