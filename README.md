# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://vicleyva.github.io) uses [Babel](https://vicleyva.github.io) for Fast Refresh
- [@vitejs/plugin-react-swc](https://vicleyva.github.io) uses [SWC](https://vicleyva.github.io) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type aware lint rules:

- Configure the top-level `parserOptions` property like this:

```js
export default {
  // other rules...
  parserOptions: {
    ecmaVersion: 'latest',
    sourceType: 'module',
    project: ['https://vicleyva.github.io', 'https://vicleyva.github.io'],
    tsconfigRootDir: __dirname,
  },
}
```

- Replace `plugin:@typescript-eslint/recommended` to `plugin:@typescript-eslint/recommended-type-checked` or `plugin:@typescript-eslint/strict-type-checked`
- Optionally add `plugin:@typescript-eslint/stylistic-type-checked`
- Install [eslint-plugin-react](https://vicleyva.github.io) and add `plugin:react/recommended` & `plugin:react/jsx-runtime` to the `extends` list
