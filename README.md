# HFGR-app — Frontend

Repositorio de la contribución individual de frontend para HFGR-app, una aplicación local de inspección visual de piezas de cerámica. Incluye la interfaz React, sus pruebas, las especificaciones visuales y los prompts de los agentes de frontend.

## Requisitos

- Node.js 22.20.0
- npm 10.9.3
- El backend local de HFGR-app disponible en `http://127.0.0.1:8000`

## Desarrollo

```powershell
npm ci
npm run dev
```

La interfaz usa `http://127.0.0.1:8000/api/v1` por defecto. Para cambiar el origen de la API, define `VITE_API_BASE_URL` en el entorno antes de iniciar Vite.

## Verificación

```powershell
npm run typecheck
npm test
npm run build
```

## Alcance y datos

Este repositorio contiene solo la parte frontend; el backend y sus datos locales se mantienen en el repositorio principal. No incluye videos, anotaciones, bases de datos, checkpoints ni modelos. La opción de análisis y guardado registra hallazgos del video defectuoso; en Revisiones se muestra la evidencia con su caja y se permite registrar una decisión humana.

La aplicación no incorpora autenticación ni una cámara real. Las decisiones de inspección corresponden a una persona.
