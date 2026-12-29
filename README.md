# Jishu Yadav — Portfolio

Personal portfolio for **Jishu Yadav**, showcasing selected web projects, technical skills, and ways to get in touch.

## Live site

- **Production:** [jishuyadav.com](https://jishuyadav.com)
- **Development preview:** [dev.jishuyadav.com](https://dev.jishuyadav.com)

## Featured work

- **[Trackly](https://trackly.jishuyadav.com)** — an India-first personal finance app with expense tracking, budgets, bank statement imports, and AI-assisted receipt insights. [Source code](https://github.com/jishu-yadav/trackly)
- **[Alumni Portal](https://github.com/IIITG-Open-Source/Alumni-Portal)** — a community platform built with the IIIT Guwahati Open Source team.
- **Video Streaming App** — a web app for signing in and uploading videos.
- **WordBook** — a dictionary app for definitions, meanings, and examples.
- **More projects** — visit [Jishu's GitHub profile](https://github.com/jishu-yadav).

The portfolio also includes an about section, skills and certificates, résumé, and visible GitHub, LinkedIn, and email links.

## Built with

- Semantic HTML and responsive CSS
- Nginx Alpine for static hosting
- GitHub Actions for build and deployment
- Docker on a Mac mini, with Cloudflare Tunnel routing

No Node.js installation or package manager is required.

## Run locally

From the repository root, start a static web server:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000).

## Run with Docker

Build and start the static site container:

```sh
docker build -t jishu-portfolio .
docker run --rm -p 8080:80 jishu-portfolio
```

Then open [http://localhost:8080](http://localhost:8080).

## Deployment

The GitHub Actions workflow deploys automatically when changes are pushed:

- `dev` → development preview at [dev.jishuyadav.com](https://dev.jishuyadav.com)
- `main` → production at [jishuyadav.com](https://jishuyadav.com)

The workflow can also be started manually to build the dev image or promote an image to production. Deployment uses the shared workflow in [syshcndr/infra](https://github.com/syshcndr/infra). The repository needs the `MACMINI_SSH_KEY` Actions secret for deployment.

## Contact

- [GitHub](https://github.com/jishu-yadav)
- [LinkedIn](https://www.linkedin.com/in/jishu-yadav-642ba01a0/)
- [Email](mailto:jishuyadavcute88@gmail.com)
