Welcome to the site-content wiki!


## Setup
At this point, it is assumed that you have already cloned the repository (`git clone https://github.com/RIT-Crowd-Comic/site-content.git`).

Install required dependencies:
```
npm i
```

## Testing Locally
Run this to start the local server (typically at [localhost:3000](localhost:3000)):
```
npm run dev
```

Optionally run the linter to see errors before testing.
```
npm run lint
npm run eslint:fix
npx eslint relative/file/path
npx eslint --fix relative/file/path
```

### .env file
Set up your `.env` file. This file does not exist when you clone the repo, so create it by duplicating `example.env` and renaming it to `.env`.
```
NODE_ENV=development
```