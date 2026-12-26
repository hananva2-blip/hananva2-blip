# Hi, I'm Hanan 👋

QA Automation Engineer with a DevOps toolset. I build test automation with Python, pytest and Playwright, and I like owning the whole path to production: CI/CD, containers, Kubernetes and infrastructure as code.

[LinkedIn](https://www.linkedin.com/in/hanan-vakim)

## Featured projects

### Test automation

| Project | What it shows |
|---|---|
| [**ai-chatbot-qa**](https://github.com/hananva2-blip/ai-chatbot-qa) | Tests for an AI support bot built on Claude: facts from a golden dataset, hallucinations, prompt injection, off-topic use, LLM-as-a-judge quality scores, latency and token cost. Docker Compose, Jenkins (Configuration as Code), weekly GitHub Actions run, [live Allure report](https://hananva2-blip.github.io/ai-chatbot-qa/) |
| [**test-failure-agent**](https://github.com/hananva2-blip/test-failure-agent) | AI agent that investigates failed pytest tests: reads the test and the code, reruns the test, and says whether it is a product bug, a test bug, flaky or an environment problem. Checked on 8 sample failures, 8 of 8 correct |
| [**locator-agent**](https://github.com/hananva2-blip/locator-agent) | Give it a URL and it finds stable Playwright locators, writes a Page Object in Python, and suggests a new locator when one breaks. Command line and FastAPI endpoints, Docker, tests on GitHub Actions |
| [**qa-chat**](https://github.com/hananva2-blip/qa-chat) | One chat page for my QA agents. Type a website address and see every element with its picture and all its locators, the most stable first. FastAPI, history of past scans, and paid AI steps that run only after you approve the price. The page is tested in a real browser with Playwright on GitHub Actions |
| [**flaky-test-finder**](https://github.com/hananva2-blip/flaky-test-finder) | Finds pytest tests that sometimes pass and sometimes fail, and proves why with experiments: test order, random data or waits that are too short. HTML report with the cause and the fix. Checked on 10 demo tests with known causes, 10 of 10 correct |
| [**juice-shop-automation**](https://github.com/hananva2-blip/juice-shop-automation) | UI, API and security tests for OWASP Juice Shop: Playwright Page Objects, a fresh user per test, parallel runs on Chromium and Firefox, nightly CI and Jenkins pipeline, [live Allure report](https://hananva2-blip.github.io/juice-shop-automation/) |
| [**orders-backend-tests**](https://github.com/hananva2-blip/orders-backend-tests) | Backend tests for a FastAPI + PostgreSQL orders service: every API call checked in the database too, a concurrency test against overselling, OWASP API checks (BOLA, forged and expired JWT), schema tests and a Locust load test |
| [**qa-portfolio**](https://github.com/hananva2-blip/qa-portfolio) | API, UI (Playwright) and LLM tests with pytest, running in Docker on GitHub Actions with a [live Allure report](https://hananva2-blip.github.io/qa-portfolio/) |
| [**govil-playwright-tests**](https://github.com/hananva2-blip/govil-playwright-tests) | Playwright tests in TypeScript for gov.il: search, menus, language switch and the login form checks, with Page Objects |

### Systems I built and tested end to end

| Project | What it shows |
|---|---|
| [**pulse**](https://github.com/hananva2-blip/pulse) | Synthetic monitoring platform: FastAPI, NATS JetStream, Postgres, HTTP and Playwright check runners, incidents with Telegram alerts. Unit, integration and e2e tests, Kubernetes with Argo CD, canary releases, Prometheus, Grafana, Loki and Tempo, Terraform on AWS |
| [**skywatch**](https://github.com/hananva2-blip/skywatch) | Distributed app: Flask + RabbitMQ worker, pytest with mocks, GitHub Actions (lint → test → build → GitOps tag bump), Terraform on AWS, Ansible, K3s, Helm, Prometheus |

## Toolbox

- **Testing:** Python · TypeScript · pytest · Playwright · requests · Allure · Locust · k6 · Page Object Model
- **Data:** PostgreSQL · SQL
- **CI/CD:** GitHub Actions · Jenkins · Docker · GHCR
- **Kubernetes:** K3s · Helm · Argo CD · Prometheus · Grafana
- **Infrastructure:** Terraform (AWS) · Ansible · Linux
