```
.
├── LICENSE
├── Postman Collections
│   ├── auth.postman_collection.json
│   ├── customer.postman_collection.json
│   ├── organization.postman_collection.json
│   └── user.postman_collection.json
├── README.md
├── backend
│   ├── config
│   │   ├── jest.setup.ts
│   │   ├── mailer.setup.test.ts
│   │   └── mailer.setup.ts
│   ├── constants
│   │   └── index.ts
│   ├── controllers
│   │   ├── auth.controller.ts
│   │   ├── customer.controller.ts
│   │   ├── index.ts
│   │   ├── insuranceCompany.controller.ts
│   │   ├── organization.controller.ts
│   │   └── user.controller.ts
│   ├── index.ts
│   ├── jest.config.ts
│   ├── middleware
│   │   ├── auth.middleware.ts
│   │   ├── base.middleware.ts
│   │   ├── organization.middleware.ts
│   │   └── rateLimiter.middleware.ts
│   ├── models
│   │   ├── customer.ts
│   │   ├── insuranceCompany.ts
│   │   ├── organization.ts
│   │   ├── role.ts
│   │   ├── token.ts
│   │   ├── user.ts
│   │   ├── userOrganization.ts
│   │   ├── userOrganizationInvitation.ts
│   │   └── userOrganizationRole.ts
│   ├── package.json
│   ├── routes
│   │   ├── auth.ts
│   │   ├── customer.ts
│   │   ├── index.ts
│   │   ├── insuranceCompany.ts
│   │   ├── organization.ts
│   │   └── user.ts
│   ├── seeds
│   │   └── defaultRoles.ts
│   ├── tsconfig.json
│   ├── types
│   │   ├── customer.ts
│   │   ├── express
│   │   │   └── index.d.ts
│   │   ├── insuranceCompany.ts
│   │   ├── mailTemplates.ts
│   │   ├── mongooseError.ts
│   │   ├── organization.ts
│   │   ├── role.ts
│   │   ├── token.ts
│   │   ├── user.ts
│   │   ├── userOrganization.ts
│   │   ├── userOrganizationInvitation.ts
│   │   └── userOrganizationRole.ts
│   ├── utils
│   │   ├── common.test.ts
│   │   ├── common.ts
│   │   ├── index.ts
│   │   ├── sendMail.test.ts
│   │   ├── sendMail.ts
│   │   ├── token.test.ts
│   │   ├── token.ts
│   │   ├── validators.test.ts
│   │   └── validators.ts
│   ├── views
│   │   └── templates
│   │       └── mail
│   │           ├── organizationInvitation.handlebars
│   │           ├── resetPassword.handlebars
│   │           ├── signup.handlebars
│   │           └── verifyMail.handlebars
│   └── yarn.lock
├── frontend
│   ├── index.html
│   ├── package.json
│   ├── src
│   │   ├── bootstrap
│   │   │   ├── exportGlobals.tsx
│   │   │   ├── index.tsx
│   │   │   ├── renderMain.tsx
│   │   │   └── renderReactApp.tsx
│   │   ├── components
│   │   │   ├── button.tsx
│   │   │   └── form.tsx
│   │   ├── constants
│   │   ├── hooks
│   │   │   └── useAPIClient.tsx
│   │   ├── images
│   │   │   └── logo.svg
│   │   ├── index.tsx
│   │   ├── layouts
│   │   │   ├── authLayout
│   │   │   │   └── index.tsx
│   │   │   └── components
│   │   │       └── appHeader.tsx
│   │   ├── routes.tsx
│   │   ├── stores
│   │   ├── styles
│   │   │   └── App.css
│   │   ├── types
│   │   │   ├──  global.d.ts
│   │   │   ├── fileLoader.d.ts
│   │   │   └── user.ts
│   │   ├── utils
│   │   │   ├── apiClient
│   │   │   │   ├── apiClient.tsx
│   │   │   │   ├── client.tsx
│   │   │   │   ├── headers.tsx
│   │   │   │   ├── index.tsx
│   │   │   │   └── interceptors.tsx
│   │   │   ├── errorHandlers.tsx
│   │   │   └── storage
│   │   │       ├── accessToken.tsx
│   │   │       ├── index.tsx
│   │   │       ├── refreshToken.tsx
│   │   │       └── user.tsx
│   │   └── views
│   │       ├── home.tsx
│   │       ├── index.tsx
│   │       ├── login.tsx
│   │       └── register.tsx
│   ├── tsconfig.json
│   ├── vercel.json
│   ├── webpack.config.ts
│   └── yarn.lock
└── shared
    └── types
        ├── index.ts
        └── user.ts

34 directories, 104 files
```
