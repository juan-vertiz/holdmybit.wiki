## Requerimientos Generales

### Landing Page
- *Resumen Personal:* Breve descripción de quién eres y tu experiencia.
- *Datos de Contacto:* 
  - Enlace a perfil de LinkedIn.
  - Formulario de contacto para enviar correos.

### Blog
#### Estructura de Base de Datos

1. *Tabla Post*
   - id: Identificador único del post (PK).
   - title: Título del post.
   - description: Descripción del post.
   - content: Contenido del post.
   - publication_date: Fecha de publicación.
   - last_update: Fecha de última actualización.
   - parent_id: Referencia a otro Post (FK, NULL si es el post principal).
   - status: Estado del post (activo, borrador, archivado).
   - author: Autor del post.

2. *Tabla Tag*
   - id: Identificador único de la etiqueta (PK).
   - name: Nombre de la etiqueta.
   - description: Descripción de la etiqueta.

3. *Tabla PostTag*
   - post_id: Referencia al post (FK a Post.id).
   - tag_id: Referencia a la etiqueta (FK a Tag.id).

4. *Tabla ReactionType*
   - id: Identificador único del tipo de reacción (PK).
   - name: Nombre de la reacción (ej. "me gusta", "interesante").
   - description: Descripción opcional de la reacción.

5. *Tabla Reaction*
   - id: Identificador único de la reacción (PK).
   - post_id: Referencia al post (FK a Post.id).
   - reaction_type_id: Referencia al tipo de reacción (FK a ReactionType.id).
   - created_at: Fecha de creación de la reacción.

6. *Tabla Subscription*
   - id: Identificador único de la suscripción (PK).
   - email: Email del suscriptor.
   - created_at: Fecha de creación de la suscripción.

7. *Tabla PostSubscription*
   - subscription_id: Referencia a la suscripción (FK a Subscription.id).
   - post_id: Referencia al post (FK a Post.id).

8. *Tabla SubscriptionToken*
   - id: Identificador único del token (PK).
   - subscription_id: Referencia a la suscripción (FK a Subscription.id).
   - token: Token único para la suscripción.
   - created_at: Fecha de creación del token.
   - expires_at: Fecha de expiración del token.
   - used_at: Fecha de uso del token.

#### Funcionalidades del Blog
- *Publicación de Entradas:* Posibilidad de publicar y gestionar entradas de blog.
- *Comentarios Adicionales:* Sección para agregar actualizaciones que solo el autor puede publicar.
- *Reacciones Anónimas:* Posibilidad de que los lectores reaccionen anónimamente a las entradas.
- *Integración con Redes Sociales:* Opción para compartir entradas en LinkedIn y Twitter.
- *Suscripción:* Opción para que los usuarios se suscriban para recibir notificaciones de nuevos posts y actualizaciones.
- *Gestión de Suscripciones:* Enlace único en los correos para que los suscriptores gestionen sus preferencias.

### Tokens de Suscripción
- *Generación de Tokens:* Al suscribirse, se genera un token único para la suscripción.
- *Verificación de Tokens:* Cuando un suscriptor accede al enlace, se verifica la validez del token.
- *Expiración de Tokens:* Cada token tiene una fecha de expiración.
- *Renovación de Tokens:* Si el token ha expirado, se ofrece la opción de generar un nuevo token y enviar un enlace actualizado.

## Consideraciones de Seguridad
- Los enlaces con tokens deben ser únicos y tener expiración.
- Los usuarios no deben necesitar registrarse para acceder al contenido del blog.