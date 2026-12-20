<div align="center">
  <a href="https://gadrop.com/">
    <img src="https://res.cloudinary.com/f4j9nahp/image/upload/v1797728957/logo.png" alt="Gadrop" width="300" />
  </a>
  <h1>Gadrop</h1>
  <p><strong>Del catálogo de Amazon a tu publicación en Mercado Libre</strong></p>
  <p><a href="https://gadrop.com/"><strong>Visitar gadrop.com ↗</strong></a></p>
</div>

---

Gadrop ayuda a los vendedores a preparar publicaciones a partir de un enlace de Amazon, un ASIN o un archivo CSV. Reúne la ficha del producto, las imágenes y el cálculo del precio para que puedas revisar qué vas a ofrecer antes de publicarlo.

## Cómo se prepara una publicación

1. **Carga los productos.** Empieza con una referencia individual o reúne varias en un archivo CSV.
2. **Revisa la ficha.** Comprueba la marca, el modelo, las imágenes y los atributos de la categoría. La inteligencia artificial ayuda a redactar títulos y descripciones a partir de los datos disponibles.
3. **Verifica el precio.** Revisa el costo de origen, la tasa de cambio de tu cuenta y los costos de importación aplicables.
4. **Confirma la publicación.** Comprueba la tienda de destino y consulta el resultado de cada referencia.

```mermaid
flowchart TD
    A["Enlace o ASIN"] --> C["Preparar ficha en Gadrop"]
    B["Archivo CSV"] --> C
    C --> D{"¿Están completos los datos obligatorios?"}
    D -->|No| E["Revisar y corregir la referencia"]
    E --> C
    D -->|Sí| F["Revisar precio y tienda"]
    F --> G["Confirmar publicación en Mercado Libre"]
    G --> H["Consultar resultado por producto"]
    style C fill:#0B1422,stroke:#41ECE4,color:#FFFFFF
    style D fill:#00B4D8,stroke:#0B1422,color:#0B1422
    style H fill:#41ECE4,stroke:#0B1422,color:#0B1422
```

## Qué estamos desarrollando

| Área | Objetivo |
| --- | --- |
| Publicación masiva | Procesar los archivos en el servidor, repartir el trabajo entre vendedores y recuperar los lotes tras una interrupción. |
| Imágenes y atributos | Detectar fotos que requieren revisión y señalar los datos que faltan según la categoría y la variante. |
| Marcas prohibidas | Permitir que cada vendedor defina qué marcas quiere excluir de sus publicaciones. |
| Cotización de importaciones | Estimar las medidas del paquete cuando falten, distinguir las estimaciones de los datos reales y aplicar la tarifa vigente con la TRM de cada cuenta. |
| Ventas y despacho | Vincular cada venta con sus números de seguimiento, guía y evidencias de empaque. |

## Cómo cuidamos la información

Una buena publicación permite saber qué producto recibirá el comprador. Por eso, si una ficha indica que una funda es **compatible con** un teléfono de cierta marca, esa mención no basta para atribuirle a la funda la misma marca. Aplicamos ese criterio al revisar modelos, materiales, medidas y demás especificaciones.

Los precios y la disponibilidad pueden cambiar. Antes de publicar, verifica los datos de origen, los permisos de uso de las imágenes y los requisitos del canal de destino.

## Repositorios de la organización

Aquí reunimos el desarrollo de la aplicación web, las API, los servicios de catálogo e inteligencia artificial, las integraciones y la documentación técnica de Gadrop. Algunos repositorios son privados porque contienen componentes internos de la plataforma.

### Seguridad

Si detectas una vulnerabilidad, repórtala en privado al equipo responsable del repositorio. Evita incluir credenciales, tokens o datos de clientes en incidencias públicas, capturas de pantalla o archivos de ejemplo.

### Marcas e integraciones

Amazon y Mercado Libre son marcas de sus respectivos titulares. Su mención describe el origen de los productos y el canal de publicación. No implica afiliación, patrocinio ni respaldo. Las funciones disponibles dependen de las integraciones habilitadas y los permisos de cada cuenta.

---

<div align="center">
  <a href="https://gadrop.com/"><strong>gadrop.com</strong></a>
  <p>© 2026 Gadrop. Todos los derechos reservados.</p>
</div>
