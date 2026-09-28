# GitHub Onboarding and Local Workflow

**Shared course reference for GitHub account setup, local tools, and basic repository workflow**

This guide covers the common steps for getting started with GitHub and working with repository files on your computer. Courses may use GitHub differently. Follow the course-specific instructions linked below for repository access, ownership, templates, and required submissions.

## 1. Create or Confirm Your GitHub Account

1. Go to [GitHub](https://github.com/) and sign in, or [create an account](https://github.com/signup).
2. Verify your email address and secure your account. Enable two-factor authentication when available.
3. Use a professional username that your instructor and classmates can recognize. Follow any additional username requirements provided by your course.
4. Never share your password, recovery codes, personal access tokens, or authentication codes. Do not put sensitive personal information or private student records in a public repository.

GitHub is the online service where repositories are hosted. A **repository** stores project files and their history. Repository access, visibility, and ownership depend on the course workflow.

## 2. Install the Local Tools

You can edit files on GitHub.com, but a local workflow lets you work with files on your computer and keep a history of changes.

### GitHub Desktop or Git

Choose one way to use Git:

- [GitHub Desktop](https://desktop.github.com/) provides a graphical interface for cloning repositories, reviewing changes, committing, and syncing.
- [Git](https://git-scm.com/downloads) is the command-line tool used to track changes and synchronize repositories. It is also installed with GitHub Desktop on most systems.

Beginners can start with GitHub Desktop. You do not need to use both interfaces for every task.

### Visual Studio Code

Install [Visual Studio Code](https://code.visualstudio.com/) if your course workflow uses it. VS Code is an editor for Markdown, code, and other project files; it does not host repositories or replace GitHub Desktop/Git.

## 3. Follow the Course's Repository Path

Do not assume all courses use the same repository workflow. Use the current assignment or course instructions for access, ownership, and submission requirements.

| Course | Starting point | Important distinction |
| --- | --- | --- |
| **MTEC 3501** | [MTEC 3501 course repository](https://github.com/entertainmenttechnology/Smith-MTEC3501-2026F) and [Student Project Repository Template](https://github.com/entertainmenttechnology/MTEC3501-Student-Template) | Students create an individual repository from the template using **Use this template**. Follow the course instructions for repository ownership and setup. Do not fork or clone the template itself as a substitute for creating your copy. |
| **MTEC 4502** | [MTEC 4502 course repository](https://github.com/entertainmenttechnology/Smith-MTEC4502-2026F) | The course repository is private and requires an invitation. The assignment may allow an instructor-approved personal GitHub repository or another hosted workspace; follow the current assignment and use Brightspace for private information and formal submissions. |

The [Entertainment Technology GitHub organization](https://github.com/entertainmenttechnology) hosts course repositories and templates. A course repository, a student project repository, and a template repository serve different purposes; follow the links and instructions for your course rather than creating a repository in the organization by default.

## 3a. Repository Organization: `/src` and `.gitignore`

- Keep source files (code, scripts, project files) in a `/src` directory, rather than scattered at the repository root, so the structure stays predictable as a project grows.
- Add a `.gitignore` file appropriate to your tools so build artifacts, caches, and large generated files are not pushed to GitHub. This matters especially for game engines (e.g., Unity, Unreal) and other large-asset workflows, where a single project can generate gigabytes of files that do not belong in version control.
- [GitHub's collection of `.gitignore` templates](https://github.com/github/gitignore) covers common engines, languages, and tools; use one as a starting point and add project-specific entries as needed.

## 4. Use GitHub's Official Tutorials

These GitHub resources explain features that may change over time:

- [Getting started with GitHub](https://docs.github.com/en/get-started/start-your-journey)
- [Set up Git](https://docs.github.com/en/get-started/git-basics/set-up-git)
- [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)
- [GitHub Desktop documentation](https://docs.github.com/en/desktop)
- [Creating a repository from a template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template)
- [About Markdown on GitHub](https://docs.github.com/en/get-started/writing-on-github)
- [GitHub Flavored Markdown (GFM) specification](https://github.github.com/gfm/)

## 5. Work Locally: Clone, Edit, Commit, Sync

Use the course-provided repository link or template link when cloning or creating a repository. Do not clone a course repository that you do not have permission to access.

1. **Clone or create your course-approved repository.** In GitHub Desktop, choose **File → Clone Repository** and select a repository you can access, or follow the course's template instructions. You can also use GitHub's **Code → Local** options.
2. **Open the local folder** in VS Code or another editor.
3. **Edit and save files.** For Markdown, save the document with a `.md` extension.
4. **Review your changes** in GitHub Desktop or with Git before committing.
5. **Commit** a focused set of changes with a short message describing the work.
6. **Push or sync** to GitHub when appropriate for the course workflow. Confirm the changes appear on the online repository.

GitHub Desktop calls the upload step **Push origin** or **Fetch origin**/**Pull origin**, depending on whether you are sending or receiving changes. In Git, the corresponding commands commonly include `git push` and `git pull`. Follow course instructions before changing branches, opening pull requests, or editing shared repositories.

## 6. Markdown Files and GFM

`.md` is a common **filename extension** for a Markdown document. **GitHub Flavored Markdown (GFM)** is GitHub's Markdown dialect and renderer, with features such as tables, task lists, autolinks, and issue/PR references. A file named `README.md` is a Markdown file; GitHub renders it using GitHub's Markdown support. The extension and the markup flavor are related but are not the same thing.

Use standard Markdown for portable documents and GFM features when the document is intended for GitHub. See [GitHub's writing and formatting guide](https://docs.github.com/en/get-started/writing-on-github).

## 7. Templates

Templates provide a starting structure; they do not determine every course's access or submission rules. Use the template linked by your course, and check that the destination repository is your own approved workspace before adding course work. Course-specific activity templates and issue templates may be added to this shared resource collection as they become stable and reusable.

## Troubleshooting

- **You cannot see a repository:** confirm you are signed into the intended GitHub account, have accepted the invitation, and are using the correct repository link. Contact the instructor for access; do not request or share credentials.
- **You do not see “Use this template”:** confirm you are viewing the template repository while signed in. Check the course instructions before choosing a different workflow.
- **Changes are not on GitHub:** confirm the correct local repository is open, commit the changes, then push/sync and refresh the online repository.
- **A course workflow differs from this page:** follow the current course assignment. This page explains common concepts and links to course entry points; it does not override course instructions.