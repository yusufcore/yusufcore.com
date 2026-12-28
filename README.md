# yusufcore.com

# Mohammad Yusuf — Systems Engineering Portfolio

Personal portfolio and proof-of-work site for **Mohammad Yusuf**, a 3rd-year (6th semester) B.Tech CSE student at **Integral University, Lucknow**, focused on C, C++, Linux, and low-level systems engineering.

**Live Site:** [yusufcore.github.io](https://yusufcore.github.io)

## Features

- **Dark / Light Mode** — Defaults to dark mode with theme persistence via `localStorage`.
- **Responsive Navigation** — Sticky glassmorphic navbar with a mobile menu drawer and scroll-aware styling.
- **Hero & Terminal Card** — Animated typewriter role loop paired with a terminal-style `profile.json` card.
- **Proof of Work Filtering** — Interactive category filters (`All`, `C / C++`, `OS & Memory`, `CLI Tools`) across project entries.
- **Scroll-Reveal Animations** — Section transitions powered by the `IntersectionObserver` API.
- **Contact Form** — Client-side validation with toast notifications.

## Sections

1. **Home** — Introduction, quick links, and terminal profile snapshot.
2. **About Me** — Academic background, Linux/Windows dual-boot workflow, and current focus.
3. **Core Fundamentals** — Languages (`C`, `C++`, `Python`, `SQL`), Systems & OS (`Ubuntu Linux`, process management, memory & pointers), CS Fundamentals (`DSA`, `OS`, `DBMS`), and Tools (`GCC/G++`, `Git`, `GitHub`, `Bash/CLI`).
4. **Proof of Work** — Selected systems entries:
   - Custom Memory Allocator (`C`, `POSIX`, `Memory`)
   - Unix-like Mini Shell (`C`, `Linux`, `Syscalls`)
   - Concurrent Thread Pool (`C++`, `pthreads`, `Concurrency`)
   - CLI File & Log Analyzer (`C`, `Python`, `Linux CLI`)
5. **Education & Journey** — B.Tech CSE timeline at Integral University, Lucknow (2024–2028 expected; 7.19 CGPA) and independent systems study.
6. **Contact** — Direct contact details and message form.

## Tech Stack

- **Markup:** HTML5 (`index.html`, single self-contained file)
- **Styling:** Tailwind CSS (CDN), Google Fonts (`Inter` & `JetBrains Mono`), Font Awesome 6.5.1
- **Interactivity:** Vanilla JavaScript
- **Hosting:** GitHub Pages

## Project Structure

```text
.
├── index.html
└── README.md
```

## Local Preview

Clone the repository and serve it with Python's built-in HTTP server:

```bash
git clone [https://github.com/yusufcore/yusufcore.github.io.git](https://github.com/yusufcore/yusufcore.github.io.git)
cd yusufcore.github.io
python3 -m http.server 8000
```

Then open `http://localhost:8000` in your browser.

## Deployment

This site is deployed directly from the `main` branch (`/root`) using **GitHub Pages**. Any push to `main` updates the live site automatically.

## Contact

- **GitHub:** [github.com/yusufcore](https://github.com/yusufcore)
- **LinkedIn:** [linkedin.com/in/yusufcore](https://linkedin.com/in/yusufcore)
- **X:** [@Yusufcore_](https://x.com/yusufcore_)
- **Email:** [mohammadyusuf.work@gmail.com](mailto:mohammadyusuf.work@gmail.com)

---

© 2026 Mohammad Yusuf
