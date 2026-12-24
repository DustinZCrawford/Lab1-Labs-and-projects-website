# IT 301 Labs and Projects

Labs from IT 301 at James Madison University, collected behind one index page. They run from basic CSS through JavaScript events, API calls and a Firebase login.

**Live site:** [dustinzcrawford.github.io/Lab1-Labs-and-projects-website](https://dustinzcrawford.github.io/Lab1-Labs-and-projects-website/)

## Labs

| Lab | File | Topic |
| --- | --- | --- |
| 3 | `styling with CSS.html`, `style.css` | CSS selectors and basic styling |
| 4 | `lab4.html`, `Lab4-style.css` | The original index page and its stylesheet |
| 5 | `lab5.html` | Letters drawn with positioned and rotated CSS boxes |
| 6 | `lab6.html` | Centering images with flexbox |
| 7 | `lab7.html` | Masonry-style image gallery with a sidebar |
| 8 | `position.html` | Store page using sticky, fixed and absolute positioning |
| 9 | `lab9.html` | Responsive page with media queries |
| 10 | `lab10.js` | Tip calculator with input checks |
| 11 | `Lab11.html` | Mouse events |
| 12 | `Lab12.html` | Form handling and a four-function calculator |
| 14 | `lab14.html` | Random user profiles fetched from the randomuser.me API |
| 16 | `form.html`, `success.html` | Sign-up form with live password rules |
| 18 | `signin.html`, `faculty.html`, `student.html` | Firebase login with separate faculty and student pages |

**HW6** is here too: `MyFirstjsGame.html` is an addition game with a score, and `arrays_and_objects.html` works through array and object exercises using `data.js`.

## Built with

HTML, CSS, JavaScript, Firebase Authentication and Cloud Firestore.

## Run it

Visit the live site above, or download the repository and open `index.html` in a browser. `arrays_and_objects.html` prints its results to the browser console (F12). Lab 18 has demo accounts, listed below.

## How the Lab 18 login works

Open [the login page](https://dustinzcrawford.github.io/Lab1-Labs-and-projects-website/signin.html) and sign in with an email and password. There is no sign-up page, so accounts are created in the Firebase console.

### Demo accounts

| Role | Email | Password |
| --- | --- | --- |
| Faculty | `faculty@jmu.edu` | `Faculty123` |
| Student | `student@dukes.jmu.edu` | `Student123` |
| Student | `steve@dukes.jmu.edu` | `Steve123` |

These are made-up accounts that only work in this lab. They are not real JMU logins or email addresses. Please don't enter real student information.

### What happens after you sign in

The page looks up your role in Firestore and sends you to one of two pages:

| Role | Page | What you can do |
| --- | --- | --- |
| Faculty | `faculty.html` | Enter a student's name and grade and save them with **Push Data**. Grades above 50 are saved as a pass. **Get Data** prints all saved records to the browser console (F12). |
| Student | `student.html` | See your own grade. If you are not signed in, you are sent back to the login page. |

The data is stored in two Firestore collections:

- `users`: one document per account, named with the account's Firebase user ID, with a `role` field. `faculty` opens the faculty page, and any other value opens the student page.
- `students`: student records with `name`, `grade` and `pass`. A student sees a grade only if a document here is named with their Firebase user ID.

## Credits

The Lab 3 and Lab 9 pages credit Nareman Hamdan in their footers.
