# WobbleHive - O32FEXX: The Nexus of Curated Chaos and Organized Ephemera

[![Ruby Style Guide](https://img.shields.io/badge/code_style-rubocop-brightgreen.svg)](https://github.com/rubocop/rubocop)
[![Ruby Version](https://img.shields.io/badge/ruby-3.2.2-red.svg)](https://www.ruby-lang.org/en/downloads/)
[![Rails Version](https://img.shields.io/badge/rails-7.1.3-blue.svg)](https://rubyonrails.org)
[![PostgreSQL](https://img.shields.io/badge/database-PostgreSQL-blue.svg)](https://www.postgresql.org/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE.md)
[![Build Status](https://github.com/WobbleHive/O32FEXX/workflows/CI/badge.svg)](https://github.com/WobbleHive/O32FEXX/actions)
[![Code Coverage](https://codecov.io/gh/WobbleHive/O32FEXX/branch/main/graph/badge.svg)](https://codecov.io/gh/WobbleHive/O32FEXX)
[![Dependency Status](https://img.shields.io/librariesio/github/WobbleHive/O32FEXX)](https://libraries.io/github/WobbleHive/O32FEXX)

---

**Embark on a journey into the organized disarray of WobbleHive - O32FEXX, where fleeting ideas find permanent homes and every 'wobble' contributes to a grand, evolving tapestry of interconnected information.**

---

![WobbleHive Screenshot](docs/images/homepage_screenshot.png)
*(Above: A glimpse into the dynamic, tag-driven interface of WobbleHive, showcasing recent 'Wobbles' and popular 'Hives'.)*

---

## Table of Contents

1.  [About the Project](#about-the-project)
    *   [What is WobbleHive?](#what-is-wobblehive)
    *   [The Vision Behind O32FEXX](#the-vision-behind-o32fexx)
    *   [Core Philosophy](#core-philosophy)
2.  [Key Features](#key-features)
    *   [Content Creation & Management (Wobbles)](#content-creation--management-wobbles)
    *   [Dynamic Categorization (Hives & Tags)](#dynamic-categorization-hives--tags)
    *   [User Interaction & Collaboration](#user-interaction--collaboration)
    *   [Personalization & Discovery](#personalization--discovery)
    *   [Robust Search & Filtering](#robust-search--filtering)
    *   [Admin & Moderation Tools](#admin--moderation-tools)
    *   [API Integration & Extensibility](#api-integration--extensibility)
3.  [Technology Stack](#technology-stack)
    *   [Backend](#backend)
    *   [Frontend](#frontend)
    *   [Database](#database)
    *   [Testing](#testing)
    *   [Deployment & Infrastructure](#deployment--infrastructure)
    *   [Other Key Libraries & Services](#other-key-libraries--services)
4.  [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation Guide](#installation-guide)
        *   [1. Clone the Repository](#1-clone-the-repository)
        *   [2. Install Ruby Dependencies](#2-install-ruby-dependencies)
        *   [3. Install JavaScript Dependencies](#3-install-javascript-dependencies)
        *   [4. Database Setup](#4-database-setup)
        *   [5. Environment Variables](#5-environment-variables)
        *   [6. Run Migrations & Seed Data](#6-run-migrations--seed-data)
        *   [7. Start the Rails Server](#7-start-the-rails-server)
        *   [8. Run Background Jobs (Optional, Recommended)](#8-run-background-jobs-optional-recommended)
5.  [Running Tests](#running-tests)
6.  [Database Schema Overview](#database-schema-overview)
7.  [API Documentation](#api-documentation)
8.  [Deployment](#deployment)
9.  [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Code Style & Quality](#code-style--quality)
    *   [Reporting Issues](#reporting-issues)
    *   [Suggesting Features](#suggesting-features)
    *   [Code of Conduct](#code-of-conduct)
10. [Roadmap & Future Enhancements](#roadmap--future-enhancements)
11. [License](#license)
12. [Acknowledgments](#acknowledgments)
13. [Contact](#contact)

---

## About the Project

### What is WobbleHive?

WobbleHive is a dynamic and community-driven web platform designed to capture, organize, and explore "Wobbles" – ephemeral pieces of information, thoughts, links, media, or micro-content – within interconnected "Hives." Imagine a collaborative digital scrapbook, a knowledge garden where every contribution, no matter how small or seemingly insignificant, can blossom into profound connections. It's a place where the collective unconscious finds a voice, and individual insights contribute to a larger, evolving tapestry of understanding.

In a world drowning in fleeting social media feeds and rigid content silos, WobbleHive offers a fresh paradigm: **curated chaos.** We believe that true discovery often emerges from the serendipitous connection of disparate ideas. WobbleHive provides the tools to both structure and serendipitously stumble upon these connections, encouraging a deeper, more meaningful engagement with information.

### The Vision Behind O32FEXX

The alphanumeric suffix "O32FEXX" is not merely a random string; it signifies the underlying ethos of the project. It's a symbolic nod to:
*   **O**rganized **3**D (Depth/Dimensions)
*   **2**-Way (Bidirectional links, interaction)
*   **F**luid **E**xchange
*   **XX** (The unknown variables, the future possibilities, the collaborative "X-factor" of the community).

O32FEXX represents our ambition to transcend traditional, linear information structures, embracing a multi-dimensional, interconnected, and ever-evolving data model that facilitates fluid exchange and discovery. It's about empowering users to build their own knowledge networks, rather than merely consuming content from a centralized source.

### Core Philosophy

*   **Empowerment through Connection:** Every piece of content (Wobble) can be linked, categorized, and discussed, fostering a rich, interconnected web of knowledge.
*   **Serendipitous Discovery:** Tools designed to help users stumble upon relevant or interesting content they might not have explicitly searched for.
*   **Community-Centric:** Built with user interaction, collaboration, and collective curation at its heart.
*   **Ephemeral Made Permanent:** Providing a platform for quick thoughts and links to find a lasting, discoverable home.
*   **Open & Extensible:** Designed with API-first principles to encourage external integrations and expansions.

---

## Key Features

WobbleHive - O32FEXX is packed with features designed to make information discovery and organization intuitive, engaging, and powerful:

### Content Creation & Management (Wobbles)

*   **Diverse Wobble Types:** Support for text (Markdown-enabled), links (with rich previews), images, videos, audio embeds, and code snippets.
*   **Rich Text Editor:** A robust WYSIWYG editor powered by Trix for easy formatting, with Markdown support for advanced users.
*   **Version History:** Every Wobble has a detailed revision history, allowing users to track changes, revert to previous versions, and understand content evolution.
*   **Private & Public Wobbles:** Granular control over content visibility, allowing users to draft private thoughts or share publicly.
*   **Scheduled Publishing:** Prepare Wobbles in advance and schedule them for future publication.
*   **Embeddable Content:** Seamless integration of external media from popular platforms (YouTube, Vimeo, SoundCloud, Gist, etc.).

### Dynamic Categorization (Hives & Tags)

*   **Hierarchical Hives:** Create nested categories (Hives) to organize Wobbles into logical structures.
*   **Flexible Tagging System:** Unlimited custom tags per Wobble, enabling multi-dimensional categorization and cross-referencing.
*   **Tag Cloud & Trend Analysis:** Visually identify popular tags and trending topics within the WobbleHive ecosystem.
*   **Smart Suggestions:** AI-powered tag and Hive suggestions based on Wobble content and user history.
*   **Follow Hives & Tags:** Subscribe to specific categories or tags to receive updates and personalized feeds.

### User Interaction & Collaboration

*   **User Authentication & Profiles:** Secure user registration, login, and personalized profiles to showcase contributions and activity.
*   **Commenting & Discussion Threads:** Rich commenting system with threading, reactions, and Markdown support for lively discussions on Wobbles.
*   **Upvoting/Downvoting & Reactions:** Engage with content through various emotional reactions and popularity indicators.
*   **Following Users:** Track the activity and contributions of other users.
*   **Notifications System:** Real-time notifications for mentions, new comments, followed content updates, and more.
*   **Collaborative Editing (Planned):** Future feature for multiple users to contribute to a single Wobble concurrently.

### Personalization & Discovery

*   **Personalized Feeds:** AI-driven content recommendations based on user interests, followed Hives/tags, and past interactions.
*   **Customizable Dashboards:** Users can arrange widgets to prioritize content, notifications, and activity.
*   **Discovery Pages:** Curated sections highlighting trending Wobbles, popular Hives, and community spotlight content.
*   **"Wobble Roulette":** A feature for serendipitous discovery, presenting random, interesting Wobbles from the platform.

### Robust Search & Filtering

*   **Full-Text Search:** Powerful search capabilities across all Wobble content, tags, Hives, and user profiles, powered by pg_search.
*   **Advanced Filtering:** Filter Wobbles by type, user, date range, popularity, specific tags, or within particular Hives.
*   **Saved Searches:** Store frequently used search queries for quick access.

### Admin & Moderation Tools

*   **User Management:** Comprehensive tools for managing user accounts, roles, permissions, and activity.
*   **Content Moderation:** Tools for reviewing, editing, archiving, or removing inappropriate Wobbles and comments.
*   **Reporting System:** Users can report content or users for review by moderators.
*   **Analytics Dashboard:** Insights into platform usage, popular content, user engagement, and system performance.
*   **Configuration Settings:** Manage application-wide settings, feature toggles, and integration credentials.

### API Integration & Extensibility

*   **RESTful API:** A well-documented API for programmatic interaction with Wobbles, Hives, and user data, facilitating external applications and integrations.
*   **Webhooks (Planned):** For real-time updates to external services upon specific events (e.g., new Wobble, comment).

---

## Technology Stack

WobbleHive - O32FEXX is built on a modern, robust, and scalable technology stack, leveraging the power of Ruby on Rails for rapid development and maintainability, complemented by a suite of best-in-class tools.

### Backend

*   **Ruby on Rails (7.1.3):** The cornerstone of the application, providing a solid MVC framework, convention over configuration, and a rich ecosystem.
*   **Ruby (3.2.2):** The elegant and productive programming language driving the backend.
*   **Puma:** A fast, multi-threaded web server for Ruby applications.
*   **ActiveJob (with Sidekiq):** For asynchronous processing of background tasks (e.g., email notifications, image processing, link previews, AI suggestions).
*   **Devise:** Flexible authentication solution for user management.
*   **Pundit:** Granular authorization policies for controlling user access to resources.
*   **Active Storage:** For efficient and scalable file uploads (images, videos, documents) with integration to cloud storage (e.g., Amazon S3, Google Cloud Storage, Azure Storage).
*   **Action Cable:** For real-time features like notifications, live updates, and future collaborative editing.
*   **pg_search:** For powerful full-text search capabilities using PostgreSQL's native features.
*   **RuboCop:** Code static analysis and style enforcement.
*   **Danger:** Automates common code review chores, like ensuring proper linting, changelog entries, and test coverage on pull requests.

### Frontend

*   **Hotwire (Turbo, Stimulus):** A modern approach to building fast, interactive web applications without writing much JavaScript, leveraging server-rendered HTML.
*   **Tailwind CSS:** A utility-first CSS framework for rapidly building custom designs without leaving your HTML.
*   **ESBuild:** A fast JavaScript bundler, integrated via `jsbundling-rails`.
*   **Trix Editor:** A rich text editor for Wobble content, integrated seamlessly with Rails and Active Storage.
*   **Chartkick / ApexCharts.js:** For generating beautiful JavaScript charts with minimal code for admin dashboards and analytics.
*   **Font Awesome:** A popular icon library.

### Database

*   **PostgreSQL (14.x):** The primary relational database, chosen for its robustness, reliability, advanced features (JSONB, full-text search), and strong community support.
*   **Redis:** Used as a cache store, for Action Cable subscriptions, and Sidekiq's job queue.

### Testing

*   **RSpec:** The primary testing framework for unit, integration, and request specs.
*   **Capybara:** For system/acceptance testing, simulating user interactions in a browser.
*   **Factory Bot:** For creating test data factories easily.
*   **Faker:** For generating realistic fake data in tests and seeds.
*   **SimpleCov:** For code coverage analysis.
*   **WebMock / VCR:** For stubbing HTTP requests in tests, ensuring fast and reliable external service interactions.

### Deployment & Infrastructure

*   **Docker / Docker Compose:** For local development environment consistency and potential containerized deployment.
*   **Heroku (Example Deployment Target):** A popular platform-as-a-service (PaaS) for quick and easy deployment of Rails applications. Can be adapted for AWS, GCP, Azure, or DigitalOcean.
*   **GitHub Actions:** For Continuous Integration (CI) and Continuous Deployment (CD) pipelines, automating testing, linting, and deployment.

### Other Key Libraries & Services

*   **ImageMagick (via Image Processing Library like `mini_magick`):** For on-the-fly image manipulation, resizing, and optimization for uploaded content.
*   **`oembed` gem:** For rich link previews (e.g., YouTube videos, Twitter tweets).
*   **Letter Opener:** For easily testing emails in development.

---

## Getting Started

This guide will help you set up and run WobbleHive - O32FEXX on your local machine for development and testing.

### Prerequisites

Before you begin, ensure you have the following installed on your system:

*   **Git:** For cloning the repository.
    *   [Download Git](https://git-scm.com/downloads)
*   **Ruby (3.2.2 or later):** We recommend using a Ruby version manager like `rbenv` or `RVM`.
    *   [rbenv installation guide](https://github.com/rbenv/rbenv#installation)
    *   [RVM installation guide](https://rvm.io/rvm/install)
*   **Bundler:** Ruby's dependency manager.
    ```bash
    gem install bundler
    ```
*   **Node.js (18.x or later):** Required for JavaScript bundling. We recommend `nvm`.
    *   [nvm installation guide](https://github.com/nvm-sh/nvm#installing-and-updating)
*   **Yarn (1.x classic):** JavaScript package manager.
    ```bash
    npm install --global yarn
    ```
*   **PostgreSQL (14.x or later):** The application's database.
    *   [PostgreSQL downloads](https://www.postgresql.org/download/)
    *   Ensure your PostgreSQL server is running.
*   **Redis (6.x or later):** For caching, Action Cable, and Sidekiq.
    *   [Redis downloads](https://redis.io/download/)
    *   Ensure your Redis server is running.
*   **ImageMagick:** Required by Active Storage for image processing.
    *   On macOS (Homebrew): `brew install imagemagick`
    *   On Ubuntu/Debian: `sudo apt-get install imagemagick libvips`

### Installation Guide

Follow these steps to get WobbleHive running locally:

#### 1. Clone the Repository

```bash
git clone https://github.com/WobbleHive/O32FEXX.git
cd O32FEXX
```

#### 2. Install Ruby Dependencies

Install all required Ruby gems using Bundler:

```bash
bundle install
```

#### 3. Install JavaScript Dependencies

Install frontend dependencies using Yarn:

```bash
yarn install
```

#### 4. Database Setup

Create the development and test databases. By default, Rails expects a user with your system username and no password for PostgreSQL. If your setup is different, you might need to configure `config/database.yml` accordingly.

```bash
rails db:create
```

#### 5. Environment Variables

WobbleHive uses environment variables for sensitive configurations. Create a `.env` file in the root directory of the project, based on the provided example.

```bash
cp .env.example .env
```

Open `.env` and fill in the necessary values. Key variables include:

*   `RAILS_MASTER_KEY`: Essential for decrypting `config/credentials.yml.enc`. For development, you can generate one: `rails secret`.
*   `DEFAULT_ADMIN_EMAIL`: Email for the initial admin user created by seed data.
*   `DEFAULT_ADMIN_PASSWORD`: Password for the initial admin user.
*   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET`: (If using AWS S3 for Active Storage)
*   `REDIS_URL`: Defaults to `redis://localhost:6379/1` (development) or `redis://localhost:6379/2` (test). Adjust if your Redis server is elsewhere.

**Note on `RAILS_MASTER_KEY`**: For development, you might add it directly to `.env`. For production, it should be managed securely (e.g., via a cloud provider's secret management service or directly as an environment variable).

#### 6. Run Migrations & Seed Data

Apply the database schema and populate with initial data (e.g., an admin user, sample Hives, and Wobbles):

```bash
rails db:migrate
rails db:seed
```

This will create an admin user with the credentials specified in your `.env` file.

#### 7. Start the Rails Server

Launch the Rails web server:

```bash
bin/dev
```

This command uses `bin/dev` (from `foreman`/`heroku-cli`) to concurrently run the Rails server, esbuild (for JavaScript bundling), and Tailwind CSS (for CSS compilation).

Once the server is running, open your web browser and navigate to:

```
http://localhost:3000
```

You should see the WobbleHive - O32FEXX homepage!

#### 8. Run Background Jobs (Optional, Recommended)

For features like email notifications, rich link previews, and future AI processing to work, you need to run Sidekiq:

```bash
bundle exec sidekiq
```

You can monitor Sidekiq jobs by visiting `http://localhost:3000/sidekiq` (requires admin login).

---

## Running Tests

WobbleHive - O32FEXX has a comprehensive test suite to ensure reliability and prevent regressions.

To run all tests:

```bash
bundle exec rspec
```

To run tests for a specific file:

```bash
bundle exec rspec spec/models/wobble_spec.rb
```

To run tests from a specific line:

```bash
bundle exec rspec spec/features/user_auth_spec.rb:42
```

We aim for high test coverage and use `SimpleCov` to track it. After running tests, check `coverage/index.html` for a detailed report.

---

## Database Schema Overview

The core of WobbleHive's data model revolves around the following key entities:

*   **`User`**: Manages user accounts, authentication, roles, and profiles.
*   **`Wobble`**: The central content unit. Contains polymorphic associations for various content types (text, link, image, video).
    *   `content_type`: TextWobble, LinkWobble, ImageWobble, etc.
    *   `status`: draft, published, archived.
    *   `visibility`: public, private.
*   **`Hive`**: Represents categories or topics. Can be nested (parent-child relationship).
*   **`Tag`**: Flexible labels for cross-cutting categorization.
*   **`WobbleTag`**: Join table connecting `Wobbles` and `Tags`.
*   **`Comment`**: User discussions related to Wobbles (polymorphic, can also comment on comments).
*   **`Reaction`**: User reactions (e.g., upvote, downvote, emoji) to Wobbles or Comments.
*   **`Follow`**: Users can follow other users, Hives, or Tags (polymorphic).
*   **`Notification`**: Stores user notifications (e.g., new comment, mention).
*   **`ActiveStorage::Attachment` / `ActiveStorage::Blob`**: For handling file uploads (images, videos).

*(A more detailed ERD diagram can be found in `docs/erd.png`)*

---

## API Documentation

WobbleHive - O32FEXX provides a RESTful API for external applications and integrations.

*   **API Endpoint:** `/api/v1/`
*   **Authentication:** Currently uses Token-based authentication (Bearer Token) for API requests. User API tokens can be generated and managed in the user profile settings.
*   **Documentation:** Detailed API documentation is available via **Swagger/OpenAPI**. While not yet hosted publicly, the specifications can be generated from the codebase.
    *   `rails routes | grep api` will show available API endpoints.
    *   *(Planned: Integrate Rswag or a similar tool for automatic API documentation generation and hosting at `/api-docs`.)*

---

## Deployment

WobbleHive is designed for easy deployment to cloud platforms. The primary deployment strategy demonstrated in this project (via GitHub Actions) targets Heroku, but it can be adapted to other platforms like AWS (ECS, EC2), Google Cloud, or DigitalOcean with minor configuration changes.

Key deployment considerations:

*   **Environment Variables:** Securely manage `RAILS_MASTER_KEY` and other sensitive variables (e.g., using Heroku Config Vars, AWS Secrets Manager, Kubernetes Secrets).
*   **Database:** Utilize a managed PostgreSQL service (e.g., Heroku Postgres, AWS RDS).
*   **Redis:** Utilize a managed Redis service (e.g., Heroku Redis, AWS ElastiCache).
*   **File Storage:** Active Storage is configured for `local` storage in development, but *must* be configured for a cloud provider (e.g., AWS S3, Google Cloud Storage, Azure Storage) in production for scalability and reliability.
*   **Background Jobs:** Ensure Sidekiq processes are running consistently. On Heroku, this is typically done via a `worker` dyno type.
*   **Asset Precompilation:** Assets are precompiled during the build step: `RAILS_ENV=production bundle exec rails assets:precompile`.
*   **Migrations:** Database migrations should be run as part of your deployment process: `RAILS_ENV=production bundle exec rails db:migrate`.
*   **CI/CD:** Our `github/workflows/ci.yml` demonstrates a basic CI pipeline. For CD, you would extend this to deploy to your chosen platform upon successful build on the `main` branch.

---

## Contributing

We warmly welcome contributions to WobbleHive - O32FEXX! Whether it's reporting a bug, suggesting an enhancement, improving documentation, or submitting code, your efforts help make WobbleHive better for everyone.

Please review our [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

### How to Contribute

1.  **Fork the repository.**
2.  **Clone your forked repository:**
    ```bash
    git clone https://github.com/YOUR_USERNAME/O32FEXX.git
    cd O32FEXX
    ```
3.  **Create a new branch:**
    ```bash
    git checkout -b feature/your-feature-name-or-bugfix/issue-number
    ```
4.  **Make your changes.**
    *   Ensure your code adheres to our [Code Style](#code-style--quality).
    *   Write **tests** for your changes.
    *   Ensure all tests pass: `bundle exec rspec`
5.  **Commit your changes:**
    ```bash
    git commit -m "feat: Add new feature X" # or "fix: Resolve bug Y"
    ```
6.  **Push your branch:**
    ```bash
    git push origin feature/your-feature-name-or-bugfix/issue-number
    ```
7.  **Open a Pull Request (PR)** against the `main` branch of the original WobbleHive - O32FEXX repository.
    *   Provide a clear and descriptive title and description for your PR.
    *   Reference any related issues (e.g., `Closes #123`, `Fixes #456`).

### Code Style & Quality

*   We follow the [Ruby Style Guide](https://github.com/rubocop/ruby-style-guide) enforced by `RuboCop`. Please run `bundle exec rubocop -a` before committing to auto-correct most style issues.
*   For JavaScript, we aim for a consistent style.
*   Ensure your code is well-commented where necessary.

### Reporting Issues

Encountered a bug or an unexpected behavior? Please open an issue on our [GitHub Issues page](https://github.com/WobbleHive/O32FEXX/issues).
When reporting:

*   Provide a clear and concise description of the bug.
*   Include steps to reproduce the issue.
*   Specify your operating system, browser, and any relevant environmental details.
*   Attach screenshots or error logs if helpful.

### Suggesting Features

Have an idea for a new feature or improvement? We'd love to hear it! Open an issue on our [GitHub Issues page](https://github.com/WobbleHive/O32FEXX/issues) with the tag `enhancement`.
When suggesting:

*   Describe the feature in detail.
*   Explain why it would be valuable to WobbleHive.
*   (Optional) Provide mockups or examples if possible.

### Code of Conduct

To ensure a welcoming and inclusive community, we adhere to a [Code of Conduct](CODE_OF_CONDUCT.md). Please read and respect it in all your interactions within the WobbleHive project.

---

## Roadmap & Future Enhancements

WobbleHive - O32FEXX is an evolving project with many exciting ideas on the horizon. Here's a glimpse into our potential roadmap:

*   **Real-time Collaborative Editing:** Allow multiple users to simultaneously edit a Wobble, similar to Google Docs.
*   **Advanced AI Integration:**
    *   Contextual AI-powered tag and Hive suggestions based on Wobble content.
    *   AI-driven summaries of long Wobbles or discussion threads.
    *   Personalized "Wobble Digests" delivered daily/weekly.
*   **Gamification & Reputation System:** Award badges, points, and build a reputation system for active contributors and curators.
*   **User Groups & Private Hives:** Enable users to form private groups and create Hives accessible only to members.
*   **Federation (ActivityPub/Mastodon Integration):** Explore possibilities for interoperability with other decentralized social platforms.
*   **Desktop & Mobile Applications:** Native applications to enhance the user experience beyond the web browser.
*   **Data Export/Import:** Allow users to export their Wobbles and data, or import from other services.
*   **Accessibility Improvements:** Continuous efforts to make WobbleHive accessible to all users.
*   **Themed Interfaces:** Customizable user interfaces and dark mode options.
*   **Plugin Architecture:** Enable third-party developers to extend WobbleHive's functionality.

---

## License

This project is open-source and released under the **MIT License**.

See the [LICENSE.md](LICENSE.md) file for more details.

---

## Acknowledgments

We extend our sincere gratitude to:

*   The **Ruby on Rails** core team and community for building such an incredible framework.
*   The creators and maintainers of all the **open-source libraries and gems** that make WobbleHive possible.
*   **Hotwire (Turbo & Stimulus)** for revolutionizing modern web development.
*   **Tailwind CSS** for making CSS development a joy.
*   Every **contributor, bug reporter, and idea generator** who helps shape WobbleHive.
*   Special thanks to the early adopters and testers whose feedback has been invaluable.

---

## Contact

Have questions, feedback, or just want to say hello?

*   **Project Maintainer:** [Your Name/Team Name]
*   **Email:** support@wobblehive.o32fexx.com (placeholder)
*   **GitHub Issues:** [github.com/WobbleHive/O32FEXX/issues](https://github.com/WobbleHive/O32FEXX/issues)

**Join the WobbleHive and let's build the future of interconnected knowledge together!**