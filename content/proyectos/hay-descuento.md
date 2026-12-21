+++
title = "Hay Descuento"
owner_github = "ltorresu82"
date = "2026-12-21T08:12:00-03:00"
draft = true
description = "Busca descuentos en Chile por tarjeta, comercio y día. Revisa topes, condiciones y locales cercanos en el mapa sin crear una cuenta."
tags = ["Chile", "descuentos", "mapas", "Astro", "React"]

[params]
category = "Herramienta"
project_url = "https://haydescuento.cl/hoy?utm_source=devschile&utm_medium=referral&utm_campaign=lanzamiento"
hero_image = "https://haydescuento.cl/social-card.png"

[params.author]
name = "ltorresu82"
github_url = "https://github.com/ltorresu82"
+++

## ¿Dónde conviene comer hoy?

Creé Hay Descuento porque terminaba abriendo la página de cada banco para decidir dónde almorzar. Ahora puedo elegir mis tarjetas, buscar un local en el mapa y revisar qué días aplica el descuento, cuánto puedo ahorrar y qué condiciones pide el comercio.

La consulta es gratuita y no requiere registro. Cada oferta enlaza a su fuente para que puedas verificar las condiciones antes de pagar.

## Cómo funciona

Los extractores corren en mi PC y convierten los datos de cada proveedor a un formato común. Astro genera las páginas públicas y React permite filtrar las ofertas y explorar el mapa. Cloudflare Workers y D1 sirven el catálogo y comprueban la vigencia de la edición.

Me interesa saber cómo funciona fuera de Santiago. Si falta un local o un beneficio aparece en otra comuna, puedes [avisarme desde la web](https://haydescuento.cl/contacto).
