# Project name

Public-Interest Legal Support Desk

## One-sentence benefit

Helps support teams organise fast legal help for journalists, activists, and public-interest groups.

## Live demo

[Watch the short product demo](docs/demo.webm)

## Screenshots

![Public-Interest Legal Support Desk](docs/screenshot.png)

## Main features

- See legal support cases and current progress.
- Search by case, owner, or status.
- Add a new support case.
- Move a case through review to approval.
- See protected and urgent cases at a glance.
- Read a plain-language explanation of the service.

## Technology used

Angular powers the browser experience. Spring Boot powers the shared Java service. The project also uses Angular signals, server rendering, typed data, and automated tests.

## Installation instructions

You need Java 21, Maven, and a current version of Node.js.

```bash
cd backend
mvn spring-boot:run
```

In another terminal:

```bash
npm ci
npm start
```

Open `http://localhost:4200`.

## Commercial licensing/contact

For commercial use, partnership, or a tailored version, contact the repository owner through GitHub.

## Business problem and users

Journalists, activists, and public-interest groups can face costly legal claims intended to silence their work. This product helps legal support teams, civil-society organisations, press-freedom groups, and case managers coordinate a quick response.

## Key workflows

1. Review the legal support workload.
2. Find a case quickly.
3. Add a new request for help.
4. Give urgent cases attention.
5. Move each case through review to approval.
6. Read the purpose of the support service.

## Angular highlights

Angular shows the case workspace, live totals, search, actions, and server-ready pages. Signals keep the screen in step with the latest records. Automated checks confirm that the main page still loads correctly.

## Java backend highlights

The Spring Boot service provides real endpoints to list, search, create, and update legal support cases. It checks incoming information, returns clear errors, has a health check, and includes Java tests.

## Architecture and state flow

The browser calls the Java service. The service checks each request and keeps the shared case records. After a user creates or updates a case, the result returns to the browser and the case board changes.

## Accessibility and responsive behaviour

The product uses clear headings, readable status text, keyboard-friendly buttons, labelled search, and strong colour contrast. The case board and navigation adapt to narrow screens.

## Verification commands

```bash
npm test -- --watch=false
npm run build
cd backend && mvn test package
```

## Project structure

- `src/app` contains the Angular workspace and screen behaviour.
- `backend` contains the Java API, rules, and tests.
- `docs` contains the screenshot and product demo.

## Tradeoffs

The sample uses an in-memory service and does not store sensitive documents. A live legal service would need strong identity checks, encryption, careful access rules, and secure case retention.

## Roadmap

Add protected document sharing, multilingual intake, lawyer matching, deadlines, secure messages, role-based access, and a full case history.
