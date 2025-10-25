Tienda (corregido) - instrucciones

Este ZIP contiene la versión corregida del proyecto con Tailwind fijado a una versión compatible para evitar errores
de despliegue en plataformas que no encuentran versiones no-publicadas.

Importante antes de desplegar:
- Reemplaza window.STRIPE_PUBLISHABLE_KEY en frontend/index.html por tu clave de pruebas de Stripe (pk_test_...).
- Define window.API_BASE_URL en frontend/index.html apuntando a tu backend (por ejemplo: https://mi-backend.onrender.com).
- Si despliegas en Netlify y quieres proxear /api a tu backend, edita frontend/_redirects y reemplaza <BACKEND_URL> por tu URL.

