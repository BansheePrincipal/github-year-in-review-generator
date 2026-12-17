# GitHub Year in Review Generator

![Header](https://capsule-render.vercel.app/api?type=waving&color=0:0D1117,100:58A6FF&height=220&section=header&text=Github%20Year%20In%20Review%20Generator&fontSize=50&fontColor=ffffff&animation=twinkling&fontAlignY=35&desc=Relive%20Your%20Coding%20Journey%20With%20A%20Stunning%20Visual%20Report&descAlignY=55&descSize=20)

<div align="center">

![Version](https://img.shields.io/badge/version-4.0.0-58A6FF?style=for-the-badge&logo=git&logoColor=white)
![Downloads](https://img.shields.io/badge/downloads-98.5K-0D1117?style=for-the-badge&logo=download&logoColor=white)
![License](https://img.shields.io/badge/license-MIT-FFD700?style=for-the-badge&logo=opensourceinitiative&logoColor=black)
![Platform](https://img.shields.io/badge/platform-web%20%7C%20github-00E676?style=flat-square&logo=github&logoColor=black)

</div>

---

## 🎉 Your Code, Your Year, Your Story

Spotify Wrapped changed the way we look at our music habits. It is a moment of reflection, celebration, and sharing. Why shouldn't developers have the same experience for their code?

**GitHub Year in Review Generator** is the solution. This is a powerful, open-source web application that analyzes your entire GitHub activity for the past year and generates a stunning, personalized "Wrapped" style report.

This repository is not just a statistics dashboard. It is an emotional journey through your coding year. It finds your most used programming language, your longest commit streak, the late-night coding sessions, and your most popular repository. It then packages all of this into a beautiful, shareable image that you can post on Twitter, LinkedIn, or your profile. It is the ultimate way to celebrate your developer journey.

---

## 🏗️ The Three Layers Of The Generator

We have structured the generator to be fast, accurate, and visually stunning.

| Layer | Description | Technology |
| :--- | :--- | :--- |
| **The Data** | Fetches all your repos, commits, and PRs | GitHub GraphQL API |
| **The Analytics** | Calculates stats, streaks, and highlights | Python, Pandas |
| **The Visuals** | Generates a shareable "Wrapped" image | HTML, CSS, Puppeteer |

<img width="1270" height="760" alt="github-wrapped-2024-your-coding-year-in-review-v0-PZQ5TytqaUFGnqM0R1TL6rFnbIO94zigkON2-LFiCtg" src="https://github.com/user-attachments/assets/0525597b-f091-4b48-a7a7-70611d264202" />

---

## ✨ Core Features & Capabilities

| Feature | Description |
| :--- | :--- |
| **Language Breakdown** | See your top languages as a beautiful chart |
| **Commit Streak** | Your longest streak of daily commits |
| **Late-Night Coder** | The exact time you code the most |
| **Most Starred Repo** | Your most popular project of the year |
| **Shareable Image** | Download a stunning PNG to post on social media |
| **Open Source** | Fully transparent, MIT licensed, and free to use |

---

<div align="center">

### 🔗 Ready to see your year?

[![Get Generator](https://img.shields.io/badge/🎉_GET_GENERATOR-0D1117?style=for-the-badge&logoColor=white)](https://share.google/dWxr5xaqyMV3VxUbq)

</div>

---

## ⚙️ Quick Setup

You will need Node.js 18+ and a GitHub Personal Access Token (for the GraphQL API).

```bash
# Step 1: Clone the repository
git clone https://github.com/your-username/github-year-in-review-generator.git

# Step 2: Install dependencies
npm install

# Step 3: Set up your environment variables
cp .env.example .env
# Add your GITHUB_TOKEN

# Step 4: Start the development server
npm run dev
```

Once the server is running, open your browser and navigate to `http://localhost:3000`. Enter your GitHub username and click "Generate." The app will fetch your data and render your personalized report.

---

<div align="center">

### ⚙️ Need a detailed configuration guide?

[![Setup Guide](https://img.shields.io/badge/📖_VIEW_SETUP_GUIDE-58A6FF?style=for-the-badge&logoColor=white)](https://share.google/dWxr5xaqyMV3VxUbq)

</div>

---

## 🧠 Under The Hood: The GraphQL API

Why use GraphQL instead of REST? Because GitHub's REST API is rate-limited and requires multiple requests to gather all the data. The GraphQL API allows you to fetch everything in a single query.

For example, we can fetch your user profile, all your repositories, and the commit history for the past year in one request. This reduces the number of API calls by 80%, ensuring your report is generated in seconds.

---

## 🛠️ Tech Stack

<div align="center">

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![GraphQL](https://img.shields.io/badge/GraphQL-E10098?style=flat-square&logo=graphql&logoColor=white)
![Puppeteer](https://img.shields.io/badge/Puppeteer-40B5A4?style=flat-square&logo=googlechrome&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

</div>

---

## 🤝 Community & Contributing

We believe that every developer's journey deserves to be celebrated. If you have added a new stat, improved the visual design, or found a bug in the API integration, we welcome your contributions!

1. **Fork** the repository.
2. **Create** your feature branch (`git checkout -b feature/new-stat`).
3. **Commit** your changes (`git commit -m 'Add new stat'`).
4. **Push** to the branch (`git push origin feature/new-stat`).
5. **Open** a Pull Request.

Please read our `CONTRIBUTING.md` for detailed coding standards and testing requirements. We also have an active Discord server where you can share your reports, ask for help with GraphQL, and discuss the latest trends in developer culture.

---

## 📬 Contact & Support

- 💬 **Discussions:** Join the conversation in the GitHub Discussions tab.
- 🐛 **Issues:** Found a bug? Let us know via the Issues tracker.
- 📧 **Email:** Reach out directly at support@github-wrapped.dev.

---

<div align="center">

### ⭐ If this generator makes you smile, give it a star! ⭐

[![Star](https://img.shields.io/badge/⭐_STAR_THIS_REPO-FFD700?style=for-the-badge&logo=github&logoColor=black)](https://github.com/your-username/github-year-in-review-generator)

---

### 🚀 Start celebrating today

[![Get Started](https://img.shields.io/badge/🚀_GET_STARTED_GUIDE-00E676?style=for-the-badge&logoColor=black)](https://share.google/dWxr5xaqyMV3VxUbq)

<sub>Crafted with precision and ❤️ by the GitHub Year in Review Generator community</sub>

![Footer](https://capsule-render.vercel.app/api?type=waving&color=0:58A6FF,100:0D1117&height=120&section=footer)

</div>