# Chunche Chic

Tienda en línea de Chunche Chic. Es una página estática publicada con GitHub Pages: no necesita servidor ni suscripción.

## Qué hay en este repositorio

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La página completa: diseño, catálogo, carrito y panel. |
| `data/tienda.json` | Los artículos, las reseñas y los ajustes. Lo actualiza el panel. |
| `fotos/` | Las fotos de los artículos. Las sube el panel. |
| `og.jpg` | La imagen que aparece al compartir el enlace por WhatsApp o Facebook. |
| `favicon.svg`, `apple-touch-icon.png` | El ícono de la pestaña y del celular. |

No hace falta editar estos archivos a mano: todo se maneja desde el panel.

## Abrir el panel

Entra a la dirección de la tienda y agrega `#panel` al final, por ejemplo:

```
https://chunchechic.github.io/#panel
```

También está el enlace **Acceso para administrar** al final de la página.

## Conectar un teléfono o computadora (una sola vez por dispositivo)

1. Entra a <https://github.com/settings/personal-access-tokens/new> con la cuenta de GitHub dueña del repositorio.
2. **Token name:** `Panel Chunche Chic`. **Expiration:** la fecha más lejana que deje elegir.
3. **Repository access:** *Only select repositories* y marca este repositorio.
4. **Permissions → Repository permissions → Contents:** *Read and write*.
5. Toca **Generate token** y copia la clave (empieza con `github_pat_`).
6. En el panel de la tienda, pega la clave y toca **Conectar**.

La clave queda guardada solo en ese navegador. Úsala solo en tus dispositivos y en los de Danilo. Si se pierde un teléfono, borra la clave en GitHub (en la misma página de claves) y crea otra.

## Publicar un artículo

1. Abre el panel y toca **Agregar un artículo nuevo**.
2. Agrega las fotos (desde la cámara o la galería), el nombre, el estado, el precio y la cantidad.
3. Si quieres, abre **Más detalles** para la marca, el precio en tienda, medidas, descripción y lo que revisaron.
4. Toca **Publicar artículo**. Los clientes lo ven en 1 o 2 minutos.

Cada cambio queda guardado en el historial de GitHub, así que siempre se puede recuperar una versión anterior.

## Si algo deja de funcionar

- **“La clave de GitHub no es válida o ya venció”:** crea una clave nueva con los pasos de arriba, toca *Desconectar este dispositivo* en Ajustes y conecta otra vez.
- **Los cambios no aparecen:** espera 2 minutos y recarga la página. En el repositorio, la pestaña *Actions* muestra si GitHub Pages terminó de publicar.
