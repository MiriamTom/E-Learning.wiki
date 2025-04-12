# React.js

## Key React Concepts Used
- Components: The UI is built using functional components. Reusable components are typically located in the [src/components/]
- JSX: We use JSX (JavaScript XML) syntax to declaratively describe the structure of UI components.
- Hooks: Functional components utilize hooks for state, side effects, and context. 
- Props: Data is passed down from parent to child components via props
- Server Components: Components are Server Components by default. They run on the server and are good for fetching data directly and reducing client-side - - JavaScript. Page files (page.tsx) are often Server Components initially.
- Client Components: Components requiring interactivity, state, lifecycle effects (hooks like [useState] [useEffect]), or browser-only APIs must be marked with the "use client"; directive at the top of the file. 

## Styling
Components are primarily styled using Tailwind CSS. Utility classes are applied directly within the JSX. Configuration can be found in [tailwind.config.ts]

## Key React-Related Libraries
- next: The core framework built on React.
- next-auth: For authentication handling.
- next-themes: For managing theme switching (light/dark model)
- @iconify/react: Used for easily embedding icons within components.