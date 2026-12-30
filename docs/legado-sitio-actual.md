# Sitio antiguo como referencia

## Propósito

Este documento describe los criterios para revisar el sitio anterior de TeCMA San Juan.
El sitio previo se considera material de referencia y no debe usarse como fuente exclusiva de decisiones.

## Criterios futuros para la revisión

- Identificar contenido reutilizable que siga siendo válido.
- Detectar información desactualizada o inconsistente.
- Evaluar imágenes y assets que pueden conservarse o reemplazarse.
- Reconocer funcionalidades obsoletas que no deben migrarse al nuevo MVP.
- Documentar recursos que deben conservarse por valor comunicativo.
- Verificar el QR vigente frente al QR realmente utilizado actualmente por TeCMA.

## Reglas de uso

- No asumir la estructura del sitio antiguo.
- No reutilizar automáticamente ningún contenido sin revisión.
- La nueva web no debe depender del código del sitio anterior.
- El sitio anterior puede revisarse en una etapa separada.

## Rutas verificadas en producción

| Ruta | Respuesta observada | Propuesta |
| --- | --- | --- |
| `/` | 200 con refresco HTML hacia `/web/` | Servir la portada completa en la URL indexada. |
| `/web/`, `/web/index.html` | 200 con la portada | 301 a `https://www.tecmasanjuan.com.ar/`, incluida en el despliegue. `/web` recibe primero el 301 del servidor a `/web/`. |
| `/index.html` | 200 | Canonical a `/` mediante el mismo documento. |
| `/pagos/`, `/pagos/index.html` | 404 | Candidatas a 301 a `https://www.tecmasanjuan.com.ar/#pago`. El repositorio conserva el QR del módulo histórico y la portada publica la sección de pago. Confirmar las rutas exactas en Search Console antes de aplicar la regla en la raíz. |
| `/web/pagos/` | 404 | Mantener el 404 mientras no haya evidencia de contenido histórico equivalente en esa ruta. |

Queda pendiente cotejar el inventario completo de Search Console. Mantener los 404 que carezcan de un destino equivalente. Tras publicar, verificar el 200 de la raíz, los 301 de las copias, los recursos de la landing, el sitemap y la exclusión de Solicitudes. El servidor debe admitir `mod_rewrite` en `public_html/web/.htaccess`.

La imagen Open Graph devuelve 200 con referer del sitio y 403 sin referer en producción. La vista previa externa queda pendiente de validar con la protección de imágenes del hosting.
