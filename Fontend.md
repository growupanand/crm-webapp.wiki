## Folder Structure

```plaintext
├── frontend
│   ├── index.html
│   ├── package.json
│   ├── src
│   │   ├── bootstrap
│   │   │   ├── exportGlobals.tsx
│   │   │   ├── index.tsx
│   │   │   ├── renderMain.tsx
│   │   │   └── renderReactApp.tsx
│   │   ├── components
│   │   │   ├── button.tsx
│   │   │   └── form.tsx
│   │   ├── constants
│   │   ├── hooks
│   │   │   └── useAPIClient.tsx
│   │   ├── images
│   │   │   └── logo.svg
│   │   ├── index.tsx
│   │   ├── layouts
│   │   │   ├── authLayout
│   │   │   │   └── index.tsx
│   │   │   └── components
│   │   │       └── appHeader.tsx
│   │   ├── routes.tsx
│   │   ├── stores
│   │   ├── styles
│   │   │   └── App.css
│   │   ├── types
│   │   │   ├──  global.d.ts
│   │   │   ├── fileLoader.d.ts
│   │   │   └── user.ts
│   │   ├── utils
│   │   │   ├── apiClient
│   │   │   │   ├── apiClient.tsx
│   │   │   │   ├── client.tsx
│   │   │   │   ├── headers.tsx
│   │   │   │   ├── index.tsx
│   │   │   │   └── interceptors.tsx
│   │   │   ├── errorHandlers.tsx
│   │   │   └── storage
│   │   │       ├── accessToken.tsx
│   │   │       ├── index.tsx
│   │   │       ├── refreshToken.tsx
│   │   │       └── user.tsx
│   │   └── views
│   │       ├── home.tsx
│   │       ├── index.tsx
│   │       ├── login.tsx
│   │       └── register.tsx
│   ├── tsconfig.json
│   ├── vercel.json
│   ├── webpack.config.ts
│   └── yarn.lock
