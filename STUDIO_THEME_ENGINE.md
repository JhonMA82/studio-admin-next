# Studio Admin Next + Theme Engine

## Theme Engine (Etapa 2)

Motor portable @studio/theme-engine 0.1.0 copiado verbatim en la ruta de engine de esta app (ver manifiesto SHA256 en el repo central studio-design-system: docs/stage-02-engine-manifest.json). Identico en los 4 stacks: contratos de preferencias (7 claves upstream), presets, resolver, runtime, persistencia y bootstrap.
Los ficheros de preferencias/stores/theme-boot de esta app son shims finos sobre el engine; las pantallas y componentes no fueron reescritos.

## Ejecutar

npm ci --ignore-scripts
npm run build
npm start

Persistencia: cookies cliente (7 claves) + mirror localStorage para sync entre pestanas. server-cookie disponible via Server Action (@/server/server-actions) inyectada en el shim de persistencia. Fuentes: next/font (adapter), registry tipado contra FontId del engine.
