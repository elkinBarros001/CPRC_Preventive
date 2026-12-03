# CPRC Preventive App — Herramienta de Alfabetización y Diagnóstico de Ciberseguridad

Aplicación web interactiva desarrollada bajo el marco ingenieril CDIO para diagnosticar el riesgo frente al phishing e ingeniería social potenciada por IA, entrenar mediante simulación controlada y difundir buenas prácticas alineadas con la Ley 1273 de 2009 y el CAI Virtual.

- **Despliegue en producción:** https://cprc-preventive.vercel.app/
- **Repositorio oficial:** https://github.com/elkinBarros001/CPRC_Preventive

## 1. Instrucciones de Instalación y Ejecución Local (Reproducibilidad)

### Prerrequisitos
- Node.js `v20.x` o superior (probado en `v26.13.1 LTS`) y `npm` `v11.x` o superior.
- Cuenta activa en Firebase con Cloud Firestore habilitado.

### Pasos de despliegue local
1. Clonar el repositorio:
   ```bash
   git clone [https://github.com/elkinBarros001/CPRC_Preventive.git](https://github.com/elkinBarros001/CPRC_Preventive.git)
   cd CPRC_Preventive

### Instalar dependencias del proyecto (React, TypeScript, Vite y SDK de Firebase)

npm install

### Configurar variables de entorno: crear un archivo .env.local en la raíz del proyecto con las credenciales del proyecto Firebase (cprc-preventive-app)

VITE_FIREBASE_API_KEY="API_KEY"
VITE_FIREBASE_AUTH_DOMAIN="cprc-preventive-app.firebaseapp.com"
VITE_FIREBASE_PROJECT_ID="cprc-preventive-app"
VITE_FIREBASE_STORAGE_BUCKET="cprc-preventive-app.firebasestorage.app"
VITE_FIREBASE_MESSAGING_SENDER_ID="182097453990"
VITE_FIREBASE_APP_ID="1:182097453990:web:43ba8b3a1d49b4d39be567"

### Iniciar el servidor de desarrollo local

npm run dev

# React + TypeScript + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend updating the configuration to enable type-aware lint rules:

```js
export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...

      // Remove tseslint.configs.recommended and replace with this
      tseslint.configs.recommendedTypeChecked,
      // Alternatively, use this for stricter rules
      tseslint.configs.strictTypeChecked,
      // Optionally, add this for stylistic rules
      tseslint.configs.stylisticTypeChecked,

      // Other configs...
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```

You can also install [eslint-plugin-react-x](https://npmx.dev/package/eslint-plugin-react-x) and [eslint-plugin-react-dom](https://npmx.dev/package/eslint-plugin-react-dom) for React-specific lint rules:

```js
// eslint.config.js
import reactX from 'eslint-plugin-react-x'
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])

```
