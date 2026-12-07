# Shobhit Chaurasia — Developer Portfolio

A responsive, single-page developer portfolio for **Shobhit Chaurasia**, a backend-focused software developer based in India.

The site presents Shobhit's profile, selected projects, technical toolkit, contact information, and availability for opportunities.

**Live technologies:** HTML5, CSS3, and vanilla JavaScript  
**Hosting model:** Static site with no build step or package installation

## Portfolio highlights

- Responsive desktop and mobile layout
- Sticky navigation with a mobile menu
- Smooth section navigation
- Featured project and technology sections
- Direct email, LinkedIn, and GitHub links
- Reduced-motion accessibility support
- Dynamic copyright year

## Selected projects

### Offline UPI Mesh Simulator
A backend project exploring how payment requests and transaction data can move through a local mesh when internet connectivity is unavailable.

**Stack:** Java, Spring Boot, REST APIs  
**Source:** [GitHub repository](https://github.com/Shobhits15/Offline-UPI)

### Doctor Appointment & Clinic Management System
A backend API for managing a single clinic's appointment and patient workflow.

**Capabilities:** patient and doctor accounts, role-based access, doctor specializations and schedules, appointment booking, admin approval, prescriptions, Razorpay payment verification and webhooks, and admin-approved refunds.

**Stack:** Python, FastAPI, PostgreSQL, async SQLAlchemy, Alembic, JWT, Argon2, Pytest, and Razorpay

> A public source or demo link is not included until the project repository or deployment is available.

### Understory
An AI-powered full-stack e-commerce platform combining a frontend experience with backend APIs and database integration.

**Stack:** Spring Boot, React, MySQL, and AI APIs

### Toll Plaza Searcher
A utility for searching toll plazas and finding relevant route information.

**Stack:** Java, Spring Boot, and external API integration

### GitHub Repository Searcher
A backend service for searching, storing, filtering, and sorting GitHub repositories.

**Stack:** Spring Boot, GitHub API, and PostgreSQL

## Run locally

No dependencies or build tools are required.

### Option 1: Open directly

Open `index.html` in a browser.

### Option 2: Serve with Python

From the project root:

```bash
python -m http.server 5500
```

Then visit:

```text
http://localhost:5500
```

## Project structure

```text
.
|-- index.html  # Page structure and content
|-- styles.css  # Layout, visual design, and responsive styles
|-- script.js   # Mobile navigation and dynamic footer year
`-- README.md
```

## Deployment

### GitHub Pages

1. Push all project files to a GitHub repository.
2. Open **Settings → Pages**.
3. Select the repository's `main` branch and `/ (root)` folder.
4. Save and wait for GitHub Pages to publish the site.

### Netlify

1. Import the repository in Netlify.
2. Leave the build command empty.
3. Set the publish directory to `.` (the project root).
4. Deploy.

### Vercel

1. Import the repository in Vercel.
2. Use **Other** as the framework preset.
3. Leave the build command empty.
4. Set the output directory to `.` or the project root.
5. Deploy.

## Customize

- Edit portfolio content and project cards in `index.html`.
- Change colors, spacing, and responsive behavior in `styles.css`.
- Update navigation behavior or the footer year in `script.js`.

## Contact

- **Email:** [chshobhit15@gmail.com](mailto:chshobhit15@gmail.com)
- **LinkedIn:** [linkedin.com/in/shobhits15](https://www.linkedin.com/in/shobhits15)
- **GitHub:** [github.com/Shobhits15](https://github.com/Shobhits15)

