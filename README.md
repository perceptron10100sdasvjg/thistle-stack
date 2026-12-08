# thistle-stack

![CI](https://img.shields.io/github/actions/workflow/status/perceptron10100sdasvjg/thistle-stack/ci.yml?branch=main&label=CI) ![React](https://img.shields.io/badge/react-18+-61DAFB) ![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6) ![License](https://img.shields.io/github/license/perceptron10100sdasvjg/thistle-stack?color=blue)

A collection of accessible, headless UI primitives for React. thistle-stack exports Button and Card components plus a useToggle hook, all with full TypeScript generics, forwardRef support, and tree-shakeable ES module exports. Tested with @testing-library/react and Vitest. No CSS runtime required.

## Features

- All components support forwardRef for ref forwarding
- Button component with primary/secondary/ghost variants and sm/md/lg sizes
- Built with tsup for CJS + ESM dual output with .d.ts files
- Zero runtime dependencies -- only React as peer dependency
- Full TypeScript types with generic component props
- Card component with optional title prop and className passthrough

## Prerequisites

- React 18 or higher (peer dependency)
- Node.js 16 or higher for development

## Installation

```bash
npm install thistle-stack
# or
yarn add thistle-stack
# or
pnpm add thistle-stack
```

## Usage

```tsx
import { Button, Card } from 'thistle-stack';
import { useToggle } from 'thistle-stack';

function App() {
  const [open, toggle] = useToggle(false);

  return (
    <Card title="Demo Component">
      <Button variant="primary" size="md" onClick={toggle}>
        {open ? 'Close' : 'Open'}
      </Button>
      {open && <p>Content is now visible!</p>}
    </Card>
  );
}
```

## Project Structure

```
thistle-stack/
├── src/
│   ├── Button.tsx
│   ├── Card.tsx
│   ├── useToggle.ts
│   └── index.ts
├── tests/
│   └── Button.test.tsx
├── package.json  tsconfig.json  tsup.config.ts
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
npm test
# watch mode
npm test -- --watch
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 maya kim.
