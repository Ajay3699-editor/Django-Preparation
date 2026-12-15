<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,50:0072FF,100:1E3C72&height=180&section=header&text=Django%20From%20Scratch&fontSize=42&fontColor=ffffff&animation=twinkling">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=22&pause=1000&color=00C9FF&center=true&vCenter=true&width=650&lines=Building+Django+from+zero;Documented+day+by+day;From+setup+to+deployment" alt="Typing SVG" />

![Python](https://img.shields.io/badge/Python_3.12.3-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=for-the-badge&logo=django&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-07405E?style=for-the-badge&logo=sqlite&logoColor=white)

**A beginner-friendly Django course, one small step per day, written by a working Django developer.**

</div>

> ⭐ If this repo helps you, please star it. It keeps me documenting every day.

---

## 👋 Who Is This For?
- Students and freshers who want a **first job in web development**
- Python beginners who don't know what to learn **after the basics**
- Anyone who got lost in long video courses and wants **short, hands-on steps**
- Developers from another language who want a quick Django start

**You only need:** basic Python and basic HTML. Everything else is explained here.

## 🚀 What You Will Be Able to Do
- [x] Set up a Django project the right way
- [x] Build database tables with models and migrations
- [x] Show pages using views, URLs, and templates
- [x] Build full **CRUD** (Create, Read, Update, Delete)
- [x] Style pages with Bootstrap and static files
- [ ] Reuse layouts with template inheritance
- [ ] Add user signup, login, and logout
- [ ] Connect tables with relationships
- [ ] Build a REST API
- [ ] Deploy a live project

## 💼 Why Learn Django for Your Career?
Django is a common choice for companies that build web backends in Python. Entry-level Python and Django job posts usually ask for the same skills, and this course covers them step by step:

| What employers ask for | Where you learn it |
|---|---|
| Python and Django basics | Day 1 to Day 4 |
| Database models, ORM, migrations | Day 2, Day 5 |
| CRUD operations | Day 5 to Day 8 |
| HTML templates and Bootstrap | Day 4, Day 9 |
| Authentication and permissions | Coming soon |
| REST APIs | Coming soon |
| Git and GitHub | Every day (commit your work) |
| Deployment | Coming soon |

---

## 🧠 What is Django?
Django is a Python web framework used to build secure, scalable web applications quickly. It follows the principle **"batteries included"**: authentication, admin panel, database handling, and security come built in, so you don't have to assemble them yourself.

## 🎯 Main Purpose
- Build complete web applications and APIs faster, with less code
- Handle common needs out of the box: user login, database, forms, admin dashboard
- Keep projects organized with a clear, standard structure
- Stay secure by default (protection against SQL injection, XSS, CSRF)

---

## ⚔️ How Django is Different

| Framework | Approach | Difference from Django |
|---|---|---|
| **Django** (Python) | Full-stack, everything built in | Faster to build complete apps |
| **Flask** (Python) | Minimal, you add everything yourself | More freedom, more setup work |
| **Express** (Node.js) | Minimal, flexible | Needs many extra packages for login, ORM, admin |
| **Spring Boot** (Java) | Enterprise-grade, heavier | More configuration, longer setup |
| **Laravel** (PHP) | Full-featured, similar idea | Same philosophy, different language |

**In short:** Flask gives you the parts, Django gives you the finished car.

## 🌍 Real-World Examples
- **Instagram:** handles very large user traffic
- **Pinterest:** early backend built on Django
- **Mozilla:** many of its web properties
- **Disqus:** comment platform serving millions of sites
- **The Washington Post:** news publishing

## 💡 Why I Chose Django
- Python is beginner-friendly and in high demand
- Covers the full web stack in one framework
- I use it at work, so everything here is practical, not just theory

---

## 🗓️ Journey

| Day | Topic | Link |
|---|---|---|
| [Day 1](./Day1) | Project setup: Python check, Django install, project and app creation, migrations, first server run | [Open Day 1](./Day1) |
| [Day 2](./Day2) | Models (MVT): create a table, migrations, superuser, admin panel | [Open Day 2](./Day2) |
| [Day 3](./Day3) | Views: return plain text using HttpResponse and an endpoint in urls.py | [Open Day 3](./Day3) |
| [Day 4](./Day4) | Templates: show an HTML page using render, the templates folder, and settings.py | [Open Day 4](./Day4) |
| [Day 5](./Day5) | CRUD (Read): show saved data in a table using objects.all() and a for loop | [Open Day 5](./Day5) |
| [Day 7](./Day7) | CRUD (Update): edit saved records using the id, instance, and a pre-filled form | [Open Day 7](./Day7) |
| [Day 8](./Day8) | CRUD (Delete): remove a record by id with a confirmation page | [Open Day 8](./Day8) |
| [Day 9](./Day9) | Advanced Templates: static files, Bootstrap, `{% if %}` and `{% for %}`, a multi-page app | [Open Day 9](./Day9) |
| Day 10 | Coming soon | |

### 🔜 Coming Up
Template inheritance · User authentication · Class-based views · Model relationships · REST API · Deployment

---

## ❓ Interview Topics Already Covered

| Common interview question | Covered in |
|---|---|
| What is Django, and what is MVT? | Day 2 |
| What are migrations, and why do we need them? | Day 2 |
| What is the difference between `makemigrations` and `migrate`? | Day 2 |
| How does a request move through URL, view, and template? | Day 3, Day 4 |
| What is the difference between `HttpResponse` and `render`? | Day 4 |
| What is a CSRF token? | Day 5 |
| What is the difference between GET and POST? | Day 5 |
| How do you update or delete a record by id? | Day 7, Day 8 |
| How do you handle static files in Django? | Day 9 |

---

## 📌 How to Use This Repo
1. **Read the day's README** in its folder.
2. **Type the code yourself.** Copy-pasting teaches much less.
3. **Run it** and break it on purpose, then fix it.
4. **Commit your work** to your own GitHub the same day.
5. Follow the days **in order**, since each one builds on the last.

## ⚡ Quick Start
```bash
python --version                  # Python 3.12.3 or newer
python -m venv venv
venv\Scripts\activate             # Mac/Linux: source venv/bin/activate
pip install django
django-admin startproject myproject
cd myproject
python manage.py runserver
```
Open `http://127.0.0.1:8000/` and you should see the Django welcome page. Then open **Day 1** and continue.

## 🤝 Found a Mistake or Have a Doubt?
Open an **Issue** on this repo and I will reply. Suggestions for the next day's topic are welcome.

---

## 🌐 Connect With Me:

<div align="center">

[![LinkedIn](https://img.shields.io/badge/LinkedIn-%230077B5.svg?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ajaybabu-kante/)
[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Ajay3699-editor)
[![Portfolio](https://img.shields.io/badge/Portfolio-%23000000.svg?style=for-the-badge&logo=vercel&logoColor=white)](https://interactive-portfolio-sigma-nine.vercel.app/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:ajaybabukante3699@gmail.com)

**Ajay Babu Kante** · Software Engineer at DataPoint IT

</div>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,50:0072FF,100:1E3C72&height=100&section=footer" width="100%">
